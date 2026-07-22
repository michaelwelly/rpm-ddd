# Astor Butler DDD Agent Playbook

Astor Butler is the reference project used to rehearse the `rpm-ddd` way of
working on a real hospitality backend: one agent writes, one reviews, and
specialist agents challenge product and market assumptions.

This folder is not a copy of Astor Butler code. It is an operating manual for
using `rpm-ddd` rules, Continue workflow, DDD review habits, and agent handoffs
against another repository.

## Reference Repositories

- DDD rules and Continue framework: `https://github.com/michaelwelly/rpm-ddd`
- Review and implementation target: `https://github.com/michaelwelly/Astor_Butler_MVP`

## Operating Model

| Role | Owns | Must not own |
| --- | --- | --- |
| Admin implementer | Backend code, tests, migrations, CI, deploy scripts | Final architecture approval |
| DDD reviewer | Domain boundaries, aggregate behavior, FSM authority, test gaps | Writing unrelated features |
| RF marketer | Russian HoReCa market, offer, buyer objections, Yandex narrative | Backend business authority |
| US marketer | US hospitality/SaaS positioning, terminology, differentiation | Russian compliance assumptions |

## Golden Rule

Astor Butler is reviewed as a governed domain system, not as a chatbot.

```text
business authority = FSM + domain services + durable facts
AI authority       = understanding, summarization, drafting
```

Every proposed change must preserve that split.

## Entry Points

- `AGENTS.md` in the target repository: local safety and project-memory rules.
- `docs/architecture/ARCHITECTURE.md`: architecture source of truth.
- `docs/FSM_SCENARIOS_VIEWER.html`: visual FSM source of truth.
- `docs/fsm/FSM_SCENARIOS.md`: textual FSM companion.
- `docs/obsidian/**`: repo-owned project memory.

Use the checklists in this folder before opening a PR or asking another agent
to review the project.
