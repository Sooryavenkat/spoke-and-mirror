# Spoke & Mirror Dispatcher — a bike-shop AI agent built with Vercel eve

A hands-on project from the [Building Agents with eve](https://vercel.com/academy/building-agents-with-eve) course on Vercel Academy. It is a working front-desk agent for a fictional bike shop: it looks up repair services, checks open slots, remembers a customer's bikes, books repairs, **pauses for human approval on expensive jobs**, and adapts its behaviour to the caller's membership tier. It has a terminal UI and a Next.js web chat.

> **Honest scope note:** this follows Vercel's course and starter code. The value of the repo is the end-to-end build and the write-up below. I did not invent the framework or the scenario. Not finished yet: the Slack channel and the production deploy (see [Roadmap](#roadmap)).

---

## What it does

| Capability | How it's built | File |
|---|---|---|
| Browse the service catalog | Tool with a Zod input schema | `agent/tools/lookup_service.ts` |
| Check open repair slots | Tool, no input | `agent/tools/check_availability.ts` |
| Remember a customer's bikes | Typed session **state** + two tools | `agent/lib/garage.ts`, `agent/tools/remember_bike.ts`, `agent/tools/recall_bikes.ts` |
| Book a repair | Tool that mutates the calendar | `agent/tools/book_repair.ts` |
| **Human approval over $150** | `approval` predicate on the tool, with a custom prompt | `agent/tools/book_repair.ts` |
| Tier-specific behaviour (pro / member) | **Dynamic skill** that reads the caller's identity | `agent/skills/shop-playbook.ts` |
| Reference data the agent can read | Files seeded into the sandbox `/workspace` | `agent/sandbox/workspace/torque-specs.md` |
| Who is calling? | Route auth: ordered, fail-closed | `agent/channels/eve.ts`, `agent/lib/auth.ts` |
| Web chat UI | Generated Next.js channel using `useEveAgent` | `app/`, `next.config.ts` |
| Agent identity and rules | Plain-markdown instructions | `agent/instructions.md` |

## Why eve? When to use it

[eve](https://eve.dev) is Vercel's framework for **durable, backend AI agents**. In eve an agent is a directory of files (instructions, tools, skills, channels, state, schedules), and the framework compiles and runs it.

It is a good fit when you need:

- **A customer- or employee-facing assistant that takes actions**, not just answers: booking, ticketing, refunds, scheduling, onboarding, order lookups.
- **Workflows that need a human in the loop**: spend limits, destructive operations, compliance sign-off.
- **Conversations that outlive one request**: sessions are durable and resume, so a follow-up in the same thread or session continues where it stopped.
- **The same agent behind several doors**: terminal, web app, Slack and others, without rewriting the logic.
- **Different behaviour per caller**: plans, roles and tenants, driven by verified identity rather than by what the user types.
- **Internal ops agents**: triage, support desks, runbooks, scheduled jobs.

It is probably *not* the right tool for a one-shot text-generation feature (the AI SDK alone is simpler) or for heavy custom multi-agent research pipelines that you want to hand-orchestrate.

## Why it helps a product manager

This is my own take, from building this project, and not a Vercel claim:

1. **Behaviour is readable.** The agent's personality and rules live in `agent/instructions.md`, plain English a PM can review or edit without touching code.
2. **Guardrails are a few lines, not a project.** "Anything over $150 needs a human yes" is one `approval` field on one tool, plus a prompt that tells the approver what they're signing off on. No separate approval system to design, build or staff.
3. **Tiers and policy are explicit.** The pro and member playbooks are short strings in one file, and the tier comes from a server-side customer record, never from the request, so users can't give themselves a discount.
4. **Fewer moving parts to scope.** Durable sessions, streaming, tool-calling UI, approval controls and auth hooks come with the framework, so planning is about the *shop's rules* and not the plumbing.
5. **Easy to demo and iterate.** The terminal UI (`eve dev`) and web chat hot-reload, so a behaviour change can be tried in minutes.
6. **Swappable model.** The model is a single string in `agent/agent.ts`, so cost and quality trade-offs are a one-line change.

## What's included in eve

What this project exercises:

- **Instructions**: the agent's identity and rules in markdown.
- **Tools**: typed functions the model can call, validated with Zod.
- **State**: typed, per-session memory (`defineState`).
- **Skills**: including *dynamic* skills chosen at runtime from caller identity.
- **Approval gates**: pause a tool call for a human, with a custom prompt.
- **Channels and route auth**: web/HTTP today, Slack next, with an ordered, fail-closed auth walk.
- **Sandbox**: an isolated `/workspace` the agent can read files from.
- **Model routing**: models are referenced by Vercel AI Gateway ID.

The framework also covers connections, subagents, schedules and evals, which this project doesn't use yet.

## Architecture

```
 Browser chat (Next.js + useEveAgent)        Terminal UI (eve dev)
                 \                             /
                  v                           v
            ┌─────────── eve channel: route auth ───────────┐
            │  appAuth (cookie → customer record → tier)     │
            │  → vercelOidc() → localDev()   else 401        │
            └───────────────────────┬───────────────────────┘
                                    v
                 Agent loop (instructions + model via AI Gateway)
                   │            │             │             │
              lookup_service  check_         remember_/    book_repair
                              availability   recall_bikes  (approval > $150)
                                    │             │             │
                              agent/lib/shop.ts   garage state  shop calendar
                  + dynamic skill: shop-playbook (pro / member)
                  + sandbox file:  /workspace/torque-specs.md
```

## Project layout

```
agent/
  agent.ts                  model + reasoning level
  instructions.md           the shop persona and rules
  channels/eve.ts           route auth (who is calling?)
  lib/shop.ts               toy catalog + calendar (in memory)
  lib/garage.ts             typed session state for customers' bikes
  lib/auth.ts               stand-in customer database (cookie → tier)
  tools/                    lookup_service, check_availability,
                            remember_bike, recall_bikes, book_repair
  skills/shop-playbook.ts   dynamic per-tier skill
  sandbox/workspace/        files seeded into the agent's /workspace
app/                        Next.js web chat (generated by eve)
```

## Build one yourself

Prerequisites: Node.js 24.x (see `engines` in package.json), npm, and the course open in another tab.

```bash
git clone https://github.com/Sooryavenkat/spoke-and-mirror.git
cd spoke-and-mirror
npm install

npm run dev:eve     # terminal UI, agent server on http://127.0.0.1:2000
npm run dev         # web chat on http://localhost:3000 (second terminal)
```

To start from scratch instead, follow the course; it scaffolds with `eve init` and walks through each file above.

**Model and credentials.** `agent/agent.ts` uses a Vercel AI Gateway model ID. Free-tier Vercel accounts can only use some models. I used `nvidia/nemotron-3.5-lightning-free`. If you see "Free tier users do not have access to this model", pick a model from the [AI Gateway catalog](https://vercel.com/ai-gateway/models) that your plan allows, or run `npx eve link` after `vercel login` to link a project and pull credentials.

**Windows PowerShell tips** (learned the hard way):

- Use `npx.cmd` / `npm.cmd` if scripts are blocked by the execution policy.
- `curl` is an alias for `Invoke-WebRequest`; use `curl.exe`.
- Line continuation is a backtick, not `\`. Write JSON bodies to a file and post with `--data-binary "@body.json"` to avoid quote mangling.

### Try the behaviours

Ask in the chat or TUI:

1. *"What does a basic tune-up cost?"* → uses `lookup_service`, quotes from the catalog.
2. *"My commuter is a Trek FX 3 with 700c wheels. Remember it."* then *"What bikes do I have on file?"* → state round-trip.
3. *"Book a flat repair for Tuesday 10am."* → books immediately (under $150).
4. *"Book a full overhaul for Wednesday 9am."* → **pauses for approval** ("Book Full Overhaul for $180.00?").
5. Pro tier: send a request with the cookie `shop_session=demo-pro`, then ask *"What torque for the cassette lockring?"* → answers from `torque-specs.md` (40 Nm).

```bash
npx eve remote connect --url http://127.0.0.1:2000/ \
  -H "cookie: shop_session=demo-pro" \
  --print "What torque for the cassette lockring?"
```

## What I learned

- A tool's name comes from its **file name**, so instructions and tool files must agree. I caught a mismatch (`save_bike` vs `remember_bike`) before it shipped.
- Put the approval check on the **tool input**, before `execute` runs. A check inside `execute` is too late.
- **Identity must be set server-side.** My first test door trusted an `x-shop-tier` header; anyone could claim "pro". I replaced it with a cookie looked up in a customer record.
- Routes **fail closed**: if no authenticator accepts a caller, they get a 401, not a default identity.
- Model availability depends on plan; read the provider's error text, it tells you the fix.

## Limitations

What this project does **not** do today, and why it isn't production-ready:

- **Demo authentication.** `agent/lib/auth.ts` is a stand-in with hardcoded sessions (`demo-pro`, `demo-member`). Anyone who knows a token can use it. It needs a real auth provider before it is exposed publicly.
- **No persistence.** The calendar (`agent/lib/shop.ts`) and the customer's garage are in memory. Bookings reset when the server restarts, and the garage only lasts for one session.
- **Weak input checks on booking.** `book_repair` books unknown service IDs at $0 instead of rejecting them.
- **Local only.** It has not been deployed or exposed to the internet, and the Slack channel isn't set up.
- **Free-tier model.** It runs on a free model (`nvidia/nemotron-3.5-lightning-free`), which may follow instructions and use tools less reliably than a paid model.
- **Lightly tested.** I tried the main flows by hand, and there are no automated tests or evals yet.

## Roadmap

What I plan to do next, roughly in order:

- [x] Tools, typed state, dynamic skills, approval gate, route auth, web chat
- [ ] **Production deploy** to Vercel (`eve link` and `eve deploy`), plus a live 401 check for unauthenticated callers
- [ ] **Slack channel** through Vercel Connect
- [ ] **Persistence**: move bookings and customer bikes to a real database
- [ ] **Real authentication**: replace the demo cookie lookup with an auth provider
- [ ] **Evals** for the booking flow and the approval gate
- [ ] Reject unknown service IDs in `book_repair`

## Credits

Built following the [Building Agents with eve](https://vercel.com/academy/building-agents-with-eve) course by Vercel Academy, using [eve](https://eve.dev). Starter code is from Vercel's `academy-starters` repository.
