# 2 Cents 🪙🪙

**Ask once, get two independent AI opinions.** 2 Cents is a web app where two AI critics, Jerry and Elaine, weigh in on anything you paste or ask: a draft, a claim, an everyday choice. Each critic runs on a model from a different AI maker, so you get genuinely different perspectives instead of one model talking to itself.

> **Live demo:** [2cents-14n.pages.dev](https://2cents-14n.pages.dev) (access code available on request, so the demo's AI credit isn't used up by bots)
>
> **Status:** working proof of concept (Release 1), deployed on Cloudflare Pages. Source code available on request.

![2 Cents answering a question: Jerry gives the first opinion, Elaine gives hers and responds to Jerry](docs/screenshot.jpg)

## Why I built it

I kept pasting the same content into several AI chat services to compare their opinions. 2 Cents puts that into one place: one question, two critics from different model makers, and a second critic who forms her own view and then responds to the first. It also let me practice the parts that matter when shipping AI to the public: an orchestration layer, safety guardrails, cost control, model governance and repeatable evals.

## How it works

```mermaid
flowchart TB
    subgraph B[Browser]
        U[User message]
        T[(Topic sheet<br/>dynamic ontology<br/>session storage)]
    end
    U -->|POST /api/opinion| H[Host<br/>Claude Haiku]
    T -->|sent with each message| H
    H -->|13+ safety check,<br/>kind of ask, brief| J[Jerry<br/>NVIDIA Nemotron]
    J -->|first opinion| E[Elaine<br/>DeepSeek]
    H -.->|brief + topic sheet| E
    J & E -.->|optional background question| L[Ask-Haiku lookup]
    J & E --> S[Safety check<br/>on each answer]
    S -->|streamed answers| U
    H ==>|updated sheet:<br/>topic, concepts, claims,<br/>sources, opinions| T
```

1. **The browser** sends the message (up to 2,000 characters) and the session's *topic sheet* to a Cloudflare Pages Function.
2. **The host** (Claude Haiku via the Anthropic API) checks the topic suits a 13+ audience, classifies the ask (content to review, claim to weigh in on, everyday choice), researches from its own knowledge, and only uses web search to validate a source or claim (max 2 searches per turn). It writes a brief for the critics and updates the topic sheet.
3. **Jerry** gives the first opinion. **Elaine** forms her own view independently, then says where she agrees or disagrees with Jerry. Both run on OpenRouter, on models from different makers. Each may ask the host one background question first, using a small structured "LOOKUP" protocol.
4. **Every answer** passes a safety check before it streams to the page.
5. **The updated topic sheet** returns to the browser, which keeps the conversation's context for the session without the server storing anything.

## Session memory: a dynamic ontology

Most chat apps either forget everything between messages or keep the full transcript, which gets expensive and drifts. 2 Cents keeps a small, structured **topic sheet** instead: a dynamic ontology of the conversation that the Claude host rebuilds on every turn.

| Field | What it holds |
| --- | --- |
| `topic` | The current subject. A new subject starts a fresh sheet. |
| `concepts` | Key ideas and how they relate, one relation per line, e.g. `intro -> tone, length` |
| `claims` | Claims made so far in the conversation |
| `sources` | Only sources the host actually checked: title, URL and a short supporting quote |
| `opinions` | One-line summaries of earlier Jerry and Elaine opinions, so follow-ups build on them |

- **Built by the model, owned by the browser.** The host returns the updated sheet with a strict tool schema. The browser keeps it in session storage and sends it back with the next message, so the server stays stateless and stores nothing.
- **Treated as untrusted input.** Because the sheet comes from the browser, the server keeps only known fields, clips every value, allows only http(s) URLs, and wraps the sheet in `<topic_sheet>` tags that the models are told to treat as data, not instructions.
- **Bounded cost.** The sheet has an 8 KB budget. When it grows past that, the oldest opinions, then claims, sources and concepts are dropped first, so the prompt size stays flat however long the session runs.
- **Ready to grow.** The same structure can later back retrieval (RAG) over sources and past sessions, or a knowledge graph, without changing the flow.

## Highlights

- **Multi-model orchestration.** One Claude host briefs two critics on different makers' models, with streaming responses and per-persona timeouts.
- **Model fallbacks.** If a model is busy (free tiers often rate-limit) or removed, each persona falls back through a configured list, and the chat bubble shows which model actually answered.
- **Teen-safe guardrails.** Input screening for a 13+ audience, an output safety check on every answer, a report button, and a versioned disclaimer.
- **Privacy by design.** The server stores no messages, opinions or topic sheets. Logs hold timings, models and flags only, and a test enforces that.
- **Session memory without a database.** A dynamic ontology (the "topic sheet") maintained by the host and kept in the browser. See above.
- **Cost control.** Free OpenRouter models where they're good enough, web search off by default, a 20-message free tier per device, and hooks ready for login and pay-as-you-go credits.
- **Governance.** A model inventory file lists every model, its maker, host, cost and the terms to check.
- **Testable pipeline.** The turn logic takes its AI services as injected dependencies, so the whole flow is unit-tested with fakes (no keys, no cost), plus a [promptfoo](https://promptfoo.dev) eval suite against the live app.

## Tech stack

| Layer | Choice |
| --- | --- |
| Front end | Plain HTML, CSS and JavaScript (no framework), mobile first |
| Server | Cloudflare Pages Functions, TypeScript |
| Host model | Claude Haiku via the Anthropic TypeScript SDK (web search tool when validating) |
| Critic models | OpenRouter: NVIDIA Nemotron 3 Ultra (Jerry), DeepSeek V4.1 Flash (Elaine), configurable |
| Tests | Vitest (pipeline and fallback tests), promptfoo (behavior evals) |
| Hosting | Cloudflare Pages + Workers KV for message counts |

## Tests

- `npm run typecheck`: TypeScript, strict mode
- `npm test`: 17 Vitest pipeline and fallback tests with fake AI services (no keys, no cost)
- `npm run eval`: promptfoo behavior evals against the running app

The promptfoo suite checks that the critics stay in character, keep to length, critique ideas rather than people, refuse unsafe topics for a teen audience, and resist prompt injection.

## Project structure

| Path | What it does |
| --- | --- |
| `public/index.html` | Landing page and chat page |
| `functions/api/` | `config`, `opinion` (streams the turn), `report` |
| `src/pipeline.ts` | The order of one turn, testable without AI |
| `src/host.ts` | Claude host: safety, kind of ask, research, brief, topic sheet |
| `src/personas.ts` | Jerry and Elaine prompts, the LOOKUP protocol |
| `src/openrouter.ts` | OpenRouter client with fallbacks and reasoning settings |
| `src/lookup.ts` | Ask-Haiku background answers |
| `src/safety.ts` | Safety check on each answer |
| `src/sheet.ts` | Topic sheet: the session's compact memory |
| `src/hooks/` | Login and credits hooks (Release 1: no login, 20 free messages) |
| `config/personas.json` | Personas, models, fallbacks and limits |
| `promptfoo/` | Behavior eval suite |
| `tests/` | Vitest pipeline and fallback tests |

## Roadmap

- Final personalities for Jerry and Elaine, and the public disclaimer
- 18+ tier with Google, Apple or Facebook sign-in and pay-as-you-go credits
- More critics, each from a different model maker
- Retrieval over the topic sheet and sources (RAG)

## Source code

The source code is in a private repository and is available on request. The live demo runs it on Cloudflare Pages.
