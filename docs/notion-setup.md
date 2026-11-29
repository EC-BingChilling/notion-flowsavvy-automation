# Notion setup

This documents the original workspace and how to adapt it. The implementation should use configurable property names and option values.

## Original database

Task database: `Summer 2026 Master View`.

Existing properties observed:
- `lecture/assignment` — title
- `course` — relation to a separate `curriculum` database
- `date`, `due date` — dates
- `progress` — status
- `Area` — Personal / Work
- `Important`, `Urgent` — checkboxes

Course page prefixes `[P]` and `[W]` mean Personal and Work. They provide context, not a FlowSavvy classification. For example, `Individual Tasks` can contain tasks for any category.

## Automation properties on the task database

| Name | Type | Purpose |
|---|---|---|
| Duration (Mins) - FS | Number | Suggested/approved duration |
| Automation Status - FS | Select | Backlog, Ready, Scheduled, Done, Blocked |
| FlowSavvy List | Select | Technical Projects, Interview Prep, Life Admin, Career and Grad |
| FlowSavvy Task ID | Text | External identifier for idempotency |
| Depends On - FS | Self-relation | Prerequisites |
| Required By - FS | Reciprocal relation | Tasks depending on this task |
| AI Request - FS | Select | Not Requested, Pending, Processing, Needs Review, Complete, Error |

## Course/project archive control

In the related `curriculum` database, use a title prefix to mark archived entries: rename the curriculum/project title so it begins with the exact string `[Archived] ` (including the trailing space). Example: `[Archived] Post-Grad Notion Revamp`. Active entries have no `[Archived]` prefix. No extra checkbox property is needed.

The worker must inspect the task's related `course` page(s) before AI classification or FlowSavvy scheduling:
- If any related course/project has `Archived` checked, do not classify or schedule that task.
- Set its `Automation Status - FS` to `Blocked` (or preserve a terminal/manual status) and record a clear reason in logs or a future user-facing note field.
- If the task has no related course, this archive rule does not apply; evaluate the other eligibility rules.
- Unarchiving a course makes its tasks eligible for a later manual AI Autofill run, but must not automatically schedule them merely because the checkbox was cleared.
- Archiving a course must not delete tasks or cancel existing FlowSavvy tasks automatically. Cancellation is a separate, explicit future feature.

Use the title prefix rather than a separate checkbox: it is visible, reversible, and can be read from the related page title through the Notion API.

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

The button queues matching records, not merely visible rows. It does not execute an AI model. Blank AI Request values must first be initialized to Not Requested. The worker independently checks the related course's `Archived` checkbox; the button does not need to duplicate that logic.

## Dependencies

Create a self-relation named `Depends On - FS` and reciprocal relation `Required By - FS`. Model output may suggest prerequisites for review but must never silently modify dependency links. A task is dependency-ready only when all prerequisites are complete.

## Integration permissions

Share both the task database and related `curriculum` database with the Notion internal integration. Grant read access to both; grant write access only where the worker must update automation properties. Keep tokens and database IDs out of public source files.
