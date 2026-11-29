# Notion setup

This documents the original workspace and how to adapt it. The implementation should use configurable property names and option values.

## Original database

Database: `Summer 2026 Master View`.

Existing properties observed:
- `lecture/assignment` — title
- `course` — relation to a separate `curriculum` database
- `date`, `due date` — dates
- `progress` — status
- `Area` — Personal / Work
- `Important`, `Urgent` — checkboxes

Course page prefixes `[P]` and `[W]` mean Personal and Work. They provide context, not a FlowSavvy classification. For example, `Individual Tasks` can contain tasks for any category.

## Automation properties

| Name | Type | Purpose |
|---|---|---|
| Duration (Mins) - FS | Number | Suggested/approved duration |
| Automation Status - FS | Select | Backlog, Ready, Scheduled, Done, Blocked |
| FlowSavvy List | Select | Technical Projects, Interview Prep, Life Admin, Career and Grad |
| FlowSavvy Task ID | Text | External identifier for idempotency |
| Depends On - FS | Self-relation | Prerequisites |
| Required By - FS | Reciprocal relation | Tasks depending on this task |
| AI Request - FS | Select | Not Requested, Pending, Processing, Needs Review, Complete, Error |

## Eisenhower policy

- Important + Urgent: Do First
- Important + Not Urgent: Schedule
- Not Important + Urgent: Delegate
- Not Important + Not Urgent: Eliminate

The current automation request button includes only Important tasks, thereby including Do First and Schedule. Delegate and Eliminate are excluded. This is only an initial policy; dependencies and other readiness conditions remain separate.

## Dashboard bulk button

Create a page button named `AI Autofill`, with an action to edit pages in the master task database matching:
1. `AI Request - FS` is `Not Requested`
2. `Important` is checked
3. `progress` is not `done`; the original workspace also excludes `Complete`

Set `AI Request - FS` to `Pending`.

The button queues matching records, not merely visible rows. It does not execute an AI model. Blank AI Request values must first be initialized to Not Requested.

## Dependencies

Create a self-relation named `Depends On - FS` and reciprocal relation `Required By - FS`. Model output may suggest prerequisites for review but must never silently modify dependency links. A task is dependency-ready only when all prerequisites are complete.

## Integration permissions

Create a Notion internal integration and share only the required database(s). Use read access for task context and write access for the automation fields. Keep tokens and database IDs out of public source files.
