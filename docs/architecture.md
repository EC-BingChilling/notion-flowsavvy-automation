# Architecture

## Responsibilities

- **Notion:** source of truth for tasks, project context, dependencies, AI request state, approval, and FlowSavvy task identity.
- **Dashboard button:** queues matching task records by changing `AI Request - FS` to `Pending`. It does not execute Python.
- **Windows Python worker:** polls pending requests, claims them safely, sends context to the local model, validates output, and writes suggestions back.
- **LM Studio:** serves local inference. The current installed model is `openai/gpt-oss-20b`.
- **FlowSavvy:** receives approved tasks for scheduling. API integration is not yet implemented.
- **GitHub Actions:** runs CI checks and tests only. It cannot reach the user's laptop-local LM Studio server.

## Lifecycle

AI enrichment:
`Not Requested → Pending → Processing → Needs Review`

Failure path:
`Processing → Error`

After review, a separate explicit approval should permit scheduling. Do not equate Needs Review or AI Request Complete with scheduling approval.

Scheduling:
1. Validate explicit approval.
2. Validate task eligibility, dependencies, destination, and duration.
3. Confirm no FlowSavvy Task ID exists.
4. Create the FlowSavvy task.
5. Persist the returned FlowSavvy Task ID.
6. Set Automation Status to Scheduled.

Completion sync maps FlowSavvy task IDs back to Notion and sets Automation Status to Done. This is future work.

## Classification

Allowed destinations in the original workspace:
- Technical Projects
- Interview Prep
- Life Admin
- Career and Grad

Use task title, description, and project/course context. The `course` relation alone is not a category: generic courses may contain heterogeneous tasks. Preserve manually assigned FlowSavvy List values. Treat model duration and confidence as suggestions; confidence is not calibrated.

## Eligibility

The user's Eisenhower policy includes Do First (Important + Urgent) and Schedule (Important + Not Urgent). Delegate and Eliminate are excluded by default. Dependencies, lifecycle state, destination, duration, and duplicate prevention are separate checks. Never let the model silently create dependency relations.
