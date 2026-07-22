# Continue Rules For Astor Butler Reviews

Use these rules when `/continue` or an equivalent Codex/Claude loop targets
Astor Butler.

## Before Work

1. Read target repository `AGENTS.md`.
2. Read source-of-truth docs:
   - `docs/architecture/ARCHITECTURE.md`;
   - `docs/FSM_SCENARIOS_VIEWER.html` when FSM behavior changes;
   - `docs/fsm/FSM_SCENARIOS.md`;
   - `docs/obsidian/01_Project/NEXT_CHAT_HANDOFF.md`;
   - `docs/obsidian/04_Tech/Tech_Decisions.md`.
3. Run `git status --short --branch`.
4. Check for tracked secrets or artifacts:

```bash
git ls-files .env 'target/**' '.codex*'
```

## Work Unit Size

One work unit should fit one of these shapes:

- one FSM scenario behavior;
- one domain service invariant;
- one adapter boundary;
- one migration plus repository operation;
- one CI/deploy increment;
- one documentation source-of-truth update.

If a request spans more, split it into ordered work units and leave a handoff.

## Implementation Rules

- Start with the failing or missing behavior.
- Keep adapters thin.
- Push business rules into domain or FSM policy objects.
- Keep `ModelGateway` as the only AI provider boundary.
- Update source-of-truth docs when behavior changes.
- Do not change marketing copy and backend behavior in the same commit unless
  the task is explicitly a product handoff.

## Review Rules

The reviewer must inspect:

- git diff;
- tests changed or missing;
- domain boundary;
- AI boundary;
- production secret/artifact hygiene;
- docs consistency.

## Done Means

- focused tests pass;
- broader build or compile gate is attempted;
- docs are updated when needed;
- reviewer has enough context to check without reconstructing the whole session;
- no tracked secrets or generated artifacts are present.
