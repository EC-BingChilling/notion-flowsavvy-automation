# Notion–FlowSavvy Automation

A local-first task orchestration project connecting **Notion**, **LM Studio**, **Python**, and **FlowSavvy**.

The intended workflow is:

1. A single Notion dashboard button queues eligible tasks for AI enrichment.
2. A local Python worker reads pending requests when the user's Windows laptop is available.
3. A local model served by LM Studio proposes a task category and duration.
4. The worker validates the proposal and writes it back to Notion for human review.
5. Only after explicit approval does the worker create a FlowSavvy task.
6. Task identity and completion can be synchronized back to Notion.

> **Project status: foundation / prototype planning.** The Notion bulk-button behavior and one local-model classification smoke test have been verified manually. The Python worker and API integrations are not implemented yet. This repository is not production-ready.

## Principles

- **Local-first inference:** no paid model API is needed for local classification.
- **Human approval:** AI output is a proposal, not an instruction to schedule.
- **Notion is the source of truth** for tasks, dependencies, request state, and approval.
- **Idempotency:** retries must not create duplicate FlowSavvy tasks.
- **Least privilege:** narrowly scoped integration access.
- **Configuration over hard-coding:** users can map their own property names and list options.
- **Reproducibility:** setup and troubleshooting instructions are documented.

## Planned architecture

```text
Notion task database
  └── dashboard button marks eligible tasks Pending
          |
          v
Windows scheduled Python worker
  ├── read pending requests from Notion
  ├── validate task state and context
  ├── call LM Studio local API when available
  ├── validate structured model output
  ├── write suggestions and set Needs Review
  └── after explicit approval:
        ├── create FlowSavvy task
        ├── persist FlowSavvy Task ID
        └── synchronize completion

GitHub Actions: CI and tests
LM Studio: local inference; never expose publicly
```

GitHub-hosted runners cannot reach LM Studio bound to localhost on a personal laptop. Therefore, the actual inference worker is planned for Windows Task Scheduler. GitHub Actions is for CI, not local model execution.

## Current verified workspace setup

The original Notion database is titled `Summer 2026 Master View`. Existing properties include task title (`lecture/assignment`), `course` relation, `date`, `due date`, `progress`, `Area`, `Important`, and `Urgent`.

Automation properties added:
- `Duration (Mins) - FS` — Number
- `Automation Status - FS` — Select: Backlog, Ready, Scheduled, Done, Blocked
- `FlowSavvy List` — Select: Technical Projects, Interview Prep, Life Admin, Career and Grad
- `FlowSavvy Task ID` — Text
- `Depends On - FS` — self-relation
- `Required By - FS` — reciprocal relation
- `AI Request - FS` — Select: Not Requested, Pending, Processing, Needs Review, Complete, Error

The `course` relation provides context but does not directly determine the FlowSavvy destination. A generic course can contain different kinds of tasks. Related page prefixes `[P]` and `[W]` mean Personal and Work.

A page-level button called `AI Autofill` edits pages in the master database matching:
- `AI Request - FS` = `Not Requested`
- `Important` is checked
- `progress` is not `done` (the workspace also excludes its `Complete` option)

It sets `AI Request - FS` to `Pending`. The user tested this with five records. The button only queues database records; it does not run AI or create FlowSavvy tasks.

## Local model smoke test

The user tested `openai/gpt-oss-20b` in LM Studio on a Windows laptop with 16 GB system RAM and an NVIDIA GeForce RTX 3070 Laptop GPU (reported 8 GB dedicated VRAM). A sample ETL task returned valid JSON and the expected category `Technical Projects`, with a suggested duration of 60 minutes. Reported generation speed was 17.48 tokens/sec and time to first token was 3.56 seconds.

This is one smoke test, not a benchmark. The model's reported confidence is not calibrated. Windows Task Manager showed system memory at 99% during one screenshot; investigate memory pressure before frequent use.

## Documentation

- [Architecture](docs/architecture.md)
- [Notion database setup](docs/notion-setup.md)
- [Notion dashboard button](docs/notion-button.md)
- [LM Studio setup](docs/lm-studio-setup.md)
- [Windows worker](docs/windows-worker.md)
- [Security](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Development plan](docs/development-plan.md)

## Development status

| Component | Status |
|---|---|
| Notion schema and bulk button | Configured and manually tested in one workspace |
| Local gpt-oss-20b smoke test | Passed once |
| Python worker | Not implemented |
| Notion API client | Not implemented |
| FlowSavvy API client | Not implemented |
| Windows Task Scheduler integration | Not implemented |
| CI and automated tests | Not implemented |

## Security

Never commit Notion tokens, FlowSavvy API keys, real `.env` files, personal Notion exports, private task content, or credentials. Use synthetic fixtures for tests. Keep LM Studio bound to loopback; do not expose its local server to the public internet. See [Security](docs/security.md).

## License

MIT. See [LICENSE](LICENSE).
