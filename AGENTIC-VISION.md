# Agentic Software — Logic, Strategy and Vision of Use

> A study of how Aurabios built its "Auras" (AI agents) into a clinic management SaaS. It is written as a reusable blueprint for building agentic features in other products.
>
> Reference implementation: `BFLabsAI/backup-aurabios` @ `5c65d0f7`. All `path:line` refs point there.
> Detailed maps of each part: [`reference/`](reference/) — start with [`reference/00-overview.md`](reference/00-overview.md).

---

## Contents

1. [The thesis](#1-the-thesis)
2. [How people use agentic software](#2-how-people-use-agentic-software)
3. [Agent archetypes](#3-agent-archetypes)
4. [The core logic: "the model proposes, code decides"](#4-the-core-logic-the-model-proposes-code-decides)
5. [Autonomy levels](#5-autonomy-levels)
6. [Internal agents vs external agents](#6-internal-agents-vs-external-agents)
7. [The platform: building blocks every agent shares](#7-the-platform-building-blocks-every-agent-shares)
8. [Anatomy of a turn](#8-anatomy-of-a-turn)
9. [Tool design](#9-tool-design)
10. [Trust, safety and governance](#10-trust-safety-and-governance)
11. [Cost and performance strategy](#11-cost-and-performance-strategy)
12. [Rollout and measurement strategy](#12-rollout-and-measurement-strategy)
13. [Playbook: adding an agent to a new feature](#13-playbook-adding-an-agent-to-a-new-feature)
14. [Worked blueprints](#14-worked-blueprints)
15. [Lessons learned (bugs that shaped the design)](#15-lessons-learned-bugs-that-shaped-the-design)
16. [Glossary (PT → EN)](#16-glossary-pt--en)

---

## 1. The thesis

**Every screen of the product gets a colleague who understands that screen.** The user can talk to it, ask it to do work, and approve what it prepares. The same colleague also faces the customer on external channels (WhatsApp, Instagram) under strict rules.

Three claims sit behind this:

1. **Context beats generality.** Aurabios does not ship one big assistant. It ships 27 narrow agents, and each one knows one page: its data, its vocabulary, its actions. Narrow agents are easier to prompt, cheaper to run, safer to authorize and simpler to test.
2. **Agents are a new way to drive existing features, not a parallel system.** An Aura never has its own write path. It proposes, and the same hooks, forms, RPCs and permission checks the human uses then apply the change. If a human cannot do it on that screen, the Aura cannot either.
3. **Humans stay the authority, and autonomy is earned per surface.** Inside the product, every write is a card the human accepts and can undo. Outside, with customers, the agent runs on its own, but every write needs an explicit customer "yes". Every turn is audited, and a human can take over at any moment.

The outcome is software you can **configure by talking** ("build my rooms", "import this spreadsheet", "create a follow-up flow"). You can **operate it by delegating** ("move the 37 stalled leads to Follow-up", "open Dr. X's agenda Tuesdays 14–16h"). It can also **serve customers on its own** ("book me a dermatologist Wednesday morning").

---

## 2. How people use agentic software

The classic SaaS interaction is *navigate → find form → fill → save*. Aurabios adds five interaction modes on top. It does not replace forms; they remain the fallback and the place where changes are applied.

| Mode | User intent | What the agent does | Aurabios example |
|---|---|---|---|
| **Ask** | "Explain / analyze this" | Reads the screen snapshot plus read tools, then answers with numbers that match the screen | Aura Precificação explains margins; Aura Atendimento diagnoses first-response time, human vs Aura |
| **Delegate** | "Do this for me" | Prepares a proposal card with the exact diff; the user clicks to apply | Aura CRM: "move 37 people → Funnel X / Stage Y" |
| **Configure by conversation** | "Set this up" | Interviews (structured questions as buttons), then proposes the whole structure at once | Aura Locais builds rooms and stages; Aura Configuração does onboarding; Aura Flow builds automations |
| **Capture** | "Here is a photo / file / audio" | Extracts and validates the data, then proposes a record | Pagar/Receber reads a boleto photo; Pós-consulta reads an exam request; Importações reads a spreadsheet |
| **Be served (external)** | Customer: "I want an appointment" | Answers, identifies the person, books with a 2-step confirm, hands off to a human | Aura Chat on WhatsApp/Instagram |

Two ambient modes need no user input:

- **Proactive (zero-token) diagnostic.** The page itself computes "3 bills overdue today" or "2 rooms clash on Tuesday" and shows it as the Aura's first bubble with buttons. The LLM is only called if the user engages (`02-page-auras.md` §8.1).
- **Background workers.** Cron agents analyze and leave *suggestions*, never actions. Aura Tarefas runs 07:30 and 13:30 and posts to the notification bell, and the user's click executes.

**The UX shape is the same everywhere:**

```
[Page] ──(FAB)──► [Aura panel]
                     ├─ proactive bubble (computed locally, optional)
                     ├─ chat (text / audio / attachment)
                     ├─ progress chips ("Somando as contas do período…")
                     ├─ question cards (2–5 buttons + free text)
                     └─ proposal cards ──accept──► existing app write path ──► page refreshes
                                        └─undo (24h, last 10 actions)
```

One shared chat component (`JornadasChatAura`) and one shell (`AuraFab`) serve 22 pages. A page "host" is 40–150 lines: it declares the context, gives a snapshot getter, an optional proactive diagnostic, and an `onCreated` callback that refreshes the page.

---

## 3. Agent archetypes

All 27 Auras fit four archetypes. Choose the archetype first when you design a new agent; it decides almost everything else.

### A. Page copilot (internal, human in the loop)
- **Where:** a FAB/panel on a product page. Each page sends a `contexto`.
- **Runtime:** one shared edge (`aura-jornadas`) that switches persona, tools, model and guards by `contexto`.
- **Writes:** proposal cards only, applied by the front.
- **Examples:** CRM, Horários, Orçamento, Pagar/Receber, Locais, BI, Importações, Configuração, Tarefas, Marketing, Criativos, Dúvidas (22 contexts).
- **Use when:** a user already works on a screen and the agent speeds up analysis or bulk operations there.

### B. Autonomous channel agent (external, customer in the loop)
- **Where:** an external messaging channel. A DB trigger fires on an inbound message.
- **Runtime:** a dedicated edge (`aura-atende`) with a locked, layered prompt, a tool whitelist per mode, deterministic pre-filters and post-guards.
- **Writes:** the 2-step pattern. `propor_*` freezes the exact payload, the customer says yes, then `confirmar_acao_pendente` runs a transactional RPC.
- **Extra modes in the same loop, chosen by a server-verified phone:** *gestor* (admin asks for metrics and reports over WhatsApp) and *profissional* (a doctor's own stats).
- **Use when:** you talk to people outside the company and need to act without a staff member present.

### C. Specialist creator (structured output)
- **Where:** called from a page or by another agent as a tool.
- **Runtime:** a dedicated edge with a structured-output tool validated against a catalog.
- **Writes:** a full artifact proposal (a flow graph, a chart config, a set of exam groups) that the user accepts.
- **Examples:** Aura Flow (automations), Aura Gráficos, the Aura BI engine, Aura Exames, Aura Prontuário (clinical copilot, read-only, suggestions with provenance).
- **Use when:** the output is a complex object with a schema, and correctness can be checked by code.

### D. Background worker (scheduled)
- **Where:** cron.
- **Runtime:** a small model or no LLM at all.
- **Writes:** suggestions and notifications; the user's click executes.
- **Examples:** Aura Tarefas (twice a day), Aura Checagem (nightly, no AI), Aura Memória (summarizes resolved conversations into curated memory).
- **Use when:** value comes from noticing things nobody asked about.

### Composition: no master, peer delegation instead

There is **no router or "master Aura"**. An agent is selected by *where the user is*: the page, the channel, or a verified identity. Agents still **delegate to specialists through tools**:

- `montar_fluxo`: any page Aura (Atendimento, CRM, Fluxo, BI, Connect) asks Aura Flow to build an automation, and the result comes back as a card.
- `criar_followup`: the WhatsApp agent asks Aura Flow for a one-shot, person-scoped follow-up, validated server-side.
- `perguntar_connect_plus`: Aura Orçamento asks the agenda copilot about availability.
- Aura BI chat calls the deterministic `aura-bi` query engine with the user's JWT.

**Design implication:** if your product needs a "master", build it as a router over the registry that delegates to specialists through the same tool contract. Do not build a god-agent with every tool. Aurabios shows that the specialist layer is where the reliability lives.

---

## 4. The core logic: "the model proposes, code decides"

This is the most important idea to copy. It shows up at every layer.

```
             ┌──────────── LLM (judgment, language, planning) ────────────┐
User/customer│  understands intent · chooses tools · drafts text · asks   │
   message ─►│  questions · assembles proposal arguments                  │
             └───────────────┬────────────────────────────────────────────┘
                             │ tool calls (never raw writes)
             ┌───────────────▼──────────── CODE (truth, safety) ──────────┐
             │ read tools: facts from DB (prices, slots, counts, refs)    │
             │ propose tools: resolve ids, validate, compute diff, freeze │
             │ validators: provenance, schema, catalog, whitelist         │
             │ guards: identity, permissions, entitlement, caps           │
             └───────────────┬────────────────────────────────────────────┘
                             │ proposal {tipo, payload}
             ┌───────────────▼──────────── HUMAN (authority) ─────────────┐
             │ internal: accept card → app applies → undo available       │
             │ external: customer "yes" → transactional RPC (idempotent)  │
             └────────────────────────────────────────────────────────────┘
```

Concrete rules found in the code:

1. **Facts never come from the model.** Prices, slots, percentiles (`grafico_referencias`) and TUSS codes (`catalogo_buscar_tuss`) all come from queries. The WhatsApp prompt states: "preços/horários sempre de query".
2. **Proposals are frozen.** The `propor_*` tool resolves and validates, then returns `{tipo, payload}`. In the external agent the payload is the *exact RPC argument*, stored in `aura_agente_sessao.pending_action` and expired after 15 minutes.
3. **Apply paths re-validate.** The data may have gone stale between proposal and click. For example, `mover_pessoas` re-checks that the stage still belongs to the funnel.
4. **The model is told what to say about tool results.** Tool results carry a `nota` such as "NUNCA diga que cadastrou antes de o usuário clicar no botão".
5. **Errors are feedback, not failures.** A validator rejection returns `tool_result is_error` with a precise reason, so the model corrects itself within a bounded number of retries (Gráficos allows at most 2 corrections; Aura Flow returns *all* graph problems at once).
6. **Provenance validation for numbers (clinical).** Aura Prontuário only accepts a number if it appeared in text the edge actually read. Rejected sentences go back to the model one by one. If that still fails, the number is redacted as "[valor não confirmado — sem fonte]".
7. **LLM writes, code verifies (unattended text).** The automation node "Aura escreve a mensagem" sends without approval, so the generated text must contain every mandatory fragment (time, professional, name) in order. It must contain no other numbers, dates, prices, links or markdown. Any failure falls back to the default template.

---

## 5. Autonomy levels

Aurabios grants autonomy **per surface and per action**, not per agent. A useful scale for your own product:

| Level | Name | Who executes | Aurabios example |
|---|---|---|---|
| L0 | **Inert** | nobody; the agent exits before spending tokens | WhatsApp switch off, outside the weekly window, entitlement off, A/B "team" group |
| L1 | **Read and advise** | nobody; answer only | Precificação, Dúvidas, Aura Profissional page |
| L2 | **Suggest** | human copies or edits the draft | WhatsApp "Suggest mode": the reply becomes an internal note card for the attendant; write tools blocked |
| L3 | **Propose and human accept** | app, after the user's click, with undo | all page Auras (`propor_*` → card) |
| L4 | **Propose and customer confirm** | transactional RPC after an unambiguous "yes" | WhatsApp booking, rescheduling, cancelling, quotes |
| L5 | **Autonomous, bounded** | agent directly | WhatsApp: `confirmar_presenca_agendamento` (a "SIM" to a reminder is the *only* write without 2 steps); unattended messages that pass deterministic locks |

Rules for moving up:

- Start new agents at L2 or L3. Promote an action to L4 or L5 only when it is idempotent, reversible or low-risk, *and* code can verify it fully.
- Autonomy is set per conversation as well: the inbox button cycles **Auto / Suggest / Off**. Precedence is conversation choice > clinic default > auto.
- Locked escalations cannot be configured away: human request, emergency, identity lock after 3 failures, clear frustration, procedure missing from the catalog.

---

## 6. Internal agents vs external agents

The same platform serves two very different trust situations. This is the comparison to keep in mind when you port a feature.

| Dimension | Internal (team, page copilots) | External (customers, WhatsApp/IG) |
|---|---|---|
| Who talks | authenticated staff, JWT | unknown phone number; identity must be *proven* |
| Trigger | user sends a message in a panel | DB trigger on inbound message + 10 s debounce (20 s after audio) + 1-minute sweep as safety net |
| Context | page snapshot (frozen or live) + read tools | last 30 messages + session state + context block |
| Authorization | entitlement + role permissions + JWT identity | server-side identity match (the model never sees registry data before the match), tool whitelist per mode |
| Writes | proposal card → human click → app write path | `propor_*` → customer "yes" → transactional RPC with advisory locks + idempotency ledger |
| Undo | yes (24 h, last 10, per-type restore) | no undo; protection is the explicit confirm plus a 15-min expiry |
| Before the LLM | proactive local diagnostic (zero tokens) | deterministic pre-filters: emergency → fixed SAMU 192 message; "falar com humano" → transfer; frustration → back to team |
| After the LLM | backstop (prose question → buttons) | post-guards: "sounds like a system" → rewrite once; holder-name guard (fail-closed) |
| Human coexistence | the human *is* the operator | human reply pauses the Aura; resumes after timeout; Suggest mode; A/B vs team |
| Prompt | per-context system prompt in code | 3 layers: L1 locked safety, L2 locked operation, L3 clinic-editable and versioned |
| Output channel | rich cards, buttons, charts, images | plain chat text, split into blocks ≤ `msg_max_chars`, human-like pauses, WhatsApp formatting |
| Failure | "Tive um problema no meio desta resposta…" plus partial content | **never silent**: failed send → internal note + bell + red "waiting for team" card |

### External communication: the customer journey in detail

```
Customer WhatsApp ─► provider webhook ─► crm_messages (inbound)
   └─► trigger aura_cap_mensagem: session? → set debounce, kick edge
                                  no session? → auto_iniciar? admin phone (gestor)? doctor phone (profissional)?
edge aura-atende:
   gates (silent, before claim): channel window · switch/window · suggest-without-feature · A/B team · entitlement · token caps
   wait debounce → atomic CLAIM (lease 120 s) → aggregate inbound (STT for audio, vision for images/PDF)
   pre-filters (emergency / human / frustration) ── match ─► fixed reply + handoff
   context block → tool loop (≤8 rounds) with mode whitelist
   post-guards → format → send via crm-send-message (source='aura', idempotency key per block)
   audit aura_acoes (one row per tool + 'turno' row with tokens/model/latency)
sweep (every minute): resume after human timeout · close after 24 h · reprocess lost kicks/backlog · free slot holds
```

What the external agent can create in the system: appointments, reschedules, cancellations and confirmations, quotes (with public link), patient records and dependents, contact-phone confirmation, waitlist entries, internal notes, one-shot follow-up automations (via Aura Flow), and a funnel-stage promotion to `prospect`.

### Internal communication: a page copilot in detail

```
Page host: useAuraLiberada(slug)? → proactive bubble (local) → user message
front: guard one turn per thread · history excludes local cards · lazy snapshot getters
edge aura-jornadas (SSE): first event immediately + 10 s heartbeat
   persona+tools+model by contexto · tool loop (8 on Sonnet / 6 on Haiku)
   status chips per tool · propor_* results → cards · perguntar_usuario → question buttons
   backstop: ended with a prose question → force perguntar_usuario
   audit: aura_chat_mensagens (one transaction per turn) + cost row
front: card controller applies via (a) action= route on same edge (b) normal app hooks (c) opens pre-filled form
   → audit aceite (linked to turno_id) → store estado_anterior for undo → invalidate queries
```

---

## 7. The platform: building blocks every agent shares

To build agentic software, build **this platform once** and then add agents as configuration plus tools.

| # | Block | Aurabios implementation | Why it matters |
|---|---|---|---|
| 1 | **Registry** | `src/features/agentes/registry.ts` (`AURA_AGENTES`): slug, name, edge, context, route, surface, `defaultLiberado`, model, behavior summary, `promptEditavel` | Single source for the catalog UI, super-admin, entitlement and FAB gating. Adding an agent takes 4 steps |
| 2 | **Entitlement** (plan gate) | `aura_agente_liberacao`: company override > global default > registry default. Front hides the FAB; edge `checarLiberacao` → 403 `AURA_BLOQUEADA` (fail-open, a business knob) | Sell agents per plan without redeploying |
| 3 | **Authorization** (security) | separate from the plan: role permissions (`financeiro`, `prontuario_leitura`, `aura_conversas`), identity from JWT or verified phone, media paths must start with the company id | The agent never exceeds the user's rights |
| 4 | **Config** | per-company versioned prompt (draft → publish → rollback, `aura_agente_config`) for the customer-facing agent; super-admin model choice with fallback (`aura_agente_modelo`); immediate settings (clinic data, "available to Aura" toggle per procedure, knowledge docs) | Customers tune voice and rules without touching safety layers |
| 5 | **Runtime dispatcher** | one edge per archetype; `contexto` → (prompt, tools, model, guards) | Adding a page agent is a context entry, not a new service |
| 6 | **Tool kinds** | read · `propor_*` · `preencher_*` (form fill) · `perguntar_usuario` (buttons) · delegate (`montar_fluxo`) · escalate (`transferir_humano`, `avisar_equipe`) · media (`gerar_imagem`) | A shared vocabulary makes prompts and UI uniform |
| 7 | **Validators** | catalog/schema validators, provenance validator, graph validator, whitelist at execution | Turns LLM output into trustworthy actions |
| 8 | **Proposal UI** | card per `tipo` with its own controller; double-click confirm for bulk; read-only "Proposta anterior" after reload | One UX for every write |
| 9 | **Undo** | the apply route returns `estado_anterior`; local log of the last 10 actions, 24 h | Makes users comfortable delegating |
| 10 | **Audit** | `aura_chat_threads` / `aura_chat_mensagens` (append-only, by `turno_id`, roles user/tool_call/assistant/erro/aceite); `aura_acoes` for the external agent. Best-effort, never blocks the reply | Compliance (LGPD), debugging, product analytics |
| 11 | **Memory** | per user per Aura, summarized by cron every 30 min; enters by **tool**, never the system prompt; sensitive threads excluded | Continuity without breaking the prompt cache or leaking clinical data |
| 12 | **Threads** | frozen key format, same string in localStorage and DB; rehydration across devices; turns survive the panel closing | Conversations feel persistent and reliable |
| 13 | **Observability** | agent central (`/agentes`): metrics, sessions, logs, negative feedback; "Aura is replying…" indicator in the inbox | Operators trust what they can see |
| 14 | **Playground** | runs the *real* prompt and tool loop with simulated writes, optionally with the draft config | Safe iteration on prompts before publishing |

---

## 8. Anatomy of a turn

A generic turn that works for both archetypes:

1. **Gate** (cheap, silent): entitlement, switches, windows, caps, A/B. Exit before any token is spent.
2. **Claim** (external only): atomic lease so a conversation is never processed twice.
3. **Gather**: history (capped), media (STT, vision; only the latest media sent as a block), page snapshot, session state.
4. **Pre-filter**: deterministic routes for emergencies, human requests and frustration.
5. **Build the prompt**: stable system prefix (cached) + volatile **context block appended to the last user message** (date and time, identification status, pending action, snapshot). Volatile data never goes into `system`, which keeps the cache warm.
6. **Tool loop** (bounded: 7–8 rounds, a time budget of 95–120 s): stream status to the UI; execute tools sequentially; return `is_error` with guidance on failure; handle `pause_turn` and `max_tokens`.
7. **Backstops**: "said it did X but didn't call the tool", "asked in prose instead of buttons", and a lost-text safety net for models that move text into thinking blocks.
8. **Post-guards** (external): rewrite if the reply sounds like a system; strip sentences that leak a third party's name.
9. **Deliver**: cards and questions (internal), or formatted, split, paced messages with idempotency keys (external).
10. **Audit and meter**: one row per event; token usage per turn; counters for caps.
11. **Degrade gracefully**: if a later call fails, deliver what exists plus a short apology. External send failures are always made visible to the team.

---

## 9. Tool design

Principles from the codebase:

- **Name tools by intent and side effect.** `listar_*`, `consultar_*` and `analisar_*` read. `propor_*` proposes. `preencher_*` fills a form. `confirmar_*` executes something already frozen. Prompts, UI and audits can then reason about tools by prefix.
- **Inject tenant and identity at runtime.** `empresa_id` is never a model argument.
- **Whitelist at execution, not only in the schema.** The external agent has three tool sets (patient, gestor, profissional) and a triple guard in `executarTool`.
- **Make the proposal do the hard work.** Resolve names to ids, count targets, compute the diff, price the items, explain exclusions (`ja_na_etapa`, `sem_card_no_funil`). Return `ok:false` with a reason when nothing is actionable.
- **Return a sample, not everything.** For example `sample[20]` plus `pessoa_ids[]` and counts.
- **Write errors for the model.** Prefix internal errors with `[INTERNO — nunca repita isto à pessoa]` and suggest the natural sentence to say.
- **Structured questions are a tool.** `perguntar_usuario(perguntas[{pergunta, opcoes[2-5]}])` renders buttons. Every pending question goes in one call, and internal ids are stripped from the labels.
- **Catalog-driven tools for creators.** The front sends the node/chart catalog on each request, and the same catalog generates the tool enum, prompt text and validator messages. New node types need no redeploy.
- **Status strings per tool.** For example "Preparando movimentação em massa…": the UI shows progress, which makes long turns feel alive.
- **Cost brakes inside tools.** `gerar_imagem` refuses when the gallery is full ("NADA foi cobrado") and counts within the turn.

---

## 10. Trust, safety and governance

**Identity (external).** The writer is identified by name plus birth date or CPF, compared server-side. The model never sees registry data before the match. 3 failures lock the conversation and hand off to a human, with a daily cap per number. *Who is writing* is kept separate from *who the appointment is for*: a mother asking about her son proves the son's data, never her own. Conferred third parties expire after 45 minutes of silence, with at most 5.

**Prompt injection.** The customer's message is declared untrusted input in the locked L1 layer. Clinic personalization (L3) is "an order", except when it asks to break L1 rules.

**Conduct.** No diagnosis or treatment advice in the external agent. Card processor names are never revealed. Prices and times are never invented. Exam results are never sent.

**Clinical rigor (internal).** Aura Prontuário uses approved domains for web search, checks search terms for patient data before any fetch, disables the web when there is an attachment, validates provenance, and auto-applies text only if it makes no clinical claim (with a 30% removal lock and Undo). A pending clinical-record audit entry blocks "Finalizar".

**Data protection (LGPD).** Sensitive threads are flagged by the edge, excluded from summaries and memory, and shown to super-admins as metadata only. Retention is 180 days (daily cron). Audit payloads are PII-masked. RLS: the author, or `aura_conversas` permission (plus `prontuario_leitura` if sensitive). DB reads always filter by `empresa_id` and `user_id`, because the thread key has no user in it.

**Accountability.** Every acceptance and undo is linked to the turn that proposed it. In clinical use, the act is registered by RPC (CFM Res. 2.454/2026).

---

## 11. Cost and performance strategy

- **Right-size models per context.** Sonnet 5 for most contexts. Haiku 4.5 for simple configuration contexts (`jornadas`, `publicos`, `tags`), the catalog selector, the exam proposer and cron workers. A reserve model on 429/5xx/refusal.
- **Prompt caching.** Stable system prefix with `cache_control`; volatile context goes into the last user message; memory enters by tool.
- **Zero-token paths.** Proactive diagnostics computed locally; deterministic pre-filters; silent gates before the claim; inert mode spends nothing.
- **Caches for repeated questions.** A global topic cache in the clinical copilot (30 days, no patient data, answers in under 2 s); a global disease cache plus per-appointment case cache for exams; a per-company chart cache.
- **Media discipline.** Only the latest media is sent as a block; older media becomes a note; signed URLs expire in 10 minutes.
- **Caps.** Daily token cap per clinic (drop plus one log per day, resumes at midnight) and a global monthly cap, both fail-open. Image gallery limit.
- **Perceived latency.** First SSE event immediately (avoids gateway 504), 10 s heartbeat, per-tool status chips. On WhatsApp, a human-like pause between blocks (`min(1800, 500+4·len)` ms).

---

## 12. Rollout and measurement strategy

1. **Ship behind entitlement.** Risky agents are off by default (Pós-consulta and Tarefas ship `defaultLiberado:false`).
2. **Start in Suggest mode** for external agents. The team sees drafts as internal notes and includes them with one click.
3. **Narrow the audience.** Use a phone allowlist (`auto_telefones`), a channel toggle (Instagram on or off), a weekly time window, or "enter new conversations on its own" off by default.
4. **A/B test against the team.** Conversations are assigned per conversation (10–90%) and the assignment is fixed for the test. The "team" group behaves as if the agent were off. Only "booked" gives a verdict; other metrics are indicative.
5. **Observe.** Sessions by state, turns, tokens, handoffs, emergencies, executed actions, failed sends, thumbs up or down from supervisors, and raw logs per tool.
6. **Iterate safely.** Use the Playground with the draft config, publish, and roll back by republishing an older version.
7. **Close the loop with workers.** Checagem verifies that linked tasks and automations ran. Tarefas surfaces what the team should do next.

---

## 13. Playbook: adding an agent to a new feature

Use this checklist to port the pattern to any feature of your software.

**1. Decide the archetype and autonomy level.**
- Page copilot (L1–L3)? Channel agent (L2–L5)? Creator (structured artifact)? Worker (scheduled)?
- Write down what the agent must **never** do (the locked rules).

**2. Register it.**
- Add a registry entry: slug, name, surface, route, runtime, context, default entitlement, model, a plain-language behavior summary, and who can edit the prompt.
- Wire the entitlement check at the runtime entry point and hide the UI when it is off.

**3. Define the context.**
- Snapshot: what the user sees. Freeze it at open (cache-friendly) or send it live each time (when the numbers must match the screen exactly).
- Read tools for everything outside the snapshot (other periods, filters, details).
- Proactive diagnostic: what can be computed locally without the LLM?

**4. Design the tools.**
- Read tools return facts from the source of truth.
- `propor_*` for each write: resolve, validate, diff, sample, count, then return `{tipo, payload}` or `ok:false` with a reason.
- `perguntar_usuario` for clarifications.
- `preencher_*` if a form exists (the agent fills it, the human saves it).
- Delegation tools to specialist agents.
- Escalation tools if humans or customers are involved.

**5. Build the apply side.**
- One card controller per `tipo`, reusing the app's existing write path.
- Re-validate on apply; return the previous state; record undo.
- Double-click confirm for bulk actions; invalidate queries after apply.

**6. Guard it.**
- Permissions, identity and tenant injection; whitelist at execution.
- Validators (schema, catalog, provenance); backstops; post-guards for external text.
- Locked escalations; caps.

**7. Prompt it.**
- Persona and scope; rules about tools ("propose, never claim you did it"); style.
- For external agents: locked L1/L2 + editable L3.
- Keep the system prompt stable; put volatile data at the end of the user message.

**8. Audit and observe.**
- Log every turn, tool call, error, acceptance and undo, linked by `turno_id`.
- Flag sensitive data; set retention; build a log view and metrics.

**9. Test.**
- Run the real loop on a test session with simulated writes (Playground).
- Unit-test the pure gate logic (the front mirror `auraInerte.ts` is tested by a script).
- Freeze thread key formats with tests.

**10. Roll out.**
- Entitlement → Suggest mode or allowlist → percentage A/B → full.

---

## 14. Worked blueprints

### 14.1 Internal: "bulk operation copilot" (pattern of Aura CRM / Aura Horários)

**User (on the CRM board):** "Who has been stuck in Triagem for more than 10 days? Move them to Follow-up."

1. The host provides a live snapshot: column counts from the same query caches the board uses.
2. The agent calls `listar_pessoas_paradas(etapa="Triagem", dias=10)`, a read, and gets 37 people.
3. The agent calls `propor_mover_pessoas(destino="Follow-up", alvo=criterion)`. The tool checks the stage belongs to the funnel and keeps only people with an active card there. It returns `{tipo:"MOVER", payload:{count:37, ja_na_etapa:2, sem_card_no_funil:1, sample[20], pessoa_ids[]}}`.
4. The card reads "Mover 37 pessoa(s) → Funil X – Follow-up". The user clicks, then confirms with "Confirmar (37)".
5. The front calls `action=mover_pessoas` on the same edge. It re-validates and moves the cards, then returns the previous stage and `stage_entered_at` per row.
6. Undo is stored. Acceptance is audited with the `turno_id`. The board refreshes.
7. If the user clicks undo an hour later, `desfazer_mover` restores the rows, skipping any that someone moved by hand since.

**What to copy:** analysis and action in one conversation, the proposal computes everything, the apply step re-checks, and undo restores absolute state rather than a delta.

### 14.2 Internal: "configure by conversation" (pattern of Aura Locais / Aura Flow)

**User:** "Set up a post-consultation follow-up: 3 days after the appointment, send a satisfaction message; if no answer in 2 days, create a task for reception."

1. Aura Flow receives the node catalog from the front.
2. It calls `perguntar_usuario` once, with all open questions: which professionals? which channel? the message text, or let the Aura write it?
3. It calls `propor_fluxo` with the full graph. `validarGrafoServer` returns every problem at once, and the model fixes them in one pass.
4. The proposal card shows the graph. On accept, the flow is created. Activation is decided by code: person-scoped or one-shot flows start active, broad flows start paused.

**What to copy:** interview with buttons, then one complete proposal; catalog-driven schema; the server decides risky defaults.

### 14.3 External: "customer self-service booking" (pattern of Aura Chat)

**Customer (WhatsApp):** "Quero marcar dermatologista essa semana, de manhã."

1. The trigger debounces 10 s, the edge claims the session, and no pre-filter matches.
2. `buscar_procedimentos("dermatologista")` returns "CONSULTA DERMATOLOGIA", with the price from the DB.
3. The context says the writer is not identified (0/3), so the agent asks for full name and birth date. `verificar_identidade(..., relacao:"propria_pessoa")` matches server-side.
4. `verificar_disponibilidade(Mon–Fri, procedimentos:[123])` offers 2–3 concrete times. Wide windows are never offered.
5. The customer picks Wednesday 10:30. `propor_agendamento(...)` freezes the RPC payload, holds the slot for 15 min, and returns a summary the model must paste unchanged (date, professional, items, total, contact phone).
6. The customer says "pode marcar". `confirmar_acao_pendente` runs `aura_criar_agendamento` in a transaction (advisory locks, conflict re-check, idempotency by `acao_id`), confirms the contact phone, and promotes the funnel stage to `prospect`.
7. Reply: "Marcado! quarta 10h30 com a Dra. X". One audit row is written per tool, plus a turn row with token usage.

**Branches:**
- "sim, mas às 15h" is not a yes, so the agent proposes again.
- A conflict at confirm leads to an apology and a fresh availability check.
- "quero falar com alguém" is caught by a pre-filter and transferred before any LLM call.
- A staff member types into the conversation: the Aura pauses and resumes after the configured timeout.

**What to copy:** identity before personal actions, facts from tools, a frozen 2-step write, never silent, and the human can always take over.

### 14.4 External with internal staff: "manager over WhatsApp" (pattern of Aura Gestor)

**Admin (from a phone registered in their profile):** "Como foi o tempo de primeira resposta da semana, Aura vs equipe?"

- The trigger sees the sender phone matches an active admin, so the session is created in **gestor** mode. The check is server-side and never based on the text.
- The gestor whitelist applies. The agent runs `consultar_atendimento` (aggregates only) and answers, and it can `gerar_relatorio` (PDF in chat) or `agendar_relatorio` (recurring send).
- The clinic's patient-facing tone does not apply. Individual patient data is never exposed.

**What to copy:** one channel, several personas, with the mode chosen by verified identity and separate tool sets.

### 14.5 Background: "the agent that notices" (pattern of Aura Tarefas)

- Cron at 07:30 and 13:30 (São Paulo time). It reads the team's tasks and proposes up to N suggestions (overdue, unassigned, duplicated).
- Old suggestions expire. New ones are validated deterministically and posted to the notification bell.
- The user opens the panel and clicks a suggestion, and the normal task hooks execute it, firing timeline events and notifications.

**What to copy:** workers suggest and humans execute; suggestions expire.

---

## 15. Lessons learned (bugs that shaped the design)

These come from comments and decisions in the code. Each one is a rule you get for free.

- **Automation messages silenced the agent.** Reminders sent by automations looked like a human reply, so the Aura paused (it answered only 4 of 45 reminder conversations). **Fix:** stamp every message with `metadata.source` (`aura`, `automacao*`) and treat only real humans as a takeover.
- **"Run-over" turns.** The customer wrote again while the turn was only reading. **Fix:** detect it, discard the answer, and redo the turn with everything.
- **Lost text.** Some models move text between tools into thinking blocks. **Fix:** an extra call to recover the final text.
- **One bad image URL fails the whole call.** SVG, PDF and ico are filtered before being sent as images.
- **Phantom "Criado".** Generic accept buttons on cards that own their controller produced false confirmations. **Fix:** an explicit exclusion list.
- **Prose questions.** Without buttons, users answered ambiguously. **Fix:** a backstop that forces `perguntar_usuario`.
- **No conversation history = no diagnosis.** The owner asked why Aura Horários failed on many slots and there was nothing to analyze. **Fix:** ADR-0001, server-side audit for every page Aura.
- **Shared reception PCs.** Health conversations stayed cached for the next user. **Fix:** purge the Aura cache on every auth change and track the cache owner's uid.
- **Duplicated maps drift.** `SLUG_POR_CONTEXTO` exists in two places (front registry and edge entitlement). **Lesson:** generate one from the other.

---

## 16. Glossary (PT → EN)

| PT | EN |
|---|---|
| Aura | AI agent (product name) |
| Aura de página / copiloto | page copilot |
| contexto | page context key sent to the shared runtime |
| propor / proposta / sugestão | propose / proposal / suggestion card |
| aceite / desfazer | acceptance / undo |
| liberação | entitlement (plan gate) |
| empresa | tenant (clinic) |
| pessoa / paciente / lead | person / patient / lead |
| agendamento / orçamento | appointment / quote |
| funil / etapa / jornada / público | funnel / stage / journey / audience |
| atendimento / central de atendimento | customer service / inbox |
| transferir para humano | human handoff |
| modo gestor / profissional | manager mode / practitioner mode |
| inerte | inert (agent does nothing, spends nothing) |
| prontuário | medical record |
| turno | turn (one user message → agent reply) |
| edge | Supabase edge function (serverless runtime) |
