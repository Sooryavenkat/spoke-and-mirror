# Spoke & Mirror Dispatcher — a bike-shop AI agent built with Vercel eve

A hands-on project from the [Building Agents with eve](https://vercel.com/academy/building-agents-with-eve) course on Vercel Academy. It is a working front-desk agent for a fictional bike shop: it looks up repair services, checks open slots, remembers a customer's bikes, books repairs, **pauses for human approval on expensive jobs**, and adapts its behaviour to the caller's membership tier. It has a terminal UI and a Next.js web chat.

---

## Why this project exists

I'm a product manager. I wanted to know what it takes to ship an AI agent that *does things* (books, approves, remembers, behaves differently per customer), and what a PM needs to understand to scope, review and steer one. A bike shop is a deliberately small scenario; the point is to exercise **eve's capabilities**, not to sell bikes. Everything below the bike shop is reusable.

### What eve is

[eve](https://eve.dev) is Vercel's framework for **durable, backend AI agents**. An agent is a directory of files, and eve compiles and runs it. Out of the box it covers:

| Capability | What it gives you |
|---|---|
| **Instructions** | The agent's identity, tone and rules in plain markdown |
| **Tools** | Typed functions the model can call, validated with Zod |
| **Skills** | Procedures loaded only when relevant, including *dynamic* ones chosen at runtime |
| **State and durable sessions** | Conversations that survive restarts and resume where they stopped |
| **Human in the loop** | Approval gates and mid-turn questions to the user |
| **Channels and route auth** | Terminal, web, Slack, Teams, Discord, GitHub, Telegram and more, behind one agent, with verified caller identity |
| **Connections** | Call external HTTP/OpenAPI services and MCP servers |
| **Sandbox** | An isolated workspace for reading files or running untrusted code |
| **Subagents** | Delegate to specialist child agents |
| **Schedules** | Recurring or timed work with no user present |
| **Evals** | Automated tests of agent behaviour |
| **Model routing** | Any model via Vercel AI Gateway, swapped by changing one string |

This project uses instructions, tools, skills, state, approvals, channels and route auth, the sandbox and model routing (see [What it does](#what-it-does)). Connections, subagents, schedules and evals are available but unused so far.

### Why use a framework instead of building from scratch

A raw "model plus a loop that calls functions" demo takes an afternoon. A *production* agent needs a lot more than that, and each item is a real project if you build it yourself:

- **Durability.** Long or interrupted conversations, retries, resuming after a deploy or crash.
- **Approvals.** A way to pause a tool call, show a human what they're approving, and continue on yes or no.
- **Identity and access.** Knowing who is calling, server-side, and failing closed when you don't.
- **Multiple surfaces.** Each chat platform has its own webhooks, threading and message formats.
- **Streaming and tool-call UI.** Rendering partial output and tool activity in a browser.
- **Safe execution.** Somewhere to run code or read files without touching your servers.
- **Testing.** A repeatable way to check that a prompt change didn't break the booking flow.
- **Model lock-in.** Rewriting provider code whenever you change models.

With eve these are framework features configured in a few lines. Your team's effort goes to what is unique to your business: the rules, the tools, the policies. The trade-off is that you adopt eve's conventions and depend on a young framework (eve is in beta), so it is a worse fit for a one-shot text-generation feature (the AI SDK alone is simpler) or for heavily hand-orchestrated multi-agent research pipelines.

### Why it helps a product manager

This is my own take from building this project, not a Vercel claim:

1. **Behaviour is readable.** Persona and rules live in `agent/instructions.md`, plain English a PM can review, edit and put through a pull request.
2. **Guardrails are decisions, not projects.** "Anything over $150 needs a human yes" is one `approval` field on one tool plus a prompt telling the approver what they're signing off on. No approval system to design, build and staff.
3. **Policy is explicit and auditable.** Tier behaviour (pro / member) is a short string in one file, and the tier comes from a server-side record, never from what the user types.
4. **Scoping is about the business.** Plumbing (sessions, streaming, auth hooks, approval UI) is already there, so estimates and roadmaps are about the shop's rules.
5. **Fast feedback.** The terminal UI (`eve dev`) and web chat hot-reload, so a behaviour change can be tried in minutes, which makes PM-led iteration realistic.
6. **Cost and quality are a dial.** The model is one string in `agent/agent.ts`, so trade-offs are a one-line change.
7. **Capabilities map to a shared vocabulary.** "Tool", "skill", "channel", "approval", "state" are separate, nameable pieces, so PMs, engineers and reviewers can talk about the same thing.

### Why it is compartmentalized

Each concern lives in its own place, so you can change one without touching the others:

| To change... | Touch only... |
|---|---|
| What the agent is like and the rules it follows | `agent/instructions.md` |
| What it can do | one file per tool in `agent/tools/` (the file name is the tool name) |
| Behaviour for a customer type | `agent/skills/` |
| What it remembers | `agent/lib/garage.ts` (typed state) |
| Who may talk to it | `agent/channels/` and `agent/lib/auth.ts` |
| Where it is reachable | add a channel; the agent logic is unchanged |
| Reference material | `agent/sandbox/workspace/` |
| Model and cost | `agent/agent.ts` |

### Use it as a template

To build a different agent (a clinic receptionist, an IT helpdesk, a returns desk), keep the skeleton and replace the domain:

1. Rewrite `agent/instructions.md` for your business.
2. Replace `agent/lib/shop.ts` and the files in `agent/tools/` with your own data and actions.
3. Put your approval rule on whichever tool has a cost or risk.
4. Swap the tier skill for your own roles, plans or tenants.
5. Replace the demo auth in `agent/lib/auth.ts` with your identity provider.
6. Add channels, schedules or evals when you need them.

Nothing in the framework wiring (channel, route auth, approval flow, web chat) needs to be rewritten for a new domain.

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
