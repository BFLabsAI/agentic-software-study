# 04 - Creator/worker Auras and cross-cutting persistence

Repo: `BFLabsAI/backup-aurabios@5c65d0f7` (React+Vite in `src/`, Supabase edge functions in `supabase/functions/`, Portuguese codebase, clinic SaaS).
Scope A: aura-flow, aura-graficos, aura-bi, aura-exames, aura-checagem, aura-tarefas-cron. Scope B: conversation persistence, memory, audit/LGPD, permissions, crons.

All Auras below share one architectural rule, worth stating first because it is what the user should copy:

> **The LLM proposes, deterministic code validates, the human accepts, and only then something is written.**
> Every "creator" Aura is propose-only. The model never gets a write tool. It gets a *structured-output tool* (`propor_fluxo`, `montar_grafico`, `registrar_sugestoes`, `montar_consulta`) whose input is validated server-side against a whitelist/catalog, and the validation errors are fed back to the model as `tool_result is_error` so it self-corrects inside the same request.

Common plumbing (every edge): auth + tenant check (`requireEmpresaAccess`), entitlement per Aura (`checarLiberacao(empresaId, slug)`, fail-open, 60 s cache, `_shared/entitlement.ts:50`), key resolution (company's own Anthropic key in `integration_tokens` first, else system key; `_shared/custo-ia.ts`), cost log (`logCustoIA` -> `aura_acoes.usage`), and turn audit (`_shared/auditoria-chat.ts`, section B).

---

# PART A - Creator / worker Auras

## A1. Aura Flow (`aura-flow`) - builds and edits automation workflows

### Purpose
A chat agent that turns "when X happens, do Y" into a **graph workflow** (`grafo-v1`: nodes + edges + branches) for the visual automation editor. It both *creates* from scratch and *edits* an existing canvas. File: `supabase/functions/aura-flow/index.ts` (1090 lines). Model `claude-sonnet-5`, adaptive thinking, SSE streaming, max 8 tool loops, 16k max tokens (`index.ts:53-58`).

### Key design idea: the node catalog is sent by the client on every request
There is **no hardcoded node list in the edge**. The front serializes the node registry (`serializarCatalogoIA()` in `src/features/automacoes/registry.ts:983`) and sends it as `catalogo` in every request. The edge builds the system prompt AND the validator from it. Adding a node to `NODE_SPECS` makes Aura know it with **no edge redeploy**.

Compact catalog entry shape (`CatalogoIANode`, `aura-flow/index.ts:77`):
```
{ k: kind, t?: trigger type, a?: action, g: group, l: label, d: description,
  cfg: "nome:tipo!, ...",   // "!" = required, ref(funil) = ID from read_contexto, tpl = accepts {{vars}}, enum(a|b), [] = list
  out?: "campo1,campo2",    // output fields usable as {{saida.<nodeId>.campo}}
  s?: "entao_senao" | "regras" | "saidas",  // branch mode
  dica?: hint }
```
The registry has ~56 specs: ~21 triggers (ENTRADA_ETAPA, AGENDAMENTO with `status_consulta`, AGENDAMENTO_PROXIMO, TAREFA_*, ORCAMENTO, CONTA, TAG_APLICADA, ENTROU_PUBLICO, MENSAGEM_RECEBIDA, ANIVERSARIO, SCHEDULE_CRON, SEM_ATIVIDADE...), ~30 actions (ENVIAR_MSG, ENVIAR_MODELO, ENVIAR_SMS, ENVIAR_EMAIL, MOVER_ETAPA, APLICAR_TAG, CRIAR_TAREFA, WEBHOOK_SAIDA, GERAR_TEXTO/IMAGEM/AUDIO (IA), CONSULTAR_BI, ENVIAR_RELATORIO, MULTIPOST, PUBLICAR_CRIATIVO...), and logic nodes (ESPERA, CONDICAO, SWITCH, SET, ROUND_ROBIN, FILTRO).

### Flow (clarifying questions -> proposal -> apply)
1. **Request**: `POST /functions/v1/aura-flow?empresaId=...` with body `{message, history (last 10), grafo_atual (fresh canvas incl. unsaved), automacao:{codigo,nome}, catalogo, pode_reverter, contexto_extra?, sessaoId, threadChave, respostaId}` (`index.ts:763-790`; client `useChatAuraFlow.ts:97-130`).
2. **System prompt** = two blocks (`index.ts:812-832`):
   - *stable, cached* (`cache_control: ephemeral`): rules + `CATÁLOGO DE NÓS:` JSON + 2 few-shot graphs;
   - *dynamic, not cached*: `[AGORA em São Paulo: ...]` (the model has no clock), automation name, `Canvas contém fluxo existente: SIM|NÃO`, `Reversão disponível: sim|não`, the current graph, and optional `[CONTEXTO DO HOST]` (host-specific interview instructions, max 2000 chars).
3. **Tools** (`index.ts:174-261`): `read_contexto`, `read_automacoes_existentes`, `buscar_pessoas`, `perguntar_usuario`, `reverter_fluxo`, `propor_fluxo`.
4. **Loop** (max 8): stream a turn -> execute tool_uses -> append tool_results -> repeat until the model stops calling tools.
5. **SSE events** to the client: `{t:"status"|"turn"|"delta"|"done"|"erro"}` plus `:hb` heartbeat every 10 s (avoids gateway 504; first byte leaves immediately). `done` carries `{resposta_texto, sugestoes[], perguntas[], usage, turno_id}`.
6. **Accept**: the front shows a `PropostaFluxoCard` (BFS-ordered node list, runs the *real* `validarGrafo`), buttons "Aplicar no canvas"/"Recusar".

### Prompt rules worth copying (`regrasBase`, `index.ts:556-575`)
- Always call `read_contexto` before the first proposal; **never invent** tag/stage/funnel/audience/instance IDs.
- `propor_fluxo` carries the **whole graph**; when editing, keep all surviving nodes **preserving their ids**.
- Convention: insert a 3-second `ESPERA` before every `ENVIAR_MSG` (anti-WhatsApp-block).
- `{{saida.<id>.<field>}}` variables only from **ancestor** nodes.
- If canvas has an existing flow, **ask** edit-vs-replace before proposing (`perguntar_usuario`).
- Entry filter (who may enter) must **always** be aligned with the user (node `FILTRO` id `__filtro_entrada__`, no edges).
- All questions must go through `perguntar_usuario` (rendered as buttons + free text), all pending questions combined in **one** call, end the turn with at most 1 sentence.
- Person named in the request -> `buscar_pessoas` first; never invent email/phone; several matches -> ask which one (one option per record with a `rotulo`).
- Agenda funnels (`tipo=AGENDAMENTO`) cannot use "Entered a stage" trigger; use trigger `AGENDAMENTO` with `config.status_consulta`.
- Time triggers: never schedule an hour that already passed today.

### Schemas
`propor_fluxo` input (`index.ts:~225`):
```json
{ "nome": "string?", "resumo_mudanca": "string?",
  "grafo": { "start": "id", "nodes": [{"id","kind","tipo?","acao?","config?","condicao?","label?"}],
             "edges": [{"source","target","ramo?"}] } }
```
`perguntar_usuario` input: `{perguntas:[{pergunta, opcoes:[2..5 strings]}]}` -> server assigns `id:"q0.."`, trims to 5 options, rejects questions with < 2 options.

### Validation: `validarGrafoServer` (`index.ts:380-505`) - returns ALL problems at once
Checks (all derived from the received catalog + `read_contexto` cache):
- node ids unique, every node spec exists in catalog (`kind/tipo/acao`); `FILTRO` max 1, fixed id, no edges;
- required config fields (`!` in DSL) present and non-empty; list fields non-empty;
- `ref(x)` fields exist in company data (`validarRef`: funil, etapa, tag, publico, campo_personalizado, instancia) and the error lists valid options (`Válidos: 12 (Leads), 14 (Pacientes)...`);
- `criteria` filters: `field` must be in `cnn_publico_field_catalog`;
- ≥ 1 trigger, trigger has no incoming edge, edges' endpoints exist;
- branch consistency: `CONDICAO` needs `ramo: "entao"|"senao"`; `SWITCH` ramo = a rule id or `"default"`; `ROUND_ROBIN` ramo = an output id; "padrao" nodes must not carry `ramo`;
- `{{saida.X.*}}` references must point to an existing **ancestor** (BFS over incoming edges);
- business rule: `ENTRADA_ETAPA` on an AGENDAMENTO funnel is rejected with advice.

On failure the tool_result is: `O grafo tem N problema(s) — corrija TODOS e chame propor_fluxo de novo:\n- ...` with `is_error:true`; the model retries inside the same loop. On success `normalizarGrafo` sets `schema:"grafo-v1"`, `start`, `pos:{0,0}` (layout is done client-side with `autoLayout`) and stores the proposal. Only the **last valid** proposal becomes the card (`sugestoes[0]`, `tipo:"FLUXO"`, status `pending`).

### Output and how the user accepts it
Output = a `sugestao` `{id:"sug-0", tipo:"FLUXO", titulo, descricao:"N nó(s) · gatilho X · <resumo>", payload:{nome, grafo}, status:"pending"}` (`index.ts:~1010`). Nothing is persisted by the edge. Where accept goes depends on the **host** that embeds `AuraFlowPanel`:

| Host | Accept behavior | File |
|---|---|---|
| Editor of an existing automation | Applied to canvas as **unsaved draft**; snapshot pushed to undo stack (max 10); user must click Save | `src/pages/AutomacaoEditorPage.tsx:319 aplicarProposta` |
| Editor of a NEW automation | Apply + **create immediately** (fix for "I asked, Aura proposed, nobody clicked Save, automation never existed" on 26/09/2026) | `AutomacaoEditorPage.tsx:aplicarECriar` |
| `/automacoes` list page (FAB) | Accept = automation **created and saved** | `src/features/automacoes/AuraFlowPagina.tsx:53 criar` |
| Marketing "Criar fluxo" modal | Aura interviews first; "Usar este fluxo" then footer asks a name; created **paused** in the "Marketing · Criativos" folder | `src/features/marketing/postagens/CriarFluxoAuraModal.tsx` |
| Agenda "Comunicar em lote" dialog | Host **re-injects** the target and start (see below); created **active** | `src/features/agenda/SolicitarAuraFlowDialog.tsx` |
| Headless (Aura Connect "Criar aqui" card, Aura BI "Programar envio") | 1 request -> 1 graph; caller validates and persists | `src/features/aura-flow/gerarFluxoHeadless.ts` |

**Safe-activation rule** (`src/features/automacoes/propostaAura.ts:55-86`, `decidirAtivoDaProposta`): the persisted automation's `ativo` is decided by code, not by the model.
- entry filter restricted to specific person(s) (`pessoa_id` eq/in) -> born **active**;
- only one-shot `SCHEDULE_CRON` with `frequencia:"data"` -> born **active** (confirmation is the safeguard);
- anything broad (event or recurring trigger without person filter) -> born **PAUSED** "so the human reviews who enters" (born from the `criar_followup v1` incident that hit the whole base).

Other safety nets: `motivoParaNaoAplicarProposta` (`modeloNoFluxo.ts:664`) blocks applying a proposal that would drop an `ENVIAR_MODELO` node (Aura doesn't know that node yet); `SolicitarAuraFlowDialog.preparar` strips any model-made `FILTRO`, forces trigger to `SCHEDULE_CRON` at a locally computed start, injects `pessoa_id in (selected ids)` as entry filter, and allow-lists actions to `ENVIAR_MSG/SMS/EMAIL/NOTIFICAR_USUARIO` + `ESPERA/CONDICAO`. **Rule of the house: whoever calls Aura Flow always re-validates deterministically before persisting** (`validarGrafo` client-side; target/start never come from the conversation).

Revert: `reverter_fluxo` tool returns a `REVERTER` suggestion; only valid if `pode_reverter` true; user confirms with a click (snapshot lives in the editor, not the edge).

### Example: "create a post-consult follow-up flow" (realistic)
Canvas empty, user types: *"Quero um follow-up depois da consulta: dois dias depois mandar WhatsApp perguntando como foi."*
1. Aura calls `read_contexto` -> receives funnels/stages/tags/audiences/instances + allowed `condicoes_fields`.
2. Because entry filter must be aligned, it calls `perguntar_usuario`:
```json
{"perguntas":[
 {"pergunta":"Quem deve entrar neste fluxo?","opcoes":["Todos os pacientes atendidos","Somente quem tem a tag 'Retorno'","Somente leads"]},
 {"pergunta":"Qual mensagem enviar?","opcoes":["Como foi sua consulta?","Pesquisa de satisfação","Lembrete de retorno"]}]}
```
UI shows buttons + free field (`PerguntasCard`); user clicks. The answer is composed into one text message `"<pergunta> <resposta>"` per line and sent as the next turn.
3. Aura calls `propor_fluxo`:
```json
{"nome":"Follow-up pós-consulta","resumo_mudanca":"2 dias após consulta finalizada, WhatsApp de acompanhamento",
 "grafo":{"start":"gatilho","nodes":[
  {"id":"__filtro_entrada__","kind":"FILTRO","condicao":{"combine":"AND","filters":[{"field":"tag","op":"eq","value":12}]}},
  {"id":"gatilho","kind":"TRIGGER","tipo":"AGENDAMENTO","config":{"status_consulta":"Finalizado"}},
  {"id":"espera_2d","kind":"ESPERA","config":{"valor":2,"unidade":"d"}},
  {"id":"espera3s","kind":"ESPERA","config":{"valor":3,"unidade":"s"}},
  {"id":"msg_followup","kind":"ACAO","acao":"ENVIAR_MSG","config":{"conteudo":"Oi {{pessoa.name}}, como foi sua consulta? Podemos ajudar em algo?"}}],
 "edges":[{"source":"gatilho","target":"espera_2d"},{"source":"espera_2d","target":"espera3s"},{"source":"espera3s","target":"msg_followup"}]}}
```
(field names for `condicao`/units are illustrative; the real values come from the catalog). If the model had used tag id 999 that doesn't exist, the tool_result would be `nó "__filtro_entrada__": ... tag 999 não existe. Válidas: 12 (Retorno), ...` and it re-proposes.
4. Server returns `done` with `sugestoes:[{tipo:"FLUXO", titulo:"Fluxo: Follow-up pós-consulta", descricao:"4 nó(s) · gatilho AGENDAMENTO · 2 dias após..."}]`.
5. User clicks "Aplicar no canvas" (editor) or "Criar automação" (list page). `montarBaseDeProposta` strips the FILTRO into `condicao_entrada`, runs `autoLayout`, derives `tipo_trigger/trigger_config` from the first trigger, slug with suffix; flow is tag-filtered (not a person filter) so it is created **PAUSED** and the toast says "revise quem entra e ative".

### Gaps vs ADR
The ADR says `ler_conversas_anteriores` is also in `aura-flow`; **it is not wired there** (only in `aura-jornadas`, `aura-jornadas/index.ts:5053`). Aura Flow conversation continuity is only via `history` (last 10 msgs) + `grafo_atual`.

---

## A2. Aura Gráficos (`aura-graficos`) - clinical chart generator for the patient record

### Purpose
In the medical-record "Gráficos" sheet, the professional describes what to track ("peso x idade", "pressão sistólica e diastólica", "biometria fetal CA") and Aura returns **either ≤3 clarifying questions or a chart proposal**. Files: `supabase/functions/aura-graficos/{index,catalogo,validar}.ts`, front `src/features/graficos/CriarGraficoDialog.tsx`, `useAuraGraficos.ts`.

### Golden rule: no clinical number ever comes from the model
- Reference curves (percentiles) live in DB table `grafico_referencias`; the model only points to a `ref_key`.
- `faixa_normal` (normality band) was **removed from the contract** ("health data without a reliable source doesn't enter the chart"). Only `eixo_y_min/max` exists, and it is *frame* (where to look), never drawn as a band, never clamps data, doesn't count as reference.
- If no official reference covers it -> type `serie` with the patient's own points.

### One catalog = tool enum + prompt + validator
`catalogo.ts` (`CATALOGO_VERSAO = 4`) is the single source of truth. `TIPOS_GRAFICO` (10 types) and `MEDIDAS` (`peso|altura|imc|pc|livre`) generate: the tool's `enum`, the prompt block `catalogoBloco(refs)` (injected as first user message), and the valid-list text inside validator errors.

Chart types: `curva` (percentile vs official ref, x = age in months, ref required), `serie` (by date, no ref), `serie_multi` (2-4 measures same unit), `barras` (monthly counts), `empilhado` (parts of a whole), `rosca` (latest-instant composition), `dispersao` (exactly 2 measures, units may differ), `kpi` (latest value + variation + percentile), `velocidade` (gain per month/week), `tabela` (printable follow-up table). Each spec declares `eixosX[]`, `referencia: oficial_obrigatoria|opcional|proibida`, `minMedidas/maxMedidas`, `mesmaUnidade`.
X axis: `data`, `idade_meses` (**decided by data**: only when an official ref anchors it; never requestable by the model), `idade_gestacional_semanas` (fetal biometry, always with measure `livre` + label, never with a `ref_key`, window default 14-42 weeks, max 45).

### Tool and loop
Tool `montar_grafico` (called exactly once; deliberately *not* `strict` because the fetch is raw and `strict` rejects `minItems/maxItems`) with `{mensagem, perguntas[<=3, 2-5 options], proposta: null | {titulo,tipo,medida,medida_label,medidas[],sexo,ref_key,eixo_y_unidade,eixo_y_min,eixo_y_max,eixo_x,eixo_x_min,eixo_x_max,fontes[<=4]}}` (`index.ts:138-236`).
Other tools: `web_search_20260209` (max 3) and `web_fetch_20260209` (max 2, only URLs already in the conversation; a pasted link is the **primary source to read before anything else**). `tool_choice:auto`.
Loop (`MAX_LOOPS=6`, deadline 120 s) handles real states: `pause_turn` (resend), `montar_grafico` call, `end_turn` without tool (one backstop), `max_tokens`/deadline (text fallback). Extra rules enforced in code:
- **Question rounds, not turns**: client sends `perguntou:true` on Aura bubbles that carried questions; max 2 rounds; after 1 answered round a `[SISTEMA]` hint says "don't ask again: propose or say what is missing".
- Question written as prose (ends with `?`/`:`) without buttons -> one correction ("prose question doesn't become a button").
- Rejected proposal -> `tool_result is_error` with all errors + valid lists; up to `MAX_CORRECOES=2`; the last attempt pushes the always-valid path ("propose type `serie`"). After giving up the user sees a human message, never the raw error list.

### Validation (`validar.ts`, `validarEspec(p, refs)`)
Accumulates **all** errors. Checks: type/measure in catalog; `ref_key` exists and its domain (min/max months computed from stored points) intersects the requested window; type-specific rules (`curva` requires ref; `serie*` rejects `ref_key`; `medidas[]` same unit for summed types; dispersion exactly 2); `livre` requires unit and scale `eixo_y_min<eixo_y_max` both numeric; gestational axis rules; title ≥ 3 chars and **URLs stripped** (`limpar`); `fontes` = society+year only, links dropped. Normalization: unit forced to canonical (`peso kg, altura cm, pc cm, imc kg/m²`) with a warning, sex forced `U` on fetal axis, `faixa_normal` discarded with warning.
Output spec (`GraficoEspec`, `src/features/graficos/tipos.ts`):
```json
{"v":1,"tipo":"curva","medida":"peso","sexo":"auto",
 "eixoX":{"kind":"idade_meses","min":0,"max":228,"ticksEm":"anos"},
 "eixoY":{"unidade":"kg"},
 "referencia":{"origem":"ref_key","refKey":"oms_peso_idade"},
 "fontes":[{"sociedade":"OMS","ano":"2006"}]}
```
`origemReferencia` is only `"oficial"` or `"nenhuma"` (legacy `"ia"` kept only for old rows).

### Cache (per company)
`aura_graficos_cache` (`UNIQUE(empresa_id, hash_contexto)`, key `graf:g4.<CATALOGO_VERSAO>:<model>|<normalized text>`), 30-day TTL read-side AND purged by cron `20 4 * * *`. **Per company, not global** because free text may contain patient data. Cached only when: first turn, text only, no attachment, no URL, no web usage, no error. A cached proposal pointing at a `ref_key` is re-validated against current references before being served. `forcar:true` bypasses. `CACHE_V` must be bumped when SYSTEM/schema/validator changes.

### Output and acceptance
Response `{mensagem, perguntas[], proposta: {titulo, espec, medida, fontes, origemReferencia}, web_uses, cache?, turno_id}`. The dialog shows a proposal card with live preview (`CriarGraficoDialog.tsx:450-505`); **only the latest proposal is savable** and the Save button lives inside the card. On save (`FolhaGraficos.tsx:736`) the chart becomes a "MEU modelo" row (table with RLS, client-direct) and is attached to the consultation. `comChavesDeMedidaLivre` gives each `livre` measure its own key so two free charts don't share points. Attachments: up to 2 (images or PDF, ~4.5 MB each) as base64 -> Claude vision/document blocks; **never stored** (audit logs only mime).

### Sensitive by design
Edge sets `sensivel:true` on every audit row (decided in the edge, never from the body), thread key `aura-graficos:v1:<empresa>:<codAgenda>:<abertura>`, linked to `pessoa_id`/`cod_agenda`.

### Example
User: *"acompanhar circunferência abdominal do feto"* -> catalog says gestational axis, measure `livre`. First turn may return a single question round (e.g. "unidade: mm / cm", "até que semana: 42 / 40"). Answer -> proposal:
```json
{"titulo":"Circunferência abdominal fetal","tipo":"serie","medida":"livre","medida_label":"Circunferência abdominal fetal",
 "sexo":"U","ref_key":null,"eixo_x":"idade_gestacional_semanas","eixo_x_min":14,"eixo_x_max":42,
 "eixo_y_unidade":"mm","eixo_y_min":50,"eixo_y_max":400,"fontes":[]}
```
If the model sent `ref_key:"oms_peso_idade"` here, validator replies "tipo/eixo gestacional não aceita ref_key" and it corrects. Scale 50-400 mm also powers an entry guard: typing "18" asks "did you mean 180 mm?".

---

## A3. Aura BI (`aura-bi` edge + chat in `aura-jornadas` context `bi`) - analytics agent

### Important structural note
`aura-bi` itself is **not a chat LLM**. It is a deterministic, whitelisted **query engine + CRUD for the BI board** (3752 lines) with one small LLM action (`traduzir`). The conversational "Aura BI" analyst is the `contexto:"bi"` of `aura-jornadas`, which calls `aura-bi?action=data` as a tool. Front shell: `src/features/bi/AuraBi.tsx` (FAB + `JornadasChatAura contexto="bi"` + the catalog filtered by the user's permissions).

### Principle (`aura-bi/index.ts:1-9`)
"The LLM/client NEVER runs SQL." Anything (chat, automation node, UI card) sends a `ChartConfig`, validated against the dataset catalog, executed through parameterized PostgREST/RPC with `empresa_id` **always injected from the session**, aggregated in memory/DB, returned in chart-ready shape.

### ChartConfig contract (`index.ts:225-247`)
```ts
{ dataset, tipo: kpi|linha|area|barras|barras_linha|barras_h|empilhado|rosca|pizza|funil|heatmap|lista,
  dim?, dim2?, measure, filtros?:[{campo, op: eq|neq|gte|lte|in, valor}],
  periodo?: {preset} | {de,ate}, limite? (default 12, cap 50), distintos?, ordem?, lista? }
```
Datasets (whitelist, each with `dims`, `measures`, `filtros`, optional `nota` warning what it does NOT answer): `agendamentos, financeiro, pessoas, orcamentos, senhas, comissoes, notas_fiscais, assinaturas, assinatura_cobrancas, atendimento, dre, funil`; lists (named records): `proximos_agendamentos, ultimos_pagamentos, aniversariantes_mes...`.

`validarConfig` (`index.ts:777`) returns all errors with valid lists embedded: unknown dataset/dim/measure/filter, op not in set, `in` needs non-empty array ≤ 50, ≤ 8 filters, chars `& ( ) ,` forbidden in values (PostgREST injection), `dim` required except kpi, `barras_linha` can't take `dim2`, fan-out (procedure) can't combine with creator fields (otherwise it silently returned zeros), atendimento-specific combos (`validarAtendimentoBi`), and period presets only from `PRESETS_OK`; half-windows are rejected ("`de` without `ate` would silently become 'last 30 days'").

### Actions of the edge (`?action=`)
`catalogo, painel` (sectors + charts, bootstraps seed cards, returns policy per dataset), `data` (execute), `consultar` (same data normalized + `resumo` text + `kpi`, **no AI**, used by the automation node `CONSULTAR_BI` on every run: "zero tokens per execution"), `traduzir` (natural language -> config, LLM), `opcoes` (filter options), `insights` (per-sector one-line insights, no AI: current vs previous period delta, peak, top mover), `curadoria-visao-geral` (idempotent seed by title), CRUD (`setor-*`, `grafico-*`, `pin-*`), `enviar-agora`/`render-relatorio`/`profissional-stats`/`enviar-relatorio-profissional` (report PDF/text sending).

### The only LLM action: `traduzir` (`index.ts:3627 traduzirPedido`)
Used when building an automation node ("every Monday send me appointments by professional"). System prompt = catalog serialized one line per dataset including **labels** (not just keys: with keys only, "quanto gastei por categoria" mapped to `financeiro.categoria`, which is title *status*, not chart of accounts) + `GRAMATICA_CONFIG` + hard rules:
- period must be a **preset**, never `{de,ate}` ("the query is saved in a flow that runs weekly; a fixed date would freeze it"); "mês passado" = `mes_passado`;
- title must describe what the query *really* shows, divergence goes in `aviso`;
- if the request doesn't fit, build the closest query and explain.
Tool `montar_consulta` forced (`tool_choice:{type:"tool"}`), `config` is an *opaque object* (no properties, no strict) - the contract is enforced by the prompt and `validarConfig`. Loop: up to `MAX_CORRECOES=2` rounds feeding `Consulta rejeitada pelo catálogo:\n- ...` as `tool_result is_error`. Fallback model `claude-haiku-4-5` on 404. On success it **executes a preview** with the user's permissions and returns `{titulo, config, resumo, previa:{linhas<=12,kpi,total}, aviso?, correcoes, modelo}`; 422 with a human message after exhausting corrections.

### The chat analyst (aura-jornadas context `bi`, `index.ts:2090-2140, 6402-6480, 8786-8820`)
Tools: `consultar_dados` (config -> real numbers via `aura-bi?action=data` **with the user's own JWT** so dataset policy applies to Aura too), `propor_grafico` (validates + fetches a preview -> returns a `BI_GRAFICO` card, **not saved**), `listar_usuarios`, `montar_fluxo` (delegates to Aura Flow for scheduled report sending), `perguntar_usuario`.
Prompt rules: "NEVER state a number without `consultar_dados` in this turn"; `truncated=true` -> say it's a partial sample and reduce the period; one card per proposed chart; direct writes forbidden - chart is created by user's accept in the card (user picks the sector); scheduled/email report = automation via `montar_fluxo` after asking recipients with buttons.

### Governance (policy per dataset)
`_shared/bi-politica.ts` is a pure declarative table (`POLITICA_DATASETS`) tested in build: each dataset needs one of several permission keys (`ampla`) for clinic-wide view, may degrade to **own scope** (`escopo: proprio`, identity injected server-side from JWT: professional id / user email) or be blocked. Reason: before this, any member could call `action=data {dataset:"financeiro"}` and read revenue. `GATE_PROPRIO` lists actions with their own gate; any new action falls into the `relatorios_bi` gate by default. `enviar-agora` denies the whole request if one block is denied and refuses own-scope blocks (the send runs as service role and could not repeat the scope injection). 403 bodies carry no numeric field so the UI can't show a fake `R$ 0,00`.

### Example
User on `/bi`: *"quanto faturamos por convênio no último trimestre e quero acompanhar isso"*.
1. `consultar_dados {config:{dataset:"financeiro",tipo:"barras",dim:"convenio",measure:"valor",filtros:[{campo:"tipo",op:"eq",valor:"+"}],periodo:{preset:"90d"}},motivo:"receita por convênio"}` -> numbers; Aura answers insight first, bold numbers, ≤ 8 lines.
2. `propor_grafico {titulo:"Receita por convênio", config:{...}, span:1, setor_nome:"Financeiro"}` -> card with real preview; user picks the sector and confirms -> `grafico-criar`.
3. User: "me envia toda segunda por e-mail" -> `listar_usuarios` -> `perguntar_usuario` (recipients as buttons) -> `montar_fluxo` (Aura Flow headless; host sanitizer overwrites the `ENVIAR_RELATORIO` config with form values so the model can't alter recipient uuids; fallback to a deterministic 2-node graph if Aura Flow fails, `ProgramarEnvioDialog.tsx:178-212`).

---

## A4. Aura Exames (`aura-exames`) - exam suggestions with TUSS codes

### Purpose
In the "Solicitação de Exames" sheet, a compact strip (`AuraExamesFaixa`) proposes **groups of exams by diagnostic hypothesis** with clinical justification and the real TUSS code. **Propose-only**: nothing is written to the record; the professional includes items one by one, per group, or all.

### Two modes (`aura-exames/index.ts`)
- **caso** (case): input `{empresa_id, cod_agenda, contexto:{evolucao (anamnese, ≥120 chars, last 2000 kept), idade, sexo, comorbidades[], vitais, ja_solicitados[]}, forcar}`. Below 120 chars the AI is **not called** (cost guard, `motivo:"contexto_insuficiente"`). Cache per `(empresa_id, cod_agenda, hash(snapshot))`.
- **doenca** (`/dx`, `modo:"doenca"`): input only a disease name -> investigation panel. No patient data enters, so the cache is **global** (`empresa_id` = zero UUID, `cod_agenda="dx"`): "diabetes tipo 2" is generated once for the whole system.

### Model and tool
`claude-haiku-4-5` (cheap), forced tool `registrar_sugestoes` with `strict:true`:
```json
{"grupos":[{"titulo":"Controle metabólico - DM2","hipotese":"...","prioridade":"primaria|secundaria",
  "fonte":{"sociedade":"Sociedade Brasileira de Diabetes","ano":"2024"},
  "exames":[{"nome":"Hemoglobina glicada","termo_busca":"hemoglobina glicada","justificativa":"..."}]}]}
```
Prompt rules: justify each exam **only** from the anamnesis/patient data; no quantity cap (only qualitative cut: unjustifiable exams don't enter); no panel names - break into one exam per item; `termo_busca` in **TUSS vocabulary** (substance, not clinical jargon: "glicose" not "glicemia de jejum", "transaminase pirúvica" for TGP, "gama glutamil transferase"); `fonte` = society + year only, **no link/DOI** (the model has no internet); "You are decision support: the professional prescribes".

### The TUSS rule: code comes from the DB, never the model (`matcher.ts`)
Model proposes the term; `buscarTuss(termo)` calls RPC `catalogo_buscar_tuss(q, lim:8)` in batches of 8 with memo by term. Guard "wrong match is worse than no TUSS":
- candidate must contain the term's **head word** (`cabeca`, ignoring generic words like teste/prova/perfil);
- semantic criterion first: candidate must contain **all** significant words; ties favor official lab name (`- pesquisa e/ou dosagem`), name **starting with** the head, fewer extra words, then score, then shorter name;
- single-word terms only accepted if the official name starts with it or it's a sigla in parentheses (prevents "eletrocardiograma" matching "teste de exercício … eletrocardiograma");
- without all words: accept only if the candidate is a **subset** of the request (same exam, more generic) or score ≥ 0.6 with ≥ half coverage;
- fallbacks: retry with the head word alone, then with TUSS abbreviations (ultrassonografia -> US, radiografia -> RX, tomografia -> TC, ressonância -> RM, densitometria -> DMO).
Unmatched exams get `sem_tuss:true` and the UI shows "Sem correspondência TUSS exata". `validar()` dedupes the same exam across groups (case-insensitive) and drops exams without justification and groups without exams; strips URLs from `fonte`.

### Front
`useAuraExames` (react-query, key `["aura-exames", empresaId, codAgenda]`, `staleTime 30 min`, fires when sheet opens with ≥120 chars, `retry:0`), `useReanalisarExames` (`forcar:true`, user decides to pay for another AI round after editing the anamnesis). Errors never block the sheet. `AuraExamesFaixa` renders each group as a one-line chip (name + count + "+"); hover/click opens preview (exam, justification, TUSS, guideline); "include" flies a ghost to the sheet (`VooFantasma`, capped at 10 flights); already-in-document items are detected via `chaveItem` and shown checked; finalized document -> buttons hidden.
`AnexoAuraNode.tsx` is unrelated to suggestion logic: it is the first custom TipTap node ("anexo do botão direito") that embeds an attachment in the record as a sanitized `<div data-path=...>` (stores the storage **path**, never a signed URL, because URLs expire in 1 h) with visible text `[anexo: name]` so the PDF renderer doesn't drop it.

### Example
Evolution text: *"Paciente de 58 anos, diabética tipo 2 há 10 anos, queixa de formigamento nos pés e visão turva; HbA1c anterior 9,1%..."*. Output groups: "Controle glicêmico" (hemoglobina glicada -> TUSS match; glicose), "Rastreio de complicações microvasculares" (microalbuminúria, creatinina, mapeamento de retina), each with justification quoting the anamnesis ("queixa de formigamento nos pés -> neuropatia diabética"). "Ecocardiograma" with no clear TUSS -> shows "Sem correspondência TUSS exata" instead of a wrong code.

---

## A5. Aura Checagem (`aura-checagem`) - mechanical follow-through checker (no AI)

### Purpose
"Memória Aura F7": a nightly job that decides whether **actions Aura/CRM recorded for a person** were actually carried out, using only verifiable links. **It never uses AI** ("otherwise learning would become hallucination") and **never writes `avaliacao`** (effectiveness "did it work?" is a human judgement via buttons).

### Schedule and gates
pg_cron `0 23 * * *` UTC (20:00 SP), service role only (`isServiceRole`). Per company: `checarLiberacao(empresa, "aura_memoria")` -> `config_aura.checagem_ativa === true` (**fail-closed**, default OFF) -> actions in `crm_pessoa_backlog` with `tipo='acao' AND status='aberta'` having `tarefa_codigo` or `cod_automacao` (max 200 per company, oldest first). Actions without a link are skipped (human registers the result).

### Verdict logic (`checarAcao`, `index.ts:~50-118`)
- linked **task**: gone -> `nao_cumprida` (excluded); `concluida_em` set -> `cumprida`; `status=cancelada` -> `nao_cumprida`; due date older than 24 h without completion -> `nao_cumprida` (overdue); otherwise still waiting (null).
- linked **automation**: any `cnn_automacao_execucao` of that person in that flow with `estado='concluida'` -> `cumprida`; all executions `erro|dlq|cancelada` -> `nao_cumprida`; none/in progress -> wait.

### Writes (idempotent)
Inserts a `crm_pessoa_backlog` row `tipo='resultado'`, `origem='aura_checagem'`, `parent_codigo = action`, `metadata.evidencia`, `created_by_name='Aura Checagem'`; checks for an existing result by `parent_codigo` before inserting (crash-safe); then PATCHes the action's `status` to `cumprida|nao_cumprida`. Logs a `checagem_rodada` row in `aura_acoes` with counts. Supports `dry_run` and single `empresa_id`.

### Example
Aura CRM suggested "ligar para Maria até sexta" and a task was created (`tarefa_codigo=881`) and stored as an `acao` in the backlog. Friday 20:00 the cron finds task 881 `concluida_em` set -> writes `resultado` "Cumprida: Ligar para Maria" with evidence `{via:"tarefa", concluida_em, concluida_por}` and marks the action `cumprida`. The CRM dossier tool (`ler_backlog_pessoa`) later shows plan -> action -> result chain, and a human can add `avaliacao: efetiva|sem_efeito`.

---

## A6. Aura Tarefas (`aura-tarefas-cron`) - scheduled task-productivity analyst

### Purpose and schedule
Twice a day, per company with open tasks, an LLM reads a snapshot of open tasks and **proposes** up to 10 actions (reassign, reschedule, prioritize, nudge the owner, assign from queue, one overview). pg_cron `30 10 * * *` and `30 16 * * *` UTC (07:30 and 13:30 SP) with `{rodada:"manha"|"tarde"}`; manual body `{empresa_id?, rodada?, dry_run?}`. Service role only.

### Pipeline per company (`processarEmpresa`, `index.ts:~236`)
1. entitlement `aura_tarefas`;
2. global monthly token cap (`config_global.teto_tokens_mes`, RPC `aura_tokens_mes`);
3. Anthropic key (`resolverChaveIA`);
4. **idempotency**: skip if `aura_acoes` already has `tool='tarefas_rodada'` with `payload->>rodada = "<date>-<manha|tarde>"`;
5. snapshot via RPC `tarefas_analise(p_empresa)` -> `{agoraSp, tarefas[{codigo,titulo,prioridade,status,vence_em,responsavel_email,fila}], equipe[{user_id,email,nome}], cargaPorResponsavel, filaPorEtapa}`; no tasks -> skip;
6. **expire** all old `pendente` suggestions (`status='expirada'`) - each round re-evaluates everything, "old advice doesn't accumulate";
7. single-shot call, `claude-haiku-4-5`, `max_tokens 4000`, forced strict tool `registrar_sugestoes`, retry once on 429/5xx;
8. **deterministic validation** (`validarSugestoes`) - "the AI proposes, the code checks";
9. insert into `tarefa_sugestoes` (`status='pendente'`, `rodada`), notification bell `crm_notificacoes` type `aura_tarefas` (link `/tarefas?aura=1`), cost row in `aura_acoes` with `usage`.

### Tool schema (`TOOL_REGISTRAR`)
`{sugestoes:[{tipo_acao: reatribuir|reprazar|priorizar|cobrar|atribuir_fila|resumo, tarefa_codigo?:int, para_email?, nova_data? (ISO future ≤ +90d), nova_prioridade?: baixa|normal|alta|urgente, texto?, motivo (1-2 concrete sentences citing snapshot data)}]}`.

### Prompt rules
Use only `tarefa_codigo`s in the snapshot and emails from `equipe`; never reassign to current owner; `atribuir_fila` only for `fila:true` tasks (pick from the stage's team or lowest load); `cobrar` = short cordial message sent to owner; priority order: urgent overdue > stuck queue > overload > due today/48 h; at most one `resumo`; "quality > quantity: if nothing useful, return only the summary".

### Deterministic validator rules
Drop if: type unknown, empty motive, unknown task code, duplicate `(task:type)`, target email not in team, reassign to same owner, `atribuir_fila` on non-queue task, date not future or > 90 days, priority invalid or equal to current, `cobrar` without text or owner. `reatribuir` on a queue task is **converted** to `atribuir_fila`. Payload is enriched with titles/user ids from the snapshot (`para_user_id`, `responsavel_atual`).

### Acceptance (front)
`src/features/tarefas/useTarefaSugestoes.ts:108 useAceitarSugestao`: the *human click* executes the action via normal task hooks (so events/bells happen as usual): reassign -> `responsavel_user_id/email`; reprazar -> `data_vencimento`; priorizar -> `prioridade`; cobrar -> timeline event `comentario` with `origem:"aura"` + direct bell to the owner; resumo -> mark read. Then status `aceita`/`rejeitada` with `resolved_by_email`. List polled every 120 s.

### Example
07:30 snapshot: Dr. João has 7 overdue tasks, task #512 "Confirmar exames da Sra. Lúcia" is in queue for 3 days, #530 due yesterday. Output: (1) `atribuir_fila` #512 -> recepcao@ ("menor carga em cargaPorResponsavel: 1 tarefa"), (2) `reprazar` #530 -> +3 days ("prazo estourado, cobrar não resolveu"), (3) `cobrar` #498 "Oi João, a tarefa X está atrasada há 3 dias, consegue concluir hoje?", (4) `resumo` "7 atrasadas concentradas em 1 pessoa; fila parada na etapa de exames". The manager sees a bell "Aura Tarefas: 3 sugestão(ões)" and accepts/rejects each.

---

# PART B - Cross-cutting persistence and governance

Sources: `docs/adr/0001-conversas-aura.md` (ADR, 24/09/2026, owner decisions 1-6 + technical D1-D8), `docs/database/aura.md`, `_shared/auditoria-chat.ts`, `_shared/memoria-conversas*.ts`, `aura-chat-resumo`, baseline `supabase/migrations/20270202000000_baseline.sql` (earlier migrations are squashed; originals under `supabase/migrations-archive/`).

## B1. Why it exists
Before: copilots kept history only in browser `localStorage`; the legacy table `cnn_aura_jornadas_chat` sat behind the `cnn_` prefix (front can't read, RLS dead letter) and only recorded the happy path. When the owner asked to analyze "why Aura Horários errs when we ask for many slots" there was nothing to analyze. Also LGPD art. 37 (no audit trail = FIND-024, HIGH). Decision: persist **every page Aura** (22 `aura-jornadas` contexts + `aura-chat` + `aura-flow` + `aura-graficos`), history follows the user across devices, Aura can consult a summary of previous conversations, AI summaries ON by default with per-clinic toggle.

## B2. Data model

### `aura_chat_threads` (one per `empresa_id + user_id + thread_chave`)
Key columns: `id bigserial`, `empresa_id`, `user_id` (memory owner), `aura` (registry slug: `aura_horarios`, `aura_flow`, `aura_graficos`...), `edge` (`aura-jornadas|aura-chat|aura-flow|aura-graficos|front`), `contexto`, `thread_chave` (≤200; **unit of continuity across devices**), `titulo` (1st user message ≤120), `pessoa_id`, `cod_agenda`, `sensivel` (OR of rows), counters `turnos/erros/aceites`, `primeiro_turno_em/ultimo_turno_em`, `limpa_em` (user's "clear conversation": panel rehydrates only what is newer; audit keeps all), summary fields `resumo`, `resumo_json`, `resumo_em`, `resumo_turnos` (idempotency), `resumo_modelo`. `UNIQUE(empresa_id,user_id,thread_chave)`. **Never inserted by the edge**: created by trigger.

### `aura_chat_mensagens` (append-only, one row per event)
`papel ∈ user | assistant | tool_call | erro | aceite`. All rows of one request share `turno_id` (UUID generated in the edge at request start and returned in `done`/JSON), ordered by `seq`. Columns: `thread_id`, `thread_chave`, `sessao_id` (per hook mount), `msg_id` (client bubble id for exact cross-device merge), `conteudo` (≤8000, `truncado`), `midia` (`{tipo,path,mime,nome,duracao_seg,anexos}` - **never signed URL nor base64**; audio content = transcription), `tool_name`, `tool_input` (≤4 KB or `{_truncado,bytes,chaves,preview}`), `tool_output` (`{ok, erro≤300, resumo≤200, ms}`), `sugestoes` (cards, ≤16 KB, to rehydrate), `perguntas`, `sugestao_id` + `evento ('aceita'|'desfeita')` for `aceite` rows, `modelo` (NULL for canned/cache), `stop_reason`, `latencia_ms`, `usage` (tokens incl. cache read/creation, `turnos`), `pessoa_id`, `cod_agenda`, `sensivel`, `erro_codigo` (`sem_chave|bloqueada|sem_permissao|anthropic_4xx|anthropic_5xx|anthropic_rede|tool|interno`), `erro_detalhe` (≤300), `extra` (`thread_derivada`, `cache`, `backstops`, `correcoes`, `web_fetch_requests`...).
One turn = `user` (seq 0) -> `tool_call`... -> `assistant` **or** `erro` (with the tool calls that already ran). Example for Aura Flow: rows `user`, `tool_call read_contexto`, `tool_call perguntar_usuario`, `assistant` (with `perguntas`).

### Trigger and helper (`_shared/auditoria-chat.ts`)
- `montarLinhasTurno` is **pure** (tested in Node `scripts/test-auditoria-chat.mts`); `auditarTurno` does 1 batched POST (`return=minimal`), **best-effort, never throws**. Error paths use `await` before closing the stream/response (a `void` could die with the isolate); happy path uses `void`.
- `uniformizarLote`: PostgREST rejects batches whose objects have different keys (`PGRST102`), which silently dropped turns (incident 24/09/2026); missing keys are filled with null or the table default for NOT NULL columns.
- Only real users are audited: `service_role` and non-UUID users are skipped **with a logged reason** (`service_role`, `sem_usuario`, `sem_empresa`).
- Missing `threadChave` is derived `deriv:<edge>:<aura>:<sessaoId|turnoId>` + `extra.thread_derivada=true`; invalid `sessao_id` -> NULL, still writes.
- Trigger `trg_aura_chat_mensagens_bi` (BEFORE INSERT, SECURITY DEFINER, `EXCEPTION -> WARNING`): upserts the thread, sums counters, sets title and `sensivel OR`, links `thread_id`. Audit **never blocks** a response; on failure the row enters with `thread_id` NULL.
- Thread keys (`src/features/aura-jornadas/chaveThread.ts`): `aura-flow-chat:v1:<empresa>:<codAutomacao|nova>[:<suffix>]` (suffixes: `pagina`, `fabrica`, `headless`), `aura-graficos:v1:<empresa>:<codAgenda|x>:<abertura>`, `copilot:v1:<empresa>:<chatId>`, per-person keys for Pós/Captura.

### Other tables used by these Auras
| Table | Role | Notes |
|---|---|---|
| `aura_acoes` | cost + audit of tools (`tool='turno'`, `tarefas_rodada`, `checagem_rodada`, `resumo_conversa_aura`) | `usage` jsonb with `fonte_chave` (empresa/sistema); readable **only by company admin** (`usuario_eh_admin_empresa`); written only by service role |
| `tarefa_sugestoes` | Aura Tarefas proposals | `tipo_acao` CHECK, `status pendente/aceita/rejeitada/expirada`, `rodada`, `resolved_by_email`; unique partial per round |
| `crm_pessoa_backlog` | per-person memory ("Memória Aura") | `tipo resumo_conversa/observacao/plano/acao/resultado`; `origem aura_resumo/aura_crm/aura_checagem/usuario`; chain plano->acao->resultado via `parent_codigo`; `status` only on `acao`; `avaliacao` only on `resultado` and never written by AI; guard trigger blocks cross-company and placeholder person |
| `aura_exames_sugestao` | exam suggestions cache | `UNIQUE(empresa_id,cod_agenda,hash_contexto)`; global `dx` row with zero UUID |
| `aura_graficos_cache` | chart proposals cache | per company, 30-day purge |
| `aura_sugestoes_registro` | CFM Res. 2.454/2026 durable record of AI suggestions accepted/undone **in the medical record** | append-only; only RPC `aura_sugestao_registrar` (17 params, DEFINER, `user_id = auth.uid()` never a param). Raw chat is audit, **not** the record |
| `aura_agente_config` | versioned agent config (`draft -> publicada -> arquivada`, `payload jsonb`, `versao`) | for the WhatsApp agent, not the creator Auras |
| `aura_agente_liberacao` | entitlement per Aura per company (row company > row global default > allowed) | written only by `super-admin` edge; read by `checarLiberacao` |
| `cnn_configuracoes_empresa.config_aura` | per-clinic toggles blob | see B4 |

## B3. Memory model
- **Memory is per user, per Aura** (owner decision 5), not team/clinic.
- **Memory enters by tool, never in the system prompt** (`ler_conversas_anteriores`, `{quantas 1..10 default 5, periodo_dias 1..180 default 30}`): the stable system block is cached (`cache_control` in Aura Flow, `montarSystemComCache` in aura-jornadas); injecting summaries that change per conversation would break the cache every turn. The tool is *prepended* to the tool list and a short static rule (≤ 80 words) goes in the stable block: 1 cache miss at deploy, then zero. It reads `aura_chat_threads` filtered `empresa_id, user_id, aura, sensivel=false, resumo not null, ultimo_turno_em >= window`, formats `{quando (SP), titulo, resumo, aceites, pendencias}`, excludes the current thread (`memoria-conversas-db.ts:~60-85`). Wired into `aura-jornadas`; **not in `aura-flow`** despite the ADR.
- **Summary generation** = edge `aura-chat-resumo`, pg_cron `7,37 * * * *`. Eligible thread: `sensivel=false` AND `turnos ≥ 3` AND inactive ≥ 2 h AND last turn within 7 days (anti-flood) AND (no summary OR `resumo_turnos ≠ turnos`). Per company: toggle `config_aura.memoria_conversas` (**the only fail-open key**, `!== false`; read error = OFF) -> global token cap -> Anthropic key; per thread: entitlement of that Aura. `MAX_POR_RODADA = 25`. Model `claude-haiku-4-5`, forced strict tool `registrar_resumo_conversa`:
```json
{"titulo":"<=70 chars","pedido":"1 sentence","propostas":[<=5],"aceites":[<=5],"pendencias":[<=5],"resumo":"<=120 words pt-BR"}
```
  Prompt rules: record only what is in the transcript; **no names, CPF, phone, email**; no clinical numbers/diagnoses; "accepted" only what shows `[aceite]` or the user confirmed; Aura failures become pendencias. Post-processing `redigirContatos()` (regex CPF/phone/email -> `[removido]`) and `cortarPalavras`. Transcript sent to the model = first 60 rows, papers `user,assistant,tool_call,aceite,erro`, **without `tool_input`** (largest column, may carry third-party PII). Concurrency: PATCH conditioned on the read `resumo_turnos` (`return=representation`); 0 rows = another round won -> skip `corrida`; a new turn between read and PATCH self-heals next round. Cost ≈ US$0.0045 per thread, logged as `resumo_conversa_aura`.
- **Per-person memory** (`crm_pessoa_backlog`, tool `ler_backlog_pessoa`): same on-demand dossier pattern, gated by `config_aura.resumo_conversa_auto`, `automacoes_personalizadas`, `checagem_ativa`.
- **Cross-device history**: the panel rehydrates the thread from `aura_chat_mensagens` (React Query), shows old cards as read-only "Proposta anterior"; "Limpar conversa" calls RPC `aura_chat_thread_limpar` (sets `limpa_em`; audit unaffected).

## B4. Sensitive data and LGPD
- `sensivel=true` is decided **in the edge, never by the body**: all of `aura-chat` (prontuário/exames) and `aura-graficos`. It is OR-propagated to the thread. Sensitive threads are **excluded from AI summary and from the memory tool**.
- Reading others' conversations requires `aura_conversas` permission AND, if sensitive, `prontuario_leitura` (same ruler as finalized medical records). Superadmin reads via RPC only metadata: title masked `[conversa clínica — sigilo]`, `resumo` NULL, sensitive messages omitted (`super_admin_aura_chat_threads/_mensagens`, service-role only, called by `super-admin` edge) - "superadmin gains no power inside the clinic via RLS".
- Limits: `conteudo` 8 KB, `tool_input` 4 KB, `sugestoes` 16 KB, media without URL/base64, attachments logged only as `{mime}`.
- Retention: **180 days**, cron `aura-chat-purga-v2` `50 5 * * *` -> `aura_chat_purga(180, 5000)` (batched delete by id, then orphan threads; EXECUTE revoked from everyone incl. service_role, runs as postgres). Caches: graficos 30 d (`20 4 * * *`), tema 30 d. `aura_sugestoes_registro` no purge (record of the medical act). `aura_exames_sugestao` no purge registered.
- Accepted risk AR-008 (`accepted_risks.md`): texto claro with PII/health data for 180 d; mitigations RLS/sensivel/prontuario_leitura/no superadmin clinical content; pseudonymization is Phase 2 (FIND-025). Reopen triggers: second clinic in the system, different retention request, superadmin needing clinical content.
- Legal basis cited: LGPD art. 6 III, 11, 37; CFM Res. 2.454/2026.

## B5. RLS / permissions
- Front reads `aura_*` **directly** with `supabase.from(...)` always with `.eq("empresa_id", ...)` first (the CI guard `check-tenant-empresa-id` does not cover `aura_*`; manual discipline). `cnn_*` is closed to the front (grants revoked, event trigger re-revokes after DDL, `check-cnn-direct-access.mjs`), which is why the legacy table was dropped and the new ones use the `aura_` prefix.
- Policies: only `FOR SELECT TO authenticated` on both tables, `USING (aura_chat_pode_ler(empresa_id, user_id, sensivel))`:
```
aura_chat_pode_ler(p_empresa, p_autor, p_sensivel) =
    auth.uid() IS NOT NULL
AND active link in empresa_usuarios
AND ( p_autor = auth.uid()
      OR ( user_tem_permissao_empresa(p_empresa,'aura_conversas')
           AND (NOT p_sensivel OR user_tem_permissao_empresa(p_empresa,'prontuario_leitura')) ) )
```
- GRANTs (append-only): `anon` nothing; `authenticated` SELECT; `service_role` on messages SELECT+INSERT only (**no UPDATE/DELETE**), on threads SELECT + UPDATE **only the 4 summary columns**, no INSERT (trigger creates). The migration ends with a `DO` block that **fails the deploy** if any of this is violated.
- RPCs callable by `authenticated`: `aura_chat_aceite_registrar` (idempotent by `empresa,user,thread_chave,sugestao_id,evento`; membership guard first, error 42501) and `aura_chat_thread_limpar`. Everything else is service-role or cron only. Acceptance events of non-prontuário Auras (e.g. user applied an Aura Flow card) land in `aura_chat_mensagens` with `papel='aceite'`.
- Permission key `aura_conversas` (page `/aura-conversas`, reading others' conversations): Administrador = true by default; manager and others false (turned on in the Profiles screen). Own conversation needs no key.
- Entitlement per Aura (`aura_agente_liberacao`, Super panel): `SLUG_POR_CONTEXTO` maps aura-jornadas contexts to slugs (`crm->aura_crm`, `bi->aura_bi`, `horarios->aura_horarios`, `financeiro->aura_pagar_receber`, ...); slug must also exist in `src/features/agentes/registry.ts`. Fail-open by design ("business knob, not security"). Front gates with `useAuraLiberada(slug)` and the edge returns 403 `AURA_BLOQUEADA`.
- Data-level permissions inside tools: Aura BI queries run with the **user's JWT** so dataset policy applies; automation `consultar`/`traduzir` check `relatorios_bi`; Aura Flow edge checks only company membership (no `automacoes` permission check in the edge; the editor route/page gates it).
- UI: `/aura-conversas` (`src/pages/AuraConversas.tsx`, hook `src/hooks/useAuraConversas.ts`: threads infinite query by `ultimo_turno_em` cursor, `LIMITE_THREADS/LIMITE_MENSAGENS`, messages loaded on expand; `ThreadTranscricao.tsx` renders papers/tools/errors); superadmin `/super/agentes/conversas`.

## B6. Crons (UTC; SP = UTC-3)
| Job | Schedule | What |
|---|---|---|
| `aura-tarefas-manha` / `-tarde` | `30 10 * * *` / `30 16 * * *` | edge `aura-tarefas-cron` rodada manha/tarde (07:30 / 13:30 SP) |
| `aura-checagem` | `0 23 * * *` | edge `aura-checagem` (20:00 SP) |
| `aura-chat-resumo` | `7,37 * * * *` | edge `aura-chat-resumo` (thread summaries) - created from archived migration `20270102030000` |
| `aura-chat-purga-v2` | `50 5 * * *` | `aura_chat_purga(180,5000)` |
| `aura-graficos-cache-retention` | `20 4 * * *` | `aura_graficos_cache_purga(30,2000)` |
| `aura-tema-cache-retention` | `35 4 * * *` | `aura_tema_cache_purga(30,2000)` |
| `aura-resumo-conversa` | `*/15 * * * *` | per-person WhatsApp conversation summary -> `crm_pessoa_backlog` (gated by `resumo_conversa_auto`) |
All edge-calling jobs use `net.http_post` with a Vault service-role key; the edges compare it by **equality** with `SUPABASE_SERVICE_ROLE_KEY` (`isServiceRole`). Incident 14/10/2026: a Supabase key rotation made every cron 401 for 15 h; watchdog `monitor-chamadas-edge` (`*/5`) now alerts the superadmin at ≥10 401s in 10 min. Note: `docs/database/aura.md` still labels `aura-chat-resumo` as "previsto"; the edge, tool and toggle exist in code.

---

# Patterns worth copying (for the target system)

1. **Propose-only + deterministic validator + self-correcting loop.** Give the model a structured-output tool, validate *all* errors at once, return them as `tool_result is_error` with the list of valid values, cap corrections (2). Never show the raw error to the user; on give-up show a human message.
2. **Catalog as single source of truth**, serialized into: tool enum, prompt block, and validator error text (`aura-graficos/catalogo.ts`; Aura Flow sends the catalog per request from the front registry so new capabilities need no backend deploy; `catalogoParaPrompt` in aura-bi includes labels, not only keys).
3. **LLM never produces authoritative data**: IDs from `read_contexto`, percentiles/TUSS from the DB, numbers from `consultar_dados`; model supplies only the *term* or the *structure*.
4. **Safe activation defaults decided in code**: broad automations born paused, person-scoped born active; host re-injects target/start/filter and allow-lists actions regardless of what the conversation said.
5. **Structured questions** (`perguntar_usuario`/`perguntas`): buttons + free text, all pending questions in one call, max rounds counted in *question rounds* (client flags `perguntou`), anti-"question in prose" backstop.
6. **Cache with the right scope**: global only when the key contains no tenant/patient data (`/dx`, tema); per-company otherwise; TTL on read *and* purge; version key bumped on prompt/schema/validator change; web-dependent or error answers never cached.
7. **Memory by tool, not by prompt**, to protect prompt caching; summaries by cron with idempotency (`resumo_turnos`), compare-and-set PATCH, PII redaction after the model, sensitive threads excluded.
8. **Append-only audit with one-row-per-event and a shared `turno_id`**, best-effort writes that never block the user, trigger-maintained thread, DEFINER RPCs for the only client-writable events, and a migration self-test (`DO` block) that fails the deploy if privileges drift.
9. **Mechanical vs judgement**: the Checagem edge verifies only linked facts (task done, automation executed) and leaves "was it effective" to humans.
10. **Cron jobs idempotent per round** (`aura_acoes` marker `tarefas_rodada`), per-company gate chain (entitlement -> toggle -> token cap -> key), `dry_run` mode, expire-then-regenerate for stale suggestions.
11. **Cheap model where the work is classification/extraction** (Haiku for exams, tasks, summaries, translate fallback), Sonnet 5 for open-ended building (Flow, Gráficos).
12. **Fail policy by nature**: security gates fail-closed (`checagem_ativa`, toggles), business knobs fail-open (entitlement), audit never throws.

---

# File:line index

Aura Flow
- `supabase/functions/aura-flow/index.ts:1-48` design header (protocol of conversation); `:53-58` model/limits; `:174-261` TOOLS; `:285` `lerContexto`; `:380-505` `validarGrafoServer`; `:517-530` `normalizarGrafo`; `:556-575` `regrasBase`; `:578-` `temFluxoExistente`/`grafoParaPrompt`; `:736` `Deno.serve`; `:812-832` system blocks; `:~846-1010` run loop + tool execution; `:~1012-1040` sugestoes `FLUXO`/`REVERTER`.
- `src/features/aura-flow/{gerarFluxoHeadless.ts, useChatAuraFlow.ts, PerguntasCard.tsx, PropostaFluxoCard.tsx, AuraFlowPanel.tsx, tipos.ts}`; `src/features/automacoes/{propostaAura.ts:55-86, AuraFlowPagina.tsx:53, registry.ts:983, modeloNoFluxo.ts:654-680}`; `src/pages/AutomacaoEditorPage.tsx:319,~340`; `src/features/marketing/postagens/CriarFluxoAuraModal.tsx`; `src/features/agenda/SolicitarAuraFlowDialog.tsx`; `src/features/bi/ProgramarEnvioDialog.tsx:150-212`; `src/features/aura-jornadas/JornadasSugestaoBubble.tsx:3885`.

Aura Gráficos
- `supabase/functions/aura-graficos/index.ts:138-236` tool schema; `:~300` `Deno.serve`; `:~520-780` loop; `:789-902` cache write; `catalogo.ts:87-` `TIPOS_GRAFICO`; `catalogo.ts:246` `catalogoBloco`; `validar.ts:97` `validarEspec`; front `src/features/graficos/{useAuraGraficos.ts, CriarGraficoDialog.tsx:450-505, tipos.ts}`; save `src/components/prontuario/folha/FolhaGraficos.tsx:736`.

Aura BI
- `supabase/functions/aura-bi/index.ts:1-9` principle; `:225-247` ChartConfig; `:343-` DATASETS; `:777` `validarConfig`; `:2060-2080` `GATE_PROPRIO`; `:2157` `data`; `:2187` `consultar`; `:2246` `traduzir`; `:2497` `enviar-agora`; `:2596` `insights`; `:3627` `traduzirPedido`; `supabase/functions/_shared/bi-politica.ts`; chat tools `aura-jornadas/index.ts:2090-2140`, exec `:6402-6480`, prompt `:8786-8820`; front `src/features/bi/AuraBi.tsx`.

Aura Exames
- `supabase/functions/aura-exames/index.ts:23-90` prompts, `:92-` TOOL, `:~150` `resolverTuss`, `:~185` `validar`, `:~215` handler (modes); `matcher.ts` `buscarTuss`; `src/hooks/useAuraExames.ts`; `src/components/prontuario/folha/AuraExamesFaixa.tsx`; `src/components/prontuario/folha/FolhaTipo.tsx:357`; `src/components/prontuario/AnexoAuraNode.tsx`.

Checagem / Tarefas
- `supabase/functions/aura-checagem/index.ts:50-118` verdicts, `:~120-190` processarEmpresa; `supabase/functions/aura-tarefas-cron/index.ts:35-36` types, `:~100-150` tool, `:~155` SYSTEM, `:~210-300` `validarSugestoes`, `:~320-395` processarEmpresa; front `src/features/tarefas/useTarefaSugestoes.ts:108`.

Persistence
- `docs/adr/0001-conversas-aura.md`; `docs/database/aura.md` (map `:13`, threads `:40`, messages `:75`, RLS `:120`, memory `:163`, config_aura `:674`, crons `:688`, retention `:756`); `supabase/functions/_shared/auditoria-chat.ts` (limits `:29`, `montarLinhasTurno`, `auditarTurno`); `_shared/memoria-conversas.ts`, `_shared/memoria-conversas-db.ts`; `supabase/functions/aura-chat-resumo/index.ts`; `_shared/entitlement.ts:50`; `_shared/custo-ia.ts`; `src/hooks/useAuraConversas.ts`; `src/features/aura-conversas/{tipos.ts, ThreadTranscricao.tsx}`; `src/features/aura-jornadas/chaveThread.ts`; baseline tables in `supabase/migrations/20270202000000_baseline.sql` (`aura_chat_threads:39315`, `aura_chat_mensagens:37948`, `aura_agente_config:39129`, `tarefa_sugestoes:55698`, `crm_pessoa_backlog:51215`, `aura_chat_aceite_registrar:7757`, `aura_chat_purga:7978`); cron SQL originals `supabase/migrations-archive/{20260757000000_aura_tarefas_cron, 20261023000000_aura_checagem_cron, 20270102030000_aura_chat_resumo_cron}.sql`.

Caveats: line numbers marked `~` are approximate; examples labeled "illustrative" use real field names but invented ids/values; exact node `config` field names (e.g. delay units) come from the registry catalog.
