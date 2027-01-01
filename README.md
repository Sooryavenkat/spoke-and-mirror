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

With eve these are framework features configured in a few lines. Your team's effort goes to what is unique to your business: the rules, the tools, the policies. The trade-off is that you adopt eve's conventions and depend on a young framework, so it is a worse fit for a one-shot text-generation feature (the AI SDK alone is simpler) or for heavily hand-orchestrated multi-agent research pipelines.

### Why I picked eve over the AI SDK or another framework

I started from Vercel's eve course, but eve also matched what this agent needed. The requirements were: a human approval step on expensive bookings, memory that lasts across a conversation, behaviour that changes by verified caller tier, and more than one front door (terminal and web now, Slack planned). Vercel's [comparison guide](https://vercel.com/kb/guide/eve-vs-ai-sdk-agents-vs-workflowagent.md) says that with a plain AI SDK `ToolLoopAgent` the app handles approvals, recovery and channels itself, while in eve a session simply waits for the approval decision and channels are built in. For a single AI feature inside an app I would use the AI SDK. For a front-desk agent with approvals, sessions and several channels, eve meant writing the shop's rules instead of the plumbing.

How eve compares with other options, from public sources (linked). Most comparisons are written by vendors or individual developers, so read them as signals, not measurements.

**Against a hand-built "model plus a loop".** Writing the loop is the easy part, and many teams do it: a [2025 study of production agents](https://arxiv.org/pdf/2512.04123) found 17 of 20 deployments were custom in-house builds, citing simplicity and security policy. The pain starts when the agent has to wait on a person, survive a crash, or run for days. The loop then needs [persisted state, retries and crash recovery](https://builder.aws.com/content/3FFJUX44Z2uzDxEYdmu7XEwTmS4/from-agent-loop-to-durable-execution-an-architecture-guide-for-production-agents), and [approval flows need a reviewer interface you build and authenticate yourself](https://dzone.com/articles/agent-frameworks-human-loop). Vercel's [launch post](https://vercel.com/blog/introducing-eve) makes the same point: teams keep rebuilding the same plumbing (durable execution, sandboxing, approvals, channels, tracing, evals) and none of it carries over from one agent to the next. eve ships that plumbing, so each session is durable, approvals pause without using compute, and agent-generated code runs in a separate sandbox.

**Against LangChain.** Common developer complaints are [layers of abstraction that are hard to follow and debug, frequent API changes, and opaque agent state](https://dev.to/leo_han_02060526/why-we-dropped-langchain-5532). [Microsoft's engineering team](https://devblogs.microsoft.com/frontier-engineering/earning-agentic-complexity/) wrote that heavy abstraction can make new ideas hard to try. Fairness check: LangChain 1.0 now sits on LangGraph, and the criticism is anecdotal. eve's counter is a flat structure: one file per tool, skill and instruction, so the folder tree shows what the agent is.

**Against LangGraph and similar.** LangGraph is the more established option and is Python-first. It offers fine-grained graph control and mature tracing through LangSmith, but [you assemble hosting, deployment and versioning yourself](https://andrew.ooo/answers/vercel-eve-vs-langgraph-vs-crewai-agent-frameworks-june-2026/). eve is TypeScript, and on Vercel its durable sessions and deployment come as one platform. Comparisons generally say eve suits TypeScript teams already on Vercel who want the fewest moving parts, and LangGraph suits Python teams that need graph-level control.

**Against Vercel's own AI SDK agents.** Vercel's [comparison guide](https://vercel.com/kb/guide/eve-vs-ai-sdk-agents-vs-workflowagent.md) is candid: for a single AI feature inside an app, a plain `ToolLoopAgent` adds less framework. eve is recommended when the agent needs sessions, channels and schedules, such as a Slack or Teams agent or a scheduled digest.

#### Why that matters to a product manager

- **Readable behaviour.** Vercel's guide notes that because instructions and skills are Markdown, people outside engineering can read and edit the agent's behaviour. Tools are still TypeScript, so adding a capability needs an engineer.
- **Reviewable changes.** The agent is files in Git, so [a new prompt, tool or skill is a commit with a diff, a review and a history](https://vercel.com/blog/introducing-eve), the same change process your team already uses.
- **Fewer things to scope.** Durable sessions, approvals, channels and tracing are framework features, so the roadmap is about the business rules, not infrastructure.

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
