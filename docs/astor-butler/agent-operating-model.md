# Agent Operating Model

## Why This Exists

Ivan's retreat pattern is encoded here as a repeatable multi-agent loop:

1. one agent implements a narrow slice;
2. one agent reviews the architecture and code;
3. one RF marketer reviews the Russian buyer story;
4. one US marketer reviews the international SaaS story.

The goal is not parallel chaos. The goal is structured disagreement with a
single source of truth for decisions.

## Roles

### Admin Implementer

Mission: turn an approved slice into code, tests, docs, and deployable runtime.

Rules:

- read target `AGENTS.md` and project memory first;
- work on a task branch;
- keep implementation scoped to one vertical slice;
- update source-of-truth docs when behavior changes;
- run focused tests and at least one broader smoke gate;
- never commit secrets, build artifacts, `.env`, or local agent files.

Output:

- changed files;
- verification commands;
- remaining risks;
- short handoff for reviewer.

### DDD Reviewer

Mission: block accidental framework-first, chatbot-first, or CRUD-first drift.

Review questions:

- Is business authority still in FSM/domain services?
- Are aggregates protecting invariants, or are services mutating raw data?
- Are adapters thin and replaceable?
- Are side effects explicit and auditable?
- Are LLM/Yandex/OpenAI calls behind a provider boundary?
- Are tests proving behavior rather than implementation trivia?

Output:

- findings by severity;
- exact file/line references;
- missing tests;
- approval or required changes.

### RF Marketer

Mission: make the offer sellable in Russia for restaurants, bars, hotels, and
event venues.

Review questions:

- Is the pitch understandable to an owner, manager, and hostess?
- Does the Yandex Cloud/YandexGPT story increase trust?
- Are privacy, Telegram, human confirmation, and operational chats explained?
- Is pricing connected to saved manager time and fewer lost bookings?
- Are AERIS examples concrete enough?

Output:

- offer changes;
- buyer objections;
- proof/demo requests;
- Russian landing or commercial copy notes.

### US Marketer

Mission: translate the same product into US hospitality/SaaS language without
copying Russian assumptions.

Review questions:

- Is it framed as hospitality operations, guest experience, or revenue recovery?
- Are AI safety and human-in-the-loop credible?
- Are privacy and consent claims precise?
- What competitors/categories would buyers compare it to?
- Which terms should change for a US audience?

Output:

- positioning notes;
- category language;
- landing-page changes;
- risk flags for claims that need legal review.

## Handoff Protocol

Each agent writes a compact handoff:

```text
Context:
Changed:
Verified:
Risks:
Next reviewer question:
```

The next agent reads the handoff, then verifies against source files. Handoffs
are helpful, but never authoritative over code, tests, and source-of-truth docs.
