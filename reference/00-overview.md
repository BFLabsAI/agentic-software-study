# Aurabios — Auras (agents): overview and port model

Source: `BFLabsAI/backup-aurabios` at commit `5c65d0f7`. Map made 2026-12-21.

How to read this folder:

1. `00-overview.md` (this file): the mental model, the catalog and what to copy.
2. `01-prontuario-aura-and-no-master.md` (PT-BR): Aura Prontuário (edge `aura-chat`) and the "is there a master Aura?" question.
3. `02-page-auras.md`: the 22 page copilots (edge `aura-jornadas`).
4. `03-external-channel-agent-and-setup.md`: the autonomous WhatsApp/Instagram agent (edge `aura-atende`), its gestor and profissional modes, and how every Aura is set up.
5. `04-creator-auras-and-persistence.md`: Flow, Gráficos, BI, Exames, the cron workers, and the data model, memory, audit and LGPD.

---

## 1. The one-sentence model

An **Aura** is a catalog entry, the *registry*. It points to an **edge** (the runtime) and, for page Auras, to a **context** (the persona plus its tool set). The edge runs a Claude tool loop where **the model proposes and code decides**: reads are free, while every write is a `propor_*` proposal. That proposal is validated server-side and applied only after a human accepts it, or after a 2-step confirm in the WhatsApp agent. Everything is audited per turn.

## 2. Is there a master Aura?

**No.** There is no router or orchestrator agent. An Aura is selected by **where the user is**:

- the page, through a FAB/panel that sends `contexto`;
- the channel, a WhatsApp/IG message;
- the sender identity, admin or professional phone, which gives gestor or profissional mode inside `aura-atende`.

What exists instead is **peer delegation through tools**. A page Aura can call a specialist Aura as a tool:

- `montar_fluxo` calls `aura-flow` to build an automation.
- `perguntar_connect_plus` calls the agenda copilot.
- Aura BI chat calls the `aura-bi` query engine with the user's JWT.

The result comes back as a confirmation card. If you want a "master" in your software, it is a design choice to add: a router over the registry. Nothing like it exists here. Evidence for this is in `01-prontuario-aura-and-no-master.md` §10.

The closest thing to a "master" is **Aura Chat** (`aura_chat`). It is the only Aura whose prompt the clinic edits (draft → publish → rollback in `aura_agente_config`), it carries the model selector, and Gestor and Profissional "follow its model".

## 3. Layers (what to model in your software)

```
REGISTRY (catalog)       src/features/agentes/registry.ts — slug, nome, edge, contexto, rota,
                         defaultLiberado, modelo, comportamento, promptEditavel
   │
ENTITLEMENT              aura_agente_liberacao: company override > global default > registry default
   │                     front hides FAB (useAuraLiberada) · edge checarLiberacao → 403 AURA_BLOQUEADA
AUTHORIZATION            separate from plan: role permissions (financeiro, prontuario_leitura…),
   │                     identity from JWT / verified phone — never from message text
CONFIG                   per-company prompt (only Aura Chat) versioned; super-admin model choice;
   │                     clinic data, procedures "available to Aura", knowledge docs (RAG)
RUNTIME (edges)          aura-jornadas (22 contexts) · aura-atende (WhatsApp) · aura-chat (clinical)
   │                     aura-flow · aura-graficos · aura-bi · aura-exames · crons
TURN LOOP                context snapshot → system prompt (layers) → Claude tool loop (≤7–8 rounds, SSE)
   │                     → validators/backstops → reply + proposals
ACTION                   propor_* → card → accept → apply (front hook / RPC / action= route) → undo log
   │                     WhatsApp: propor_* → confirmar_acao_pendente → frozen RPC in tx + idempotency
AUDIT & MEMORY           aura_chat_threads / aura_chat_mensagens (append-only, by turno_id), aura_acoes,
                         sensitive flag, per-user/per-Aura memory via tool, 180-day retention
```

## 4. Catalog (27 Auras in the registry, plus the Checagem cron)

Grouped by archetype. This is the most useful lens for porting.

**A. Autonomous agent (acts alone, external channel)**
- Aura Chat (`aura-atende`): answers patients on WhatsApp/IG. It books, reschedules, cancels, quotes, handles the waitlist and follow-ups, and hands off to a human.
- Aura Gestor (`aura-atende`, gestor mode): admins talk on WhatsApp about metrics. It sends the PDF report and schedules recurring reports.
- Aura Profissional (`aura-atende` mode + page `profissional`): a professional's own stats, patients and commissions, plus a PDF.

**B. Page copilots (`aura-jornadas`, one context each). They read the screen, answer and propose actions.**
- Operations: CRM, Connect (human attendant copilot), Connect Plus (agenda), Horários, Locais, Orçamento, Pós Atendimento, Tarefas.
- Finance and analysis: Pagar/Receber (reads boleto by photo), Precificação, BI (chat), Atendimento (service analytics), Fluxo (live clinic map).
- Setup and onboarding: Configuração (company data, invites, structure), Config CRM (journeys, audiences, tags, checkpoints), Importações (spreadsheets → people/procedures, with before/after).
- Content: Marketing, Criativos (image generation + brand "manifesto" skill).
- Support: Dúvidas (product FAQ).

**C. Specialist creators (dedicated edge, structured output)**
- Aura Flow: conversation → full automation graph. It asks questions, proposes, validates the graph, and the user accepts.
- Aura Gráficos: clinical growth charts. Numbers come only from the reference table.
- Aura BI engine: Portuguese → validated `ChartConfig`, then a deterministic query.
- Aura Exames: case → exam groups + TUSS code from the DB matcher.
- Aura Prontuário (`aura-chat`): clinical copilot. It is read-only and suggests into the record with provenance validation.

**D. Background workers (cron)**
- Aura Tarefas: 07:30 and 13:30, analyzes the team's tasks and posts suggestions to the bell.
- Aura Checagem: 20:00, no AI, checks linked tasks and automations (a cron edge, not a registry entry).
- Aura Memória (`aura-resumo-conversa` / `aura-chat-resumo`): summarizes resolved conversations into curated per-person and per-user memory.

## 5. The three things an Aura does (the user's "setup / do work / create")

| Verb | How it works here | Examples |
|---|---|---|
| **Set up** | Onboarding contexts interview the user, then `propor_dados_empresa`, `propor_convites`, `propor_estrutura_locais`, `propor_jornada/publico/tag/etapa`, `propor_importar_*`. Form copilots fill a modal without saving. | Aura Configuração builds the clinic, Aura Locais builds rooms, Config CRM builds funnels |
| **Do work** | Read tools on live data plus actions through proposals; the autonomous agent uses 2-step confirm; crons work on a schedule and leave suggestions. | Book an appointment on WhatsApp, move 30 leads in the kanban, register a bill from a photo, open or close schedule slots |
| **Create** | Structured-output tool → server validator against a catalog → errors back to the model → card → accept. | Automation flows, charts, BI views, quotes, tasks, images, PDF reports |

## 6. Patterns worth copying (consolidated from the 4 docs)

1. **Registry as single source of truth.** Adding an Aura is 4 steps: registry entry, edge gate, FAB gate, documented behavior.
2. **Entitlement ≠ authorization.** The plan gate decides whether the Aura is on for the company. Permissions and server-verified identity decide what it can touch.
3. **Propose-only tools.** The LLM never writes. `propor_*` returns `{tipo, payload}`, a human accepts, and code applies it. Accept and undo are both audited and linked to the `turno_id` that proposed.
4. **2-step confirm for autonomous writes.** `propor_*` freezes the action, `confirmar_acao_pendente` executes it in a transaction with locks and an idempotency key, and proposals expire after 15 minutes.
5. **Facts come from tools, not from the model.** Prices, slots, percentiles and TUSS codes all come from queries. Provenance validators reject numbers without a source, and the fallback is a correction pass per sentence, then redaction.
6. **Catalog-driven structured output.** The front sends the node/chart catalog, so new types need no redeploy. One catalog generates the tool enum, the prompt and the validator messages.
7. **Validator errors as `tool_result is_error`.** The model self-corrects within a bounded number of retries.
8. **Backstops.** Detect "said it did X but didn't call the tool" and "asked in prose instead of buttons", then nudge the model.
9. **Deterministic pre-filters before the LLM.** Emergency, human-request and frustration keywords route directly, so no tokens are spent.
10. **Human coexistence.** Each conversation is Auto, Suggest or Off. A human reply pauses the Aura and it resumes after a timeout. Suggest mode drafts an internal note and blocks writing tools. Inert mode exits before claiming the turn.
11. **Layered prompt.** L1 locked safety, L2 locked operation, L3 editable by the clinic and versioned.
12. **Audit is best-effort and append-only.** It never blocks a reply. Sensitive content is flagged, kept out of memory and summaries, and dropped after 180 days.
13. **Memory enters by tool, not by system prompt.** This keeps the prompt cacheable and makes memory use explicit.
14. **Turns survive the UI.** A thread-keyed registry and server-side continuation mean closing the panel does not kill the turn. Threads rehydrate across devices.
15. **Proactive zero-token bubbles.** The host page computes a diagnostic and shows it before any LLM call.

## 7. Gaps and inconsistencies found in the source

- The header comment of `aura-chat/index.ts` says Haiku 4.5, but the code runs `claude-sonnet-5` (`index.ts:100`).
- The ADR says `ler_conversas_anteriores` is in `aura-flow`, but it is only wired in `aura-jornadas`.
- `docs/database/aura.md` marks `aura-chat-resumo` as planned ("previsto"), but it exists.
- `SLUG_POR_CONTEXTO` is duplicated by hand between the registry and `_shared/entitlement.ts`.
- The pg_cron SQL lives only in `supabase/migrations-archive/`.
- Some line refs marked `~` are approximate. The examples in docs 02 to 04 are illustrative, built from prompts and tools, not real logs. Doc 02 inferred some per-tool behavior from tool descriptions.
