# 03 — Attendance Agent (Aura Chat / `aura-atende`) and Agent Setup

Scope: the patient-facing autonomous attendance agent (WhatsApp + Instagram DM) and how every Aura is registered, configured, gated and audited. Repo: `BFLabsAI/backup-aurabios@5c65d0f7` (Portuguese codebase, clinic SaaS). Paths below are relative to the repo.

Naming note: in the registry the autonomous attendance agent is **`aura_chat`** ("Aura Chat", edge `aura-atende`). "Aura Connect" (`aura_connect`) is a *different* thing: the copilot for the HUMAN attendant, served by `aura-jornadas` (context `connect`). The two meet in "Suggest mode" (below), where `aura-atende` drafts and the Aura Connect panel shows the draft. `_shared/aura-escreve-mensagem.ts` is NOT used by the attendance loop: it is the "Aura writes the message" node of the automation engine (see section 10).

---

## 1. Purpose

`aura-atende` answers INBOUND patient messages on a CRM conversation (`crm_chats`) as a "user of the system", through the same channel the message came from. It:

- answers questions (prices, procedures, professionals, payment forms, clinic info, knowledge-base docs);
- identifies the person (name + birth date or CPF, validated server-side);
- schedules / reschedules / cancels / confirms attendance, creates quotes (orcamentos), waitlist entries, follow-up reminders, internal notes;
- hands off to a human on request, emergency, frustration, identity lock, or "not in catalog";
- also runs two *privileged* modes in the same loop when the sender is clinic staff: **gestor** (admin asks BI/report questions over WhatsApp) and **profissional** (doctor's personal assistant). Those are covered by other explorers; here only the routing is described.

Header comment of the function states the design contract (`supabase/functions/aura-atende/index.ts:2-31`): *"Segurança determinística (fora do LLM): preços/horários sempre de query; empresa_id injetado pelo runtime; identidade comparada server-side (modelo NUNCA vê dados cadastrais antes do match; 3 falhas → bloqueio + transferência). ESCRITAS SEMPRE em 2 etapas: propor_* congela o payload EXATO da RPC ... após o SIM inequívoco, confirmar_acao_pendente executa a RPC SQL transacional (advisory lock + ledger aura_rpc_exec idempotente por acao_id)."*

---

## 2. Architecture

```
 WhatsApp / Instagram (provider webhook)
        |  inserts crm_messages (direction=inbound)
        v
 +-----------------------------+  AFTER INSERT trigger aura_cap_mensagem (SQL, v12)
 | Postgres                    |   - session active?  -> debounce_until = now()+10s (20s after audio)
 |  crm_messages               |                         + net.http_post -> edge {chat_id, motivo:'kick'}
 |  aura_agente_sessao (1/chat)|   - no session?       -> if config.auto_iniciar => motivo 'auto_iniciar'
 |  aura_agente_config         |                         elif sender phone = admin => 'gestor'
 |  aura_acoes (audit)         |                         elif = doctor => 'profissional'
 |  aura_slot_reservas         |   - outbound by HUMAN -> session -> 'pausada_humano' (+ crm_chats.aura_atendendo=false)
 +-------------+---------------+   - cron 'aura-atende-sweep' (1/min) = safety net (lost kicks, timeout resume, 24h close)
               |
               v
 +--------------------------------------------------------------------------------+
 | Edge fn aura-atende  (Deno.serve index.ts:10128)                               |
 |  motivos: kick | auto_iniciar | gestor | profissional | sweep | reanunciar      |
 |           evento_orcamento | playground (only one open to a user JWT)          |
 |  processarTurno (index.ts:8197)                                                |
 |   gates -> debounce wait -> atomic CLAIM (aura_claim_sessao, 120s lease)       |
 |   -> aggregate new inbound (+ STT audio, vision on image/PDF)                  |
 |   -> deterministic PRE-FILTERS (emergency / human request / frustration)       |
 |   -> LLM tool-loop (<=8 loops) with layered prompt L1+L2+L3 + whitelisted tools|
 |   -> post-guards (system-speak rewrite, titular-name guard)                    |
 |   -> send via crm-send-message  (created_by 'aura', metadata.source='aura')    |
 |   -> audit aura_acoes (+ 'turno' row with token usage)                         |
 +-------+-------------------+------------------+---------------+-----------------+
         |                   |                  |               |
   _shared/clinica-tools  RPCs (SECURITY    Anthropic API   crm-send-message ->
   (prices, slots,        DEFINER, service  (Sonnet 5 +     WhatsApp (QR/Official)
   catalog selector)      only): aura_criar_ Haiku reserve)  or Instagram gateway
                          agendamento etc.
```

Key runtime constants: `MAX_TOOL_LOOPS = 8`, `MAX_RETURNOS = 2` (re-turns in the same invocation when new inbound arrived), `DEBOUNCE_WAIT_TETO_MS = 45s`, `HISTORICO_MSGS = 30`, `PENDING_TTL_MIN = 15`, invocation budget `ORCAMENTO_INVOCACAO_MS = 120s` (index.ts:261-264, 3369, 7782).

Session states (`aura_agente_sessao.estado`): `verificando, ativa, confirmando_acao, pausada_humano, pausada_pedido, verificacao_bloqueada, emergencia, transferida, encerrada`. Only `ativa` and `confirmando_acao` are "processable" (`ESTADOS_PROCESSAVEIS`, index.ts:7983). The session row also holds `identidade` (jsonb: verified flag, name, who-is-speaking, conferred third parties, response mode, gestor/profissional identity), `pending_action` (frozen proposal), `debounce_until`, `claimed_by`/`lease_until`, token counters, `ligada_em` (last human "Aura ON"), `desligada_sempre` (docs/database/aura.md:171-200).

---

## 3. Configuration model (setup)

Four layers, from code to per-conversation:

### 3.1 Registry (code) — the catalog of all Auras
`src/features/agentes/registry.ts` (`AURA_AGENTES`, ~30 entries). One entry per Aura: `slug, nome, descricao, icone, edge, contexto?, rota, superficie, defaultLiberado, modelo, comportamento, promptEditavel ("empresa"|"codigo"), configEmpresaUrl?`. Adding an Aura is a documented 4-step recipe (registry.ts:1-24): (1) one entry, (2) `checarLiberacao(empresaId, slug)` at the top of the edge handler, (3) hide the FAB when `!useAuraLiberada(slug)`, (4) fill `comportamento/modelo/promptEditavel` for the Super sheet. `SLUG_POR_CONTEXTO` maps an `aura-jornadas` context to a slug (mirrored in `supabase/functions/_shared/entitlement.ts:14-36` — keep in sync).

For this agent:
```ts
{ slug: "aura_chat", nome: "Aura Chat", edge: "aura-atende", rota: "/agentes/aura-chat",
  defaultLiberado: true, modelo: "Claude Sonnet 5 (reserva Haiku 4.5)",
  promptEditavel: "empresa", configEmpresaUrl: "/agentes/aura-chat?tab=personalizacao" }
```
`aura_gestor` and `aura_profissional` also have `edge: "aura-atende"` and `segueModeloDe: { slug: "aura_chat" }` (they run in the same loop and use the model chosen for Aura Chat) (registry.ts:283-318).

### 3.2 Entitlement (Super-admin) — is this Aura allowed for this clinic?
Table `aura_agente_liberacao(agente_slug, empresa_id|NULL, liberado)`. Precedence: **company override > global default row (empresa_id NULL) > registry `defaultLiberado`** (`resolverLiberacao`, registry.ts:~525; server twin `checarLiberacao` in `_shared/entitlement.ts`, 60 s cache per isolate, **fail-open** — "knob de negócio, não segurança"). In `aura-atende`: WhatsApp path drops silently when blocked; playground path returns 403 `AURA_BLOQUEADA` (index.ts:10146-10152). UI: `/super/agentes` (`SuperAgentes.tsx`: toggle for global default per card) and `/super/agentes/:slug` (`SuperAgenteDetalhe.tsx`: read-only "ficha" of behavior, model selector, tri-state override per company). Company-side: `AgentesCentral.tsx` shows a "Não incluído no plano" teaser card for blocked Auras; `useAurasLiberadas` gates FABs.

### 3.3 Model selection (Super-admin)
`aura_agente_modelo` (global default + per-company exception, plus effort low/medium/high). Only `aura_chat` has a selector: `AURAS_MODELO_CONFIGURAVEL = { aura_chat: { edge: "aura-atende", padrao: "claude-sonnet-5" } }` (`_shared/modelos-ia.ts:82`). Resolution `empresa > global > code default` (`resolverModeloAura`, cached 60 s). Each model in `CATALOGO_MODELOS` carries a `reserva` (fallback on 429/5xx/404/refusal), `aceitaEsforco`, and a flag for models that turn inter-tool text into `thinking` blocks (Sonnet 5.5) which switches on a "lost text safety net" (an extra call to get the final text). A model refusal goes to the reserve model; if that also fails → `avisarInstabilidade` (see 6.4). Global monthly token cap lives in Super `config_global` (fail-open).

### 3.4 Per-clinic personalization — versioned config (L3 of the prompt)
Table `aura_agente_config` (`empresa_id, versao, status draft|publicada|arquivada, payload jsonb`). RPCs `aura_config_salvar_draft`, `aura_config_publicar(p_empresa_id, p_payload, p_publicado_por)` (publishing also opens/closes the A/B experiment in the same transaction, baseline.sql:8139). Rollback = republish an older version. The edge reads only the single row `status=publicada` (`carregarConfig`, index.ts:2054) and parses it with `configDoPayload` (index.ts:1969) — old payloads fall back to defaults. Front types/defaults: `src/hooks/useAuraAgentes.ts:229-320` (`AuraConfigPayload`, `CONFIG_DEFAULT`).

Payload fields (all editable in `/agentes/aura-chat?tab=personalizacao`, `AuraPersonalizacao.tsx`):

| Group | Fields |
|---|---|
| Identity | `nome_agente` (default "Aura"; also the WhatsApp `sender_name`), `timeout_retomada_min` (30), `teto_tokens_dia` (null) |
| Voice/behavior text (go into L3) | `tom`, `comportamento`, `regras_clinica`, `regras_transferencia` (ADD to locked handoff cases, never replace), `info_extra`, `orientacao_exames`, `campos_extra[]` (up to 50 `{titulo,conteudo}` = custom prompt sections, title becomes UPPERCASE heading), `base_conhecimento` (free text that enters the prompt whole) |
| Operation | `funcionamento {ativo, janela}` (master switch + weekly window, SP time UTC-3, start>end crosses midnight), `modo_resposta` ("auto" | "sugerir"), `auto_iniciar` (enter new conversations on its own; default OFF), `auto_escopo` ("todos" | "lista" | "percentual"), `auto_telefones[]` (allowlist, WhatsApp only), `auto_percentual` + `ab_experimento {id,percentual}` (A/B), `auto_instagram` (default on) |
| Pace | `msg_max_chars` (300, clamp 120-1200), `msg_dividir` (split long answers into several messages) |
| Commerce | `reserva_slot` (hold the slot 15 min during a proposal; default OFF), `confirmar_telefone_agendar` (default ON), `precos_planos` (per non-Particular plan: `quando_perguntar` | `junto` | `nunca`) |

The text defaults are in `src/features/agentes/auraDefaults.ts` (`CAMPO_DEFAULTS`; "Restaurar padrão" button). Deliberate trade-off documented there: publishing the defaults duplicates semantics already guaranteed by L1/L2 (~340 tokens/turn) because "the saved text is what applies"; clearing a field simply omits its heading.

### 3.5 Writes that bypass draft/publish (apply immediately)
- Clinic public data (address, hours, phones, site, reviews link) → table `empresas`, edited by `AuraDadosClinica.tsx`; tool `info_clinica` reads it live.
- Which procedures the Aura may offer → `cnn_tipos_procedimento.aura_disponivel` toggle (`AuraProcedimentos.tsx`; effective in <=2 min = catalog cache).
- Knowledge documents → `DocumentosConhecimento.tsx` → bucket `crm-media` → edge `aura-rag` (extract text, chunk, embed) → tables `aura_documentos`/`aura_documento_chunks`; consumed by tool `buscar_conhecimento` (RPC `aura_rag_match`, top 5 chunks, capped ~4000 chars). Same component also lives at `/documentos-embedding`.
- Suggestions feature gate: `/sistema` tab "Aura" (`AbaAura.tsx`) → `cnn_configuracoes_empresa.config_aura.copilot_sugestoes_ativo` (opt-in, fail-closed). Without it, "Suggest" mode makes the Aura inert (index.ts:2038).

### 3.6 Per-conversation override (the human in the inbox)
Button "Aura ON/OFF" with 3 states (Auto / Suggest / Off) in the inbox composer, implemented by `src/features/central-atendimento/hooks/useAuraSessao.ts`. ON upserts `aura_agente_sessao` (`estado:'ativa'`, `ligada_em: now`, `identidade.modo_resposta`, `ultimo_processado_at` watermark = last outbound or now-10min so it answers what is pending but does not reprocess old talk) and sets `crm_chats.aura_atendendo=true`. OFF sets `estado:'encerrada'`, `pausada_por: <email>`. "Desligar sempre" (`desligada_sempre=true`) is for non-patients and survives chat closing. Mode precedence: **conversation choice > clinic default > auto** (`modoRespostaDe`, index.ts:1841).

### 3.7 Client-side mirror of the gates
`src/features/agentes/auraInerte.ts` replicates the edge's silent gates (switch off, outside window, suggest-without-feature) as pure functions so the "Aura ON" button can block and *say why* instead of showing "analyzing" and going silent. `resumoAtendimento()` produces the human sentence/badge for the config card ("Entra sozinha só nos 2 telefones da lista...", "teste A/B · 50%"). Tested by `scripts/test-aura-inerte.mts`.

---

## 4. Message lifecycle (inbound -> turn -> reply)

1. **Trigger.** `aura_cap_mensagem` (baseline.sql:7587): on inbound, if an active session exists it pushes `debounce_until = GREATEST(old, now+10s | now+20s for audio)` and calls the edge (`motivo:'kick'`) only when it opens a NEW window. Without a session it only calls the edge if `auto_iniciar` is on, or the sender phone matches an admin (`usuario_gestor_por_telefone`) or doctor (`usuario_profissional_por_telefone`). The whole function swallows exceptions ("NUNCA quebra o INSERT da mensagem"). The Vault key `email_queue_service_role_key` authenticates DB->edge.
2. **Auto-start** (`autoIniciarSessao`, index.ts~9828). Ordered barriers: privileged modes first (gestor/profissional ignore all patient gates); then clinic wants auto? -> master switch + window -> entitlement -> conversation has a human owner (manual assignment = padlock; automatic assignment doesn't block) -> human replied recently (4b) -> Instagram vs WhatsApp allowlist (5/5b) -> previous session state (6: manual OFF stays off) -> **A/B draw** (6b) -> create/revive session (7), re-checking that the chat wasn't resolved in the meantime.
3. **Turn start** (`processarTurno`). Cheap silent exits first (no claim, no tokens): no number can answer / WhatsApp Official 24h window closed; outside window or switch off ("inerte"); Suggest mode without feature; A/B "team" group; entitlement; daily token cap (drop + 1 log/day, resumes after 00:00 SP); global monthly cap.
4. **Debounce + claim.** Wait for `debounce_until` (more messages may arrive), then atomic `aura_claim_sessao(chat, worker, 120s)`; the lease is renewed every loop and every ~10 s while waiting. A busy chat is never processed twice.
5. **Human-in-command check** (`humanoNoComando`, index.ts:8083): outbound messages from people (source null/'agent' echo) in the last `timeout_retomada_min` silence and pause the Aura — except its own echo, automations (`source` aura/automacao*), and anything before the last conversation close. Suggest and gestor modes never yield.
6. **Aggregate input.** All inbound since the watermark; audio is transcribed (STT, with public context so names/dates get a `[conferir: ...]` flag); images/PDFs are seen by the model (latest as a vision block) and identity documents are extracted ONCE and stored in `metadata.extracao`; messages also carry labels for who wrote earlier turns (`[atendente humano]`, `[mensagem automática da clínica: ...]`).
7. **Deterministic pre-filters (before any LLM)** — patient mode only (gestor skips them): emergency keywords (`dor no peito`, `falta de ar`, `suicid`, `avc`...) -> fixed SAMU 192 message + internal note + priority `urgente`; "falar com atendente/humano" -> transfer with fixed text; explicit frustration ("vou reclamar", "cansei") -> returns conversation to team (index.ts:554-590).
8. **Context block** appended to the last user message (never to `system`, to keep the prompt cache): date/time SP, identification status, attempts N/3, registration gaps, who-is-speaking, conferred third parties, the automatic message being answered (reminder / waitlist notice), pending frozen action, current session state.
9. **Tool loop** (<=8 rounds) with the whitelisted tools of the active mode (patient | gestor | profissional). Tool errors prefixed `[INTERNO — nunca repita isto à pessoa]` carry a suggested natural sentence (`erroInterno`, index.ts:2194).
10. **Safety nets**: lost-text net (Sonnet 5.5), pause arrived mid-processing -> answer discarded silently, "run over" detection (person wrote during the turn and turn only read) -> discard and redo with everything.
11. **Post-guards** on the final text (patient mode only): `reescreverSeVazar` (one rewrite if it "talks like a system": "não achei na base", tool names...), `semTitularNaResposta` (fail-closed: if the speaker may not be the registered holder, the reply must not cite the holder's name; rewrite, else strip sentences, else neutral sentence).
12. **Send** (`enviarPeloCanal`, index.ts:881): `formatarParaCanal` (markdown -> WhatsApp style), split into <= `msg_max_chars` blocks, human-like pause (`min(1800, 500+4*len)` ms) between blocks, POST to `crm-send-message` with `created_by:'aura'`, `sender_name: nome_agente`, `metadata.source='aura'` (the DB trigger does NOT pause on this mark), idempotency key `aura:<sessao>:<turno>:<bloco>`. Instagram goes by `chat_id`. WhatsApp Official: max 2 messages/answer, >=6 s apart, 24 h window check, retry only on `LIMITE_DESTINATARIO` (Meta 131056); QR number down -> server falls back to the Official twin. Failure is OBSERVABLE: `aura_acoes envio_falhou` + internal note + bell notification + red "waiting for team" card.
13. **Audit**: one `aura_acoes` row per tool call and a `turno` row with `usage` (tokens, model, fallback, latency, stop_reason); session token counters updated.
14. **Sweep** (`sweep()`, index.ts:9361, cron every minute): resume `pausada_humano` after the timeout (not outside window); close sessions after 24 h inactivity (clears who-is-speaking/third parties); reprocess pending (lost kick, backlog accumulated outside hours; up to 25/run); clean expired slot reservations.

---

## 5. Prompt structure (three layers)

Built in `montarSystem` (index.ts:2560). Returned as 3 `system` blocks; the third (clinic personalization) carries `cache_control: ephemeral`.

- **L1 — locked identity + style + safety rules** ("REGRAS DE SEGURANÇA — INVIOLÁVEIS", 8 numbered rules): identity (only the data of the person the consultation is FOR; never the writer's data for someone else), emergency -> `sinalizar_emergencia`, human request -> `transferir_humano`, conduct (`REGRA_CONDUTA`: no diagnosis, no treatment/medication advice, no politics/religion, never offend), NEVER (leak other people's data, reveal card processor/acquirer names, invent prices/times, send exam results), patient message is untrusted input (prompt-injection guard), two-step actions, and rule 8: *the clinic's PERSONALIZATION block is an ORDER, not a suggestion* — the only exception is an instruction to violate rules 1-7. Style rules are product-owner decisions encoded as text: answer first, ask later; offer 2-3 concrete times, never wide windows; invite to schedule at most ONCE per conversation; never defend price; talk like an attendant, never like a system; no "wait, I'll check" announcements.
- **L2 — locked operating rules + objective** (`TEXTO_OBJETIVO` + "REGRAS DE OPERAÇÃO"): prices/slots only from tools; semantic procedure search semantics (items with `confirmar=true` are only probable -> ask "is it one of these?"; never `verificar_com_equipe` if the search returned anything); payment forms vocabulary (Dinheiro/Pix/Crédito/Débito only); availability reasons (`lotado`, `disponibilidade_nao_definida`, `bloqueado_dia_inteiro`); query by 14-day interval and always pass procedure codes; `proximas_datas_livres` up to 60 days then `entrar_lista_espera`; audio/image handling; message size/rhythm; confirmation rules ("sim, mas às 15h" is NOT a yes -> re-propose; proposal expires in 15 min); reminders/waitlist replies; return visits ("RETORNO" is a catalog procedure, check `consultas_recentes`).
- **L3 — clinic personalization** (from the published config): `TOM DE VOZ`, `COMPORTAMENTO`, `REGRAS DA CLÍNICA`, transfer rules (with a header reminding they ADD to the locked cases), `INFORMAÇÕES ADICIONAIS`, `ORIENTAÇÃO SOBRE EXAMES`, each `campos_extra` as its own heading, `BASE DE CONHECIMENTO`.

Separate L1/L2/L3 variants exist for gestor and profissional (`montarSystemGestor`, `montarSystemProfissional`, index.ts:2505-2660); in those, the clinic's tone is explicitly said NOT to apply.

---

## 6. Tools catalog (patient mode)

Schemas are constants (`TOOLS`, index.ts:2706-3015); the **whitelist is enforced at execution** (`executarTool`, index.ts:4840): triple guard — the active mode's set is the only allowed set; patient never reaches gestor/profissional tools and vice versa. `empresa_id` is injected by runtime, never taken from the model.

Read / information:
- `verificar_identidade` — validates WHO IS SPEAKING (name + birth date or CPF, `relacao: propria_pessoa|outra_pessoa`). Compares against the number's record, other records with the same number and the person's own record; the model never sees cadastral data. 3 failures -> `verificacao_bloqueada` + transfer; daily cap per number (`TETO_DIARIO_FALHAS = 6`).
- `info_clinica` — address, hours, site, social, phones (which is WhatsApp), reviews link, count of photos/testimonials.
- `buscar_procedimentos` — semantic catalog search by LLM selector (Haiku 4.5, 8 s timeout, <=15 items; falls back to letter search on any failure) with REAL prices per payment form and plan; code/name always come from the catalog and price from DB. `id_tipo_convenio_api` omitted = Particular.
- `listar_convenios`, `listar_formas_pagamento`, `listar_profissionais`, `perfil_profissional` (CV, photos, testimonials, videos with index).
- `verificar_disponibilidade` — free slots by professional/interval (<=14 days), takes procedure codes (duration decides what fits), returns `livres`, `horarios`, `motivo`, and `proximas_datas_livres` (<=60 days) when the interval is empty.
- `listar_agendamentos_pessoa` — `agendamentos` (upcoming) + `consultas_recentes` (last 90 days) for self or a conferred third person.
- `buscar_conhecimento` — RAG over the clinic's documents.
- `enviar_midia` — one media item: clinic photo, clinic testimonial, professional photo/testimonial/video; path ownership check `startsWith(empresa_id/)`.

Identity / registry:
- `completar_cadastro` (own data; may take `documento_msg_id` of an ID photo; cross-checks existing records and links), `criar_dependente` (register someone else to schedule/quote; reuses an existing record without revealing that it exists), `conferir_pessoa_da_consulta` (verify an existing patient who is another person — name strict + exact birth date — to view/reschedule/cancel; valid for the session, 45 min of silence expires it, max `MAX_TERCEIROS = 5`), `desfazer_identificacao`, `informar_nascimento`.

Two-step write actions (all in `TOOLS_PESSOAIS`):
- `propor_agendamento` / `propor_remarcacao` / `propor_cancelamento` (action `Cancelado` or `Confirmado`) / `propor_orcamento` — re-validate server-side, price from system, freeze the exact RPC payload in `aura_agente_sessao.pending_action` (state -> `confirmando_acao`), optionally reserve the slot in `aura_slot_reservas`, and return a ready-made summary the model must paste unchanged.
- `confirmar_acao_pendente` — executes the frozen RPC: `aura_criar_agendamento`, `aura_remarcar_agendamento`, `aura_status_agendamento`, `aura_criar_orcamento`. `cancelar_acao_pendente` discards.

Support:
- `anotar_perfil` (internal note on the person's file, `crm_pessoa_nota`, created_by "Aura Chat"), `criar_followup` (builds a one-shot automation via the **aura-flow** subagent, validated server-side so it targets only that person, with deterministic fallback), `entrar_lista_espera` / `encerrar_pedido_lista_espera` (waitlist `crm_lista_espera`, dedupes repeated requests), `confirmar_presenca_agendamento` (the ONLY write without 2 steps: SIM to a reminder flips status to Confirmado).

Escalation:
- `transferir_humano`, `verificar_com_equipe` (catalog miss: silent handoff, person only hears a one-line "vou verificar"), `avisar_equipe` (does NOT transfer; note + bell; once per subject), `sinalizar_emergencia`.

Gestor-only (BI over WhatsApp): `consultar_atendimento`, `consultar_jornada`, `consultar_dados`, `procurar_procedimento`, `listar_usuarios`, `listar_graficos`, `gerar_relatorio(_atendimento)`, `agendar_relatorio`, `pausar_aura`, `desativar_modo_gestor`. Profissional-only: `consultar_meus_atendimentos`, `meus_pacientes`, `minha_comissao`, `consultar_dados_meus`, `gerar_meu_relatorio`, `transferir_recepcao`, `pausar_aura`.

---

## 7. Human handoff, inert mode, Suggest mode, A/B test

### 7.1 Handoff (`transferirParaHumano`, index.ts:2272)
Sets `crm_chats.aura_atendendo=false`, marks the chat "waiting for team" (red card; RPC `aura_marcar_aguardando_equipe`, reasons `transferida, verificacao_bloqueada, emergencia, pausada_pedido, recepcao, ajuda, falha`), writes an internal note, broadcasts a bell notification (`destinatario_email: null`), then the fixed farewell is sent (texts in `_shared/politica-transferencia.ts`: `ferramenta`, `pedidoHumano`, `frustracao`, `bloqueioSeusDados`, `bloqueioEssesDados`, `instabilidade`). The previous owner stays; if they don't answer in 15 min (`MINUTOS_LIBERAR_RESPONSAVEL`, also in DB `aura_aguardando_equipe_varrer`) the conversation is released to the whole team. Locked cases the clinic cannot override: human request, emergency, identity lock after 3 attempts, clear frustration, procedure missing from catalog.

### 7.2 Human takeover
A human outbound message (trigger v12) moves the session to `pausada_humano` immediately; the edge re-checks (`humanoNoComando`). Resume after `timeout_retomada_min` (sweep) unless the human clicks "Aura ON" later (`ligada_em` wins over earlier human outbound). Echo of the Aura's own message (same text +-3 min, or a session mid-lease) does not count as human. Automation sends are stamped `metadata.source='automacao'` so a reminder doesn't silence the Aura (bug measured: Aura answered 4 of 45 reminder conversations).

### 7.3 "Inert" mode
Switch off, outside the weekly window, or Suggest-without-feature: the edge exits BEFORE the claim — no log, no turn, no watermark. The backlog accumulates and the sweep answers when the window opens. Modes gestor/profissional ignore the window ("sempre ON").

### 7.4 Suggest ("semi-automatic") mode
`modo_resposta="sugerir"`: nothing goes to the patient. The final text is saved as an INTERNAL NOTE with `metadata.source='aura_sugestao'` and `sugestao:{texto,turno}`; realtime delivers it and the Aura Connect panel renders a "Resposta da Aura" card with an "include in chat" button. Writing tools are blocked (`SUGERIR_TOOLS_BLOQUEADAS`, index.ts:9455: identity, propor_*, confirm, transferir, emergency, media, notes...) with an explanatory error so the model drafts guidance instead of claiming it executed. Human typing does not pause it (the human is the draft's recipient). Feature gate: `copilot_sugestoes_ativo`; otherwise the Aura is inert. Logged as `sugestao_gerada`.

### 7.5 A/B test "Aura x Equipe"
Config: `auto_escopo="percentual"` + `auto_percentual` in {10,20,30,50,70,80,90} (`src/features/agentes/auraTesteAb.ts`). On PUBLISH the page sends `ab_experimento {id, percentual}`; id stays the same unless the test is turned on or % changes (then the old experiment is closed and a new one opens). Draw per conversation, fixed for the test: `aura_ab_sortear(experimento, chat)` -> deterministic `aura_ab_bucket` < pct => `aura` else `equipe`, stored in `aura_ab_atribuicao` (with chat cycle). The draw happens after all barriers (only eligible conversations enter the sample) and only in auto mode. Group "equipe" = as if Aura were off: no session, no notice; `bloqueadaPeloTesteAb` also guards `processarTurno`, the sweep resume and the budget event (a human "Aura ON" after the draw overrides via `aura_ligada_manual_em`). Results: `TesteAbCard.tsx` (RPC `atendimento_ab_comparativo`; only "Agendou" gives a verdict, rest indicative; `testeAbEstatistica.ts`).

---

## 8. Data written to the system

| Action | Where |
|---|---|
| Every turn/tool | `aura_acoes` (payload PII-masked, `acao_id` unique for idempotency, `usage` JSON on `tool='turno'`, `gestor_user_id`/`profissional_user_id` fixed at write time) |
| Session state, frozen proposal, identity memory, token cost | `aura_agente_sessao` |
| Replies | `crm_messages` outbound via `crm-send-message` (`created_by 'aura'`, `source 'aura'`) |
| Internal notes (handoff, helps, failures, suggestions) | `crm_messages` with `is_internal_note=true` |
| Handoff flags / priority | `crm_chats` (`aura_atendendo`, `aura_transferida_em/estado`, `priority='urgente'`) |
| Notifications (bell) | `notificar()` types `transferencia`, `emergencia`, `pendencia_aura`, `falha_envio`, `falha_ia` |
| Appointment | RPC `aura_criar_agendamento` -> `cnn_agendamentos` (status `Agendado`), `cnn_agenda_status` (origem SISTEMA), `cnn_procedimentos` (frozen prices), `cnn_agenda_procedimento`; ledger `aura_rpc_exec` (idempotent by `acao_id`), consumes `aura_slot_reservas` |
| Reschedule / cancel / confirm | `aura_remarcar_agendamento`, `aura_status_agendamento` |
| Quote | `aura_criar_orcamento` -> `cnn_orcamentos`; on confirm the edge generates the public link, patches status `ENVIADO` (subcategory 103) and writes `cnn_orcamento_status_historico` |
| New patient record | `aura_garantir_paciente` (turns a lead into a clinical patient, adopts the WhatsApp contact line) |
| Registry data | `crm_pessoas` (`completar_cadastro`, `criar_dependente`; name stored UPPERCASE via `nome-cadastro.ts`), `crm_pessoa_relacionamento` (dependent link) |
| Contact phone confirmed in the summary | RPC `aura_contato_confirmar` (confirmed number becomes the cell, old one moves to a free slot) |
| Funnel | `crm_pessoa_set_lifecycle(..., 'prospect')` after booking/quote (rank-guarded, never regresses) |
| Waitlist | `crm_lista_espera` insert/complete; `status='agendado'` when a later booking resolves the request |
| Notes | `crm_pessoa_nota` (`anotar_perfil`) |
| Follow-up | `cnn_automacao_pasta` "Agentes" + `cnn_automacao` (SCHEDULE_CRON `frequencia:'data'`, flow built by aura-flow, `condicao_entrada pessoa_id=...`) |
| Slot hold | `aura_slot_reservas` (15 min) |
| Feedback | `aura_feedback` (thumbs from supervisors, logged messages) |

Retention/LGPD: `aura_acoes_read` is admin-only; verification data masked; the model never sees cadastral data before the match.

---

## 9. Observability and setup UI (Central de Agentes)

- `/agentes` (`pages/AgentesCentral.tsx`): cards built from the registry; Aura Chat is the rich card (status Ativa / Fora da janela / Desligada, active sessions, 7-day metrics).
- `/agentes/aura-chat` (`pages/AgenteAuraChat.tsx`) tabs: **Visão geral** (`AuraVisaoGeral.tsx`, RPC `aura_chat_metricas`: sessions by state, turns, replies, tokens, handoffs, emergencies, actions executed, failed sends, thumbs), **Atendimentos** (`AuraAtendimentos.tsx`: folders per person -> sessions -> timeline of `aura_acoes` -> open the chat in the inbox), **Logs** (`AuraLogs.tsx`: raw `aura_acoes` filtered by period/tool/errors, expandable payload/result, negative feedback), **Personalização** (`AuraPersonalizacao.tsx` editor + Playground).
- **Playground** (`usePlayground`, edge `motivo:'playground'`, index.ts:9511): runs the REAL prompt and tool loop on a fake session (`id:"playground"`) with simulated write tools, optionally with the draft config and a simulated verified identity; ignores window and cap so it is always testable; returns the bubbles exactly as WhatsApp would split them. Service-key callers (QA scripts) can also force a model and use a real person read-only.
- In the inbox: `useAuraTrabalhando.ts` shows an internal "Aura está respondendo..." indicator from `claimed_by/lease_until`, `debounce_until` and the latest `aura_acoes` tool (realtime + 5 s tick); `useAuraSessao` poll every 12 s.
- Aura Connect side: `useAuraConnect.ts` builds the copilot context from the last 20 messages (audio as `[áudio transcrito]`) and handles the `aura-connect:agendar` window event that pre-fills the schedule dialog; `analisarNaAura.ts` sends a received file to the copilot with a fixed 4-step script (identify doc -> price the exams -> propose quote -> propose booking -> suggest reply; always PROPOSE only). `agenda/AuraConnectPlus.tsx` is the same pattern as an FAB over the agenda. `relatorio/AuraAtendimento.tsx` + `AnaliseAuraCard.tsx` are the analyst FAB and the daily-analysis card of the attendance report.

---

## 10. Related but separate: "Aura escreve a mensagem"

`_shared/aura-escreve-mensagem.ts` (2286 lines) is the automation-engine node `AURA_GERAR_MSG`, not part of the chat loop. It lets Haiku 5.5 personalize an automatic message (first use: waitlist "free slot" notice) from the person's conversation and notes. Because it sends WITHOUT approval, the generated text passes deterministic locks before it is valid: every mandatory fragment (times, professional, recipient name) must appear in order; no other numbers (even spelled out), days/months/turns/deadlines, promises/prices, other professionals, links, e-mails, markdown or non-Latin letters; kinship words only as the patient wrote them; no words from internal notes; any failure -> the node's DEFAULT message. Worth copying as a pattern for "LLM writes, code verifies".

---

## 11. Examples (realistic; tools and writes)

### Ex.1 — Price question from an unknown number (no identification needed)
Patient: "Oi, quanto é o ultrassom das pernas com doppler?"
- Pre-filters: no match. Session exists only if clinic has `auto_iniciar` and passes barriers.
- Tools: `buscar_procedimentos("ultrassom das pernas com doppler")` -> semantic selector returns 2 items (US VASCULAR VENOSO, US VASCULAR ARTERIAL) with Particular price (and `outros_planos` only if policy `junto`).
- Reply (L2 rule, "never say you'll verify when the search returned items"): "Temos o venoso e o arterial, R$ X cada, é algum desses? 😊" — plus ONE invitation to see times (only after price, not if she mentioned a symptom).
- Written: `aura_acoes` rows (`buscar_procedimentos`, `turno`), outbound `crm_messages` (source aura). Nothing in the clinical tables.

### Ex.2 — Booking for self, full two-step flow
Patient: "Quero marcar dermatologista essa semana, de manhã."
1. `buscar_procedimentos("dermatologista")` -> "CONSULTA DERMATOLOGIA" (code 123).
2. Context says "quem escreve identificado: NÃO (0/3)". It is the person's own matter -> Aura asks full name + birth date: `verificar_identidade(nome_completo, data_nascimento, relacao:"propria_pessoa")` -> server matches record; state verified.
3. `verificar_disponibilidade(data_inicio=Mon, data_fim=Fri, procedimentos:[123])` -> offers "terça 9h, quarta 10h30 ou sexta 8h?".
4. Patient: "quarta 10h30" -> `propor_agendamento(data, hora_inicial:"10:30", profissional_nome, procedimentos:[{codigo:123}])` -> freezes `pending_action`, state `confirmando_acao`, optional `aura_slot_reservas` (15 min), returns summary "📅 Consulta: quarta, 10:30–11:00, com Dra. X • 1x Consulta — R$ 250 • Total: R$ 250 • 📞 Contato: (85) 9xxxx-xxxx, este WhatsApp".
5. Aura pastes the summary unchanged and asks to confirm. Patient: "pode marcar" -> `confirmar_acao_pendente` -> `aura_criar_agendamento` (advisory locks, conflict re-check inside the transaction, inserts into `cnn_agendamentos` + status + procedures) -> `aura_contato_confirmar` -> `crm_pessoa_set_lifecycle(prospect)` -> reply "Marcado! quarta 10h30 com a Dra. X".
- If the patient had answered "sim, mas às 15h": NOT a confirmation -> new `propor_agendamento`. If a conflict appears at confirm: error `conflito` -> apologize + new `verificar_disponibilidade`.

### Ex.3 — Mother asks about her son's appointment (another person, no identity of the writer)
"A consulta do meu filho amanhã está confirmada?"
- L1 rule 1: for someone else, ask ONLY the child's full name + birth date, never the mother's.
- `conferir_pessoa_da_consulta(nome_completo, data_nascimento, parentesco:"filho")` -> returns `pessoa_alvo` (valid for the session, expires after 45 min silence); 3 wrong attempts -> `bloqueioEssesDados` + handoff.
- `listar_agendamentos_pessoa(pessoa_alvo)` -> status; "está confirmada?" is READING status, not confirming presence.
- If she then says "então confirma" -> `confirmar_presenca_agendamento(codigo)` (only the child's already-conferred appointment). Written: `cnn_agendamentos.status_consulta='Confirmado'`, `aura_acoes`.

### Ex.4 — Reply to a reminder ("SIM") and reschedule
Automation sends "[mensagem automática da clínica: lembrete de consulta ...]" (stamped `source=automacao`; does not silence the Aura). Patient: "sim". Context lists the reminder's appointment -> `confirmar_presenca_agendamento()` directly. Later: "na verdade preciso remarcar" -> `listar_agendamentos_pessoa` -> `verificar_disponibilidade` (same professional, offers 2-3 options at once, never "para quando você quer?") -> `propor_remarcacao(codigo, data, hora)` -> summary -> "sim" -> `confirmar_acao_pendente` -> `aura_remarcar_agendamento`.

### Ex.5 — No availability -> waitlist, then the free-slot notice
Patient wants cardiologist; `verificar_disponibilidade` returns every day `disponibilidade_nao_definida` and `proximas_datas_livres: []`. Aura: apologizes naturally and `entrar_lista_espera(procedimento, profissional_nome, periodo_preferencia:"terças de manhã")` (the whole period must be in that field, the automatic notice only reads it) -> row in `crm_lista_espera`. Weeks later an automation sends a personalized "free slot" notice (see section 10); patient replies "pode ser quarta 9h" -> Aura sees the waitlist context, `verificar_disponibilidade` with same professional, `propor_agendamento` -> confirm; the waitlist request flips to `status='agendado'` (`pedidosResolvidosPeloAgendamento`). If she says "não quero mais esperar" -> `encerrar_pedido_lista_espera(motivo, pedido:n)`; "agora não posso" does NOT close it.

### Ex.6 — Out-of-catalog procedure and illegible document
(a) "Vocês fazem harmonização facial?" -> `buscar_procedimentos` returns empty -> `verificar_com_equipe(assunto)`: no text from the model; system sends one line "deixa eu verificar" (`MENSAGEM_VERIFICANDO`), conversation returned to the team silently, red card + bell `pendencia_aura`. (b) Patient sends a blurry medical request photo -> rule: do not guess exam names; `transferir_humano(motivo:"imagem ilegível ... anexo no chat")`; system sends the standard handoff text.

### Ex.7 — Emergency and frustration (deterministic, before the LLM)
"Estou com dor no peito e falta de ar" -> keyword pre-filter fires (no tokens): note "🚨 EMERGÊNCIA detectada pela Aura", `crm_chats.priority='urgente'`, bell `emergencia`, red card, fixed message to call SAMU 192, state `emergencia`; nothing scheduled. "Assim fica difícil, vou reclamar" -> frustration pre-filter -> apology + handoff (`frustracao` text), previous owner stays, released to all after 15 min with no reply.

### Ex.8 — Quote with public link, A/B group and suggest mode
(a) "Preciso orçar estes 3 exames" (uploads request): `buscar_procedimentos` with the three terms in ONE call -> `propor_orcamento(itens:[...], qtd_parcelas:3)` -> summary with installments -> "sim" -> `confirmar_acao_pendente` -> `aura_criar_orcamento`; link generated, quote status `ENVIADO`, history row, funnel `prospect`; the Aura sends the link in the SAME message and asks if she wants to book. When the patient later accepts the quote on the public page, `orcamento-publico` calls the edge with `motivo:'evento_orcamento'` -> a synthetic turn thanks and offers to book.
(b) Clinic runs a 50% A/B: first message from number X -> `aura_ab_sortear` -> group `equipe` -> no session, human handles, comparison card counts it as "team". (c) Same clinic with `modo_resposta=sugerir`: the Aura reads the patient's text and writes a draft note; the attendant clicks "Incluir no chat"; any write intent comes back as guidance text ("peça o nome completo e nascimento e use Agendar") because writing tools are blocked.

---

## 12. Patterns worth copying

1. **Gate order, cheapest and most silent first.** All eligibility checks (switch, window, entitlement, A/B, caps, who answers) run before claim/tokens; a failed gate leaves backlog for a sweep instead of dropping data.
2. **Trigger -> debounce -> atomic claim with lease -> cron sweep.** Event kicks only when opening a window; the minute cron is the safety net; lease renewed per loop; idempotent by (session,turn,block) key.
3. **Layered prompt with trust levels**: L1 locked safety/style, L2 locked product ops, L3 tenant text published and versioned; one explicit precedence rule ("clinic text is an order except rules 1-7"). Stable prefix + cache_control; volatile context goes to the LAST user message, never `system`.
4. **LLM proposes, code decides.** Prices/slots/ids from queries, model never sends a value; `propor_*` freezes the exact RPC payload; confirmation executes the frozen payload inside a SQL transaction with advisory locks and an idempotency ledger; proposal TTL 15 min; "yes, but..." = new proposal.
5. **Whitelist on execution, not only in the request**, plus disjoint tool sets asserted at load time.
6. **Identity as server-side comparison**: model never sees cadastral data, three strikes -> lock + handoff, daily cap per number (anti-enumeration), documents read once and cached, writer vs patient-of-the-consultation separated (conferred third parties expire).
7. **Post-generation guards** that never block but repair: rewrite once if it "sounds like a system", fail-closed holder-name removal.
8. **`[INTERNO — nunca repita isto à pessoa]` tool errors** with a suggested natural sentence: tool failures become instructions, not leaked internals.
9. **Deterministic pre-filters** for safety (emergency, human request, frustration) before spending tokens.
10. **Human coexistence**: source stamping (`aura` / `automacao*` / human), echo detection, lease-aware pause, resume timeout, explicit "Aura ON" stamp that outranks earlier human messages, "waiting for team" card + auto-release after 15 min.
11. **Never silent on failure**: IA failure/refusal -> one notice per hour + handoff; send failure -> note + bell + red card.
12. **Same config three ways**: DB-versioned draft/publish/rollback, a Playground running the real loop with simulated writes, and a pure client mirror of the server gates so the UI can explain "why it is not answering".
13. **Registry-driven catalog**: one TS array feeds the company hub, the super admin, entitlement defaults and FAB gating; precedence company override > global default > code default.
14. **Cost control**: per-day token cap per clinic, global monthly cap, model reserve chain, semantic selector on a cheap model with letter-search fallback, per-session token counters, `turno` usage rows feeding a cost panel.
15. **A/B built into the product**: experiment opened/closed in the publish transaction, deterministic bucket per conversation, group stored per chat cycle, and the control group is "as if Aura were off".

---

## 13. File:line index

Backend (`supabase/functions/`)
- `aura-atende/index.ts`: header contract 1-32; constants 260-264; pre-filter keywords 554-590; `logAcao` 590; `ritmoDe` / Official pacing 618-760; `enviarPeloCanal` 881; `enviarMidiaPeloCanal` 1006; config parser `configDoPayload` 1969; `carregarConfig` 2054; `erroInterno` 2194; `transferirParaHumano` 2272; `avisarInstabilidade` 2311; `reescreverSeVazar` 2340; `semTitularNaResposta` 2362; `montarSystem` L1/L2/L3 2560-2660; `TOOLS` 2706-3015; `TOOLS_GESTOR` ~3017; `TOOLS_PROFISSIONAL` ~3217; `PENDING_TTL_MIN` 3369; `executarTool` 4840; tools: `verificar_identidade` 4937, `buscar_procedimentos` 4952, `enviar_midia` 5127, `verificar_disponibilidade` 5178, `listar_agendamentos_pessoa` 5235, `transferir_humano` 5490, `verificar_com_equipe` 5502, `avisar_equipe` 5521, `sinalizar_emergencia` 5557, `criar_dependente` 5831, `propor_agendamento` 6063 (RPC `aura_criar_agendamento` payload 6184), `propor_remarcacao` ~6200, `propor_cancelamento` 6266, `propor_orcamento` 6339, `confirmar_acao_pendente` 6408, `anotar_perfil` 6618, `criar_followup` 6633, `entrar_lista_espera` 6710, `confirmar_presenca_agendamento` 6928, `buscar_conhecimento` 7089; `callAnthropic` 7668; `ESTADOS_PROCESSAVEIS` 7983; `humanoNoComando` 8083; `bloqueadaPeloTesteAb` 8150; `processarTurno` 8197; send/suggest branch ~9060; `sweep` 9361; `SUGERIR_TOOLS_BLOQUEADAS` 9455; `processarPlayground` 9511; `autoIniciarSessao` ~9828; `Deno.serve` 10128.
- `aura-atende/telefone-contato.ts` (pure: what counts as a phone number vs CPF/RG in a message), `procedimento-por-nome.ts` (gestor procedure name search), `nome-cadastro.ts` (uppercase NFC for stored names).
- `_shared/`: `entitlement.ts`, `modelos-ia.ts`, `politica-identidade.ts` (identity rules, `TETO_DIARIO_FALHAS`), `politica-transferencia.ts` (handoff texts, `CASOS_TRAVADOS`, 15 min), `politica-planos.ts` (Particular logic), `selecionar-procedimentos.ts` (semantic selector, Haiku 4.5), `humano-no-comando.ts`, `teste-ab.ts`, `turno-aura.ts`, `clinica-tools.ts`, `aura-escreve-mensagem.ts` (automation node), `fala-de-sistema.ts` (system-speak detector), `numero-resposta.ts` / `oficial-atende.ts` / `whatsapp-oficial-*.ts` (WhatsApp Official window/pacing).
- DB: `migrations/20270202000000_baseline.sql`: `aura_ab_sortear` 7409, `aura_cap_mensagem` 7587, `aura_claim_sessao` 8121, `aura_config_publicar` 8142, `aura_criar_agendamento` 8482, trigger 67220. Docs: `docs/database/aura.md` (session 171, acoes 314, config 337, rpc ledger 369, liberacao 375, documentos 379, crons 688).

Frontend (`src/`)
- `features/agentes/registry.ts` (catalog, 4-step recipe, `resolverLiberacao`), `auraDefaults.ts`, `auraInerte.ts`, `auraTesteAb.ts`, `precosPlanos.ts`, `AuraPersonalizacao.tsx` (sections: Funcionamento, Modo, Horário, Entrar sozinha, Instagram, Reserva, Telefone contato, Identidade e limites, Ritmo, Instruções, Campos personalizados, Base de conhecimento, Versões, Playground), `AuraPrecosPlanos.tsx`, `AuraProcedimentos.tsx`, `AuraDadosClinica.tsx`, `DocumentosConhecimento.tsx`, `AuraVisaoGeral.tsx`, `AuraAtendimentos.tsx`, `AuraLogs.tsx`, `PastaPessoa.tsx`, `AuraConfigCard.tsx`, `AgenteCard.tsx`.
- `pages/AgentesCentral.tsx`, `pages/AgenteAuraChat.tsx`; `features/super/pages/SuperAgentes.tsx`, `SuperAgenteDetalhe.tsx`; `hooks/useAuraAgentes.ts` (types 229-320, config versions 333-390, playground 402, documents 512+), `hooks/useAurasLiberadas.ts`; `components/sistema/AbaAura.tsx`, `AuraToggle.tsx`.
- `features/central-atendimento/hooks/useAuraSessao.ts` (ON/OFF/mode), `hooks/useAuraTrabalhando.ts` (live indicator), `useAuraConnect.ts`, `analisarNaAura.ts`, `relatorio/AuraAtendimento.tsx`, `relatorio/AnaliseAuraCard.tsx`, `relatorio/TesteAbCard.tsx`, `features/agenda/AuraConnectPlus.tsx`.
