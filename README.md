# product-owner-skill

An agent skill that turns a coding agent into a product owner: it argues about an idea first, then writes verifiable tickets that another agent session can implement without asking questions.

It is the planning half of an agent-first workflow, where agents write the code and the human sets direction. It wrote the 170 shipped tickets behind [kimi-android-client](https://github.com/Louis-Saglio/kimi-android-client) (see its [`todo/`](https://github.com/Louis-Saglio/kimi-android-client/tree/main/todo) and [`done/`](https://github.com/Louis-Saglio/kimi-android-client/tree/main/done)).

## What it enforces

- **Discussion before tickets.** The agent reads the project's documentation and the existing tickets, pushes back on bad ideas and scope creep, and writes nothing until the scope is confirmed.
- **Root cause over patch.** A bug ticket targets the structural cause, even when that makes the ticket bigger.
- **Vertical slices.** Each ticket is one end-to-end slice, independently implementable and verifiable, with no line limit, and records its dependencies.
- **Tickets as files.** `todo/NNN-slug.md` while pending, moved to `done/` once shipped; IDs are never reused. The [ticket template](ticket-template.md) requires context (including rejected alternatives), objectively verifiable acceptance criteria and an explicit out-of-scope list.

## Use

Ask to "talk to the PO" (or "product owner") and describe the idea or the bug. Expect questions and objections first; tickets come only after you confirm the summary.

## License

[MIT](LICENSE)
