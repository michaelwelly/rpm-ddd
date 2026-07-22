# Astor Butler DDD Review Checklist

Use this checklist before approving Astor Butler changes.

## Business Authority

- FSM remains the source of truth for conversation state and transitions.
- AI does not confirm bookings, payments, donations, tips, bids, cancellations,
  staff tasks, or legal/commercial commitments.
- Domain services own durable side effects and invariants.
- Telegram, REST, and future web chat are transport adapters only.

## Bounded Contexts

- Booking logic is not mixed into Telegram adapters.
- Table booking and event booking remain separate domains.
- Media catalog/Object Storage is separate from conversational state.
- Consent/profile facts are separate from preferences and personalization.
- Admin/staff/system projections do not feed guest FSM unless explicitly routed.

## Aggregates And State

- State transitions are named and explicit.
- Drafts are distinct from confirmed facts.
- Terminal statuses cannot be mutated accidentally.
- Idempotency keys exist for repeated Telegram updates, callbacks, and event
  delivery.
- No runtime decision depends on in-memory-only state.

## AI Boundary

- Model provider choice is runtime configuration behind `ModelGateway`.
- Prompting, YandexGPT, Ollama, OpenAI-compatible APIs, embeddings, and vision
  do not leak into FSM scenario logic.
- Model output is validated as candidates/slots/text, never trusted as command.
- Low confidence or malformed model output degrades to deterministic FSM
  clarification or human handoff.

## Infrastructure

- Docker Compose can start local infrastructure without production secrets.
- Production secrets are read from environment or secret manager only.
- `.env`, `target/**`, `.codex*`, media binaries, and local IDE files are
  ignored and absent from git diffs.
- CI proves Maven tests and Docker build before deploy.
- Deploy is rollback-friendly and does not require editing tracked secrets.

## Tests

- Domain behavior has unit tests.
- Scenario routing/FSM transitions have focused tests.
- Adapter code has slice or integration tests when contracts matter.
- Critical deploy scripts have at least shell syntax checks or documented dry-run
  commands.
- Review includes a command log, not just "looks good".

## Red Flags

- `if` chains inside a scenario replacing a state registry or domain policy.
- LLM response parsed directly into a booking confirmation.
- Controller/adapters doing domain validation.
- New secrets in YAML, Docker Compose, docs, screenshots, or tests.
- Hidden coupling to local absolute paths, local Obsidian vault, or personal
  Yandex Disk folders.
