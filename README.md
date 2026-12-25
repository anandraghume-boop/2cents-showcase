# 2 Cents 🪙🪙

**Ask once, get two independent AI opinions.** 2 Cents is a web app where two AI critics, Jerry and Elaine, weigh in on anything you paste or ask: a draft, a claim, an everyday choice. Each critic runs on a model from a different AI maker, so you get genuinely different perspectives instead of one model talking to itself.

> **Live demo:** [2cents-14n.pages.dev](https://2cents-14n.pages.dev) (access code available on request, so the demo's AI credit isn't used up by bots)
>
> **Status:** working proof of concept (Release 1), deployed on Cloudflare Pages. Source code available on request.

![2 Cents on a desktop: Jerry gives the first opinion, Elaine gives hers beside it and responds to Jerry](docs/screenshot.jpg)

<details>
<summary>More screenshots: topic memory and phone layout</summary>

**What they remember about this topic** (the topic sheet, opened)

![The topic sheet open above the conversation, showing the topic, key ideas, checked sources and earlier opinions](docs/screenshot-memory.jpg)

**On a phone**

<img src="docs/screenshot-phone.jpg" alt="2 Cents on a phone, with a compact top bar and the two answers stacked" width="320">

</details>

_The screenshots show the current app interface with sample answers written for illustration, not live model output._

## Why I built it

I kept pasting the same content into several AI chat services to compare their opinions. 2 Cents puts that into one place: one question, two critics from different model makers, and a second critic who forms her own view and then responds to the first. It also let me practice the parts that matter when shipping AI to the public: an orchestration layer, safety guardrails, cost control, model governance and repeatable evals.

## What's new (December 2026)

- **Persona skill files.** Jerry and Elaine each have their own `SKILL.md` (traits, speech, humor, how they frame an opinion), loaded into the prompt every time they answer. Shared teen-safe rules load first and override any trait.
- **Animated characters.** An original cartoon Jerry and Elaine sit beside their answers, built with Rive.
- **A reply button that reacts.** After both critics answer, Claude Haiku writes the send button's next label from what they said, in four words or fewer.
- **A layout that fits the answers.** Bubbles size to their text, side by side on desktop and stacked on phones, where the top bar collapses to save space.
- **Better follow-ups.** The critics see the previous turn's full answers, so "Elaine, you agreed too fast" works.
- **Fewer false alarms.** The safety check now sees the user's message as context, so blunt feedback on someone's own writing isn't mistaken for an insult.

## How it works

```mermaid
flowchart TB
    subgraph B[Browser]
        U[User message]
        T[(Topic sheet<br/>dynamic ontology<br/>session storage)]
    end
    U -->|POST /api/opinion| H[Host<br/>Claude Haiku]
    T <==>|sent with each message,<br/>updated every turn| H
    K[[Skill files<br/>teen-safe rules first,<br/>then the persona]] -.-> J & E
    H -->|13+ safety check,<br/>kind of ask, brief| J[Jerry<br/>NVIDIA Nemotron]
    J -->|first opinion| E[Elaine<br/>DeepSeek]
    H -.->|brief + topic sheet| E
    J & E -.->|optional background question| L[Ask-Haiku lookup]
    J & E --> S[Safety check<br/>on each answer]
    S -->|streamed answers| U
    S --> N[Button label<br/>Claude Haiku]
    N -->|next label| U
```

1. **The browser** sends the message (up to 2,000 characters) and the session's *topic sheet* to a Cloudflare Pages Function.
2. **The host** (Claude Haiku via the Anthropic API) checks the topic suits a 13+ audience, classifies the ask (content to review, claim to weigh in on, everyday choice), researches from its own knowledge, and only uses web search to validate a source or claim (max 2 searches per turn). It writes a brief for the critics and updates the topic sheet.
3. **Jerry** gives the first opinion. **Elaine** forms her own view independently, then says where she agrees or disagrees with Jerry. Both run on OpenRouter, on models from different makers. Each answer is shaped by that critic's own skill file. Each may ask the host one background question first, using a small structured "LOOKUP" protocol.
4. **Every answer** passes a safety check before it streams to the page. If the check itself fails twice, the answer is held back rather than shown unchecked.
5. **The send button** gets a new label, written by Claude Haiku from the two answers. If the label breaks the length rules, the default stays.
6. **The updated topic sheet** returns to the browser, which keeps the conversation's context for the session without the server storing anything.

## Session memory: a dynamic ontology

Most chat apps either forget everything between messages or keep the full transcript, which gets expensive and drifts. 2 Cents keeps a small, structured **topic sheet** instead: a dynamic ontology of the conversation that the Claude host rebuilds on every turn.

| Field | What it holds |
| --- | --- |
| `topic` | The current subject. A new subject starts a fresh sheet. |
| `concepts` | Key ideas and how they relate, one relation per line, e.g. `intro -> tone, length` |
| `claims` | Claims made so far in the conversation |
| `sources` | Only sources the host actually checked: title, URL and a short supporting quote |
| `opinions` | One-line summaries of earlier Jerry and Elaine opinions, so follow-ups build on them |
| `lastAnswers` | Both critics' answers from the previous turn, so the user can refer back to them |

- **Built by the model, owned by the browser.** The host returns the updated sheet with a strict tool schema. The browser keeps it in session storage and sends it back with the next message, so the server stays stateless and stores nothing.
- **Treated as untrusted input.** Because the sheet comes from the browser, the server keeps only known fields, clips every value, allows only http(s) URLs, and wraps the sheet in `<topic_sheet>` tags that the models are told to treat as data, not instructions.
- **Bounded cost.** The sheet has an 8 KB budget. When it grows past that, the oldest opinions, then claims, sources and concepts are dropped first, so the prompt size stays flat however long the session runs.
- **Ready to grow.** The same structure can later back retrieval (RAG) over sources and past sessions, or a knowledge graph, without changing the flow.

## Highlights

- **Personas as skill files.** Each critic's character lives in a Markdown skill file, separate from the code, so a personality can be edited and reviewed on its own. A test fails if the deployed copy is out of date.
- **Multi-model orchestration.** One Claude host briefs two critics on different makers' models, with streaming responses and per-persona timeouts.
- **Model fallbacks.** If a model is busy (free tiers often rate-limit) or removed, each persona falls back through a configured list, and the chat bubble shows which model actually answered.
- **Teen-safe guardrails.** Input screening for a 13+ audience, an output safety check on every answer, shared safety rules that outrank persona traits, a report button, and a versioned disclaimer.
- **Privacy by design.** The server stores no messages, opinions or topic sheets. Logs hold timings, models and flags only, and a test enforces that.
- **Session memory without a database.** A dynamic ontology (the "topic sheet") maintained by the host and kept in the browser. See above.
- **Cost control.** Free OpenRouter models where they're good enough, web search off by default, a 20-message free tier per device, and hooks ready for login and pay-as-you-go credits.
- **Governance.** A model inventory file lists every model, its maker, host, cost and the terms to check.
- **Testable pipeline.** The turn logic takes its AI services as injected dependencies, so the whole flow is unit-tested with fakes (no keys, no cost), plus a [promptfoo](https://promptfoo.dev) eval suite against the live app.

## Tech stack

| Layer | Choice |
| --- | --- |
| Front end | Plain HTML, CSS and JavaScript (no framework), mobile first |
| Characters | [Rive](https://rive.app) animations, web runtime served from the app itself |
| Server | Cloudflare Pages Functions, TypeScript |
| Host model | Claude Haiku via the Anthropic TypeScript SDK (web search tool when validating); also runs the safety check and writes the button label |
| Critic models | OpenRouter: NVIDIA Nemotron 3 Ultra (Jerry), DeepSeek V4.1 Flash (Elaine), configurable |
| Tests | Vitest (pipeline, fallback, safety, skills and button tests), promptfoo (behavior evals) |
| Hosting | Cloudflare Pages + Workers KV for message counts |

## Tests

- `npm run typecheck`: TypeScript, strict mode
- `npm test`: 40 Vitest tests (pipeline, fallbacks, safety check, skill files, button label) with fake AI services (no keys, no cost)
- `npm run eval`: promptfoo behavior evals against the running app

The promptfoo suite checks that the critics stay in character, keep to length, critique ideas rather than people, refuse unsafe topics for a teen audience, and resist prompt injection. It also checks that blunt critique of the user's own profile isn't held back.

## Project structure

| Path | What it does |
| --- | --- |
| `public/index.html` | Landing page and chat page |
| `functions/api/` | `config`, `opinion` (streams the turn), `report` |
| `src/pipeline.ts` | The order of one turn, testable without AI |
| `src/host.ts` | Claude host: safety, kind of ask, research, brief, topic sheet |
| `src/personas.ts` | Jerry and Elaine prompts, the LOOKUP protocol |
| `skills/` | One skill file per persona, plus the shared teen-safe rules |
| `src/button.ts` | The send button's next label, with length rules and a default |
| `src/openrouter.ts` | OpenRouter client with fallbacks and reasoning settings |
| `src/lookup.ts` | Ask-Haiku background answers |
| `src/safety.ts` | Safety check on each answer |
| `src/sheet.ts` | Topic sheet: the session's compact memory |
| `src/hooks/` | Login and credits hooks (Release 1: no login, 20 free messages) |
| `characters/` | Sources and rebuild steps for the Rive characters |
| `config/personas.json` | Personas, models, fallbacks and limits |
| `promptfoo/` | Behavior eval suite |
| `tests/` | Vitest tests |

## Roadmap

- Final wording for the public disclaimer
- 18+ tier with Google, Apple or Facebook sign-in and pay-as-you-go credits
- More critics, each from a different model maker
- Retrieval over the topic sheet and sources (RAG)

## Credits

Character art is based on [Open Peeps](https://www.openpeeps.com/) by Pablo Stanley (CC0). Jerry and Elaine are original cartoon characters, not likenesses of any real person.

## Source code

The source code is in a private repository and is available on request. The live demo runs it on Cloudflare Pages.
