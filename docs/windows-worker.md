# Windows worker

## Why Windows Task Scheduler

The selected model runs locally in LM Studio. A GitHub-hosted runner cannot access the user's laptop-local `localhost` endpoint. The production worker is therefore planned to run on the user's Windows computer; GitHub Actions is for CI.

## Planned worker behavior

1. Run on a configurable interval while the computer is available.
2. Fetch a bounded number of Pending requests from Notion.
3. Claim requests safely and prevent overlapping worker instances.
4. Call LM Studio only when requests exist.
5. Validate output and write suggestions plus Needs Review.
6. Exit cleanly and retry recoverable errors on a later run.

Exact installation commands will be added when the CLI and dependency set are implemented.
