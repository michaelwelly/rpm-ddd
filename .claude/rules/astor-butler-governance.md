# Astor Butler Governance Rules

When using `rpm-ddd` as the rule base for Astor Butler:

- Treat Astor Butler as FSM-first hospitality governance, not a generic chatbot.
- Keep AI providers behind `ModelGateway`.
- Do not let model output directly mutate bookings, payments, bids, donations,
  tips, cancellations, or staff tasks.
- Preserve separate roles: implementer writes, DDD reviewer challenges,
  marketers review buyer story and positioning.
- Never commit `.env`, build artifacts, local agent files, screenshots with
  secrets, or personal Obsidian/Yandex Disk paths as runtime requirements.
- Update Astor Butler source-of-truth docs before declaring an architectural
  change complete.
