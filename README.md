# Agentic Software Study

A study and blueprint for building **agentic software**: products where AI agents live inside every screen and work alongside the team (*internal*). The same agents also talk to customers on external channels such as WhatsApp and Instagram (*external*). They can set things up, do the work, and create artifacts, with humans kept as the authority.

The study reverse-engineers the **"Auras"** of Aurabios, a clinic management SaaS with 27 production agents. It turns them into logic, strategy and patterns you can reuse when you add agentic features to other software.

> **This repo contains documentation only.** The code it describes is in the private repo
> [`BFLabsAI/backup-aurabios`](https://github.com/BFLabsAI/backup-aurabios), studied at commit
> [`5c65d0f7`](https://github.com/BFLabsAI/backup-aurabios/tree/5c65d0f7).
> Every `path:line` reference in these docs points to that repo and commit. Use it for code review and to check any claim.

---

## What you will learn

- **The vision:** how usage changes when every page has a copilot. People *ask*, *delegate*, *configure by conversation*, *capture* (photo, file or audio) and *are served* on external channels.
- **The core logic:** the model proposes and code decides. Facts come from tools, writes are frozen proposals, a human (or the customer) confirms, every action is audited, and internal actions can be undone.
- **Agent archetypes:** page copilot, autonomous channel agent, specialist creator and background worker, and when to use each one.
- **Autonomy levels:** from inert to bounded autonomy, and how to earn each step.
- **Internal vs external agents:** how identity, authorization, writes, human takeover, failure handling and prompts differ between team-facing and customer-facing agents.
- **The platform:** the 14 shared building blocks (registry, entitlement, authorization, versioned config, dispatcher, tool kinds, validators, proposal UI, undo, audit, memory, threads, observability, playground).
- **Rollout and cost strategy:** Suggest mode first, allowlists, A/B tests against the human team, model right-sizing, prompt caching, zero-token paths and caps.
- **A step-by-step playbook** for adding an agent to any feature, plus worked blueprints and lessons learned from real bugs.

## How to read

| Order | Document | What it is |
|---|---|---|
| 1 | [`AGENTIC-VISION.md`](AGENTIC-VISION.md) | **Start here.** The logic, the strategy and the agentic vision of software use. Written to be applied to other products. |
| 2 | [`reference/00-overview.md`](reference/00-overview.md) | Map of the 27 Auras, their layers and the patterns worth copying |
| 3 | [`reference/02-page-auras.md`](reference/02-page-auras.md) | **Internal agents.** The 22 page copilots: dispatch by context, catalog, turn lifecycle, propose → accept → apply → undo, front-end integration, threads |
| 4 | [`reference/03-external-channel-agent-and-setup.md`](reference/03-external-channel-agent-and-setup.md) | **External agent (customer communication).** The WhatsApp/Instagram agent: message lifecycle, layered prompt, tools, 2-step writes, human handoff, Suggest mode, A/B test, data written, example conversations. It also covers **how every agent is set up and configured** |
| 5 | [`reference/04-creator-auras-and-persistence.md`](reference/04-creator-auras-and-persistence.md) | Specialist creators (automation flows, charts, BI, exams), cron workers, and the data model for audit, memory and LGPD |
| 6 | [`reference/01-prontuario-aura-and-no-master.md`](reference/01-prontuario-aura-and-no-master.md) | The clinical copilot (provenance validation, read-only suggestions) and the evidence that there is **no master agent**, only peer delegation (in Portuguese) |

## Internal vs external at a glance

**Internal (team).** A staff member opens the Aura on a page such as the CRM board. It reads what is on screen, analyzes it, and proposes a card: "Move 37 people → Follow-up". The staff member clicks, the app's normal write path applies the change, and the action can be undone for 24 h.

**External (customer).** A patient writes on WhatsApp: "Quero marcar dermatologista essa semana". The agent checks the patient's identity on the server, looks up the real price and free slots, freezes a booking proposal, and asks for an explicit "yes". It then runs a transactional, idempotent booking. Emergencies, requests for a human, and frustration are routed before the LLM runs. Any staff reply pauses the agent.

Both run on the same platform with different trust settings. See [`AGENTIC-VISION.md` §6](AGENTIC-VISION.md#6-internal-agents-vs-external-agents).

## Checking a claim in the code

```bash
gh repo clone BFLabsAI/backup-aurabios aurabios
cd aurabios && git checkout 5c65d0f7
```

Key entry points:

| Topic | Path |
|---|---|
| Agent registry (catalog of all Auras) | `src/features/agentes/registry.ts` |
| Page copilot runtime (22 contexts) | `supabase/functions/aura-jornadas/index.ts` |
| External channel agent (WhatsApp/IG) | `supabase/functions/aura-atende/index.ts` |
| Clinical copilot + provenance validator | `supabase/functions/aura-chat/index.ts`, `validar.ts` |
| Automation builder agent | `supabase/functions/aura-flow/index.ts` |
| Entitlement (plan gate) | `supabase/functions/_shared/entitlement.ts`, `src/hooks/useAurasLiberadas.ts` |
| Shared chat UI + proposal cards | `src/features/aura-jornadas/` |
| Undo / acceptance audit | `src/features/aura-jornadas/undoAuraCrm.ts`, `aceiteAura.ts` |
| Conversation audit decision | `docs/adr/0001-conversas-aura.md`, `docs/database/aura.md` |

## Caveats

- These docs were produced by reading the code, not by running it. Example conversations are **illustrative**: they are built from the real prompts, tools and rules, not taken from production logs.
- Line numbers marked `~` are approximate. Some per-tool behaviors in the page-copilot doc are inferred from tool descriptions.
- The source codebase is in Portuguese. A PT → EN glossary is at the end of [`AGENTIC-VISION.md`](AGENTIC-VISION.md#16-glossary-pt--en).
- Inconsistencies found in the source itself (stale comments and docs) are listed in [`reference/00-overview.md` §7](reference/00-overview.md).
