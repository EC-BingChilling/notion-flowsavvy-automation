# Notion dashboard AI Autofill button

## Purpose

One dashboard-level button queues every database page matching the configured filters. No per-row button is required.

## Current action

Edit pages in `Summer 2026 Master View` matching all:
- `AI Request - FS` = `Not Requested`
- `Important` is checked
- `progress` is not `done`; original workspace also excludes `Complete`

Action: set `AI Request - FS` to `Pending`.

## Expected behavior

The button changes Notion properties only. It does not start LM Studio, Python, or FlowSavvy. The local Windows worker will later poll for Pending records.

## Safe use

- Initialize blank values to Not Requested before using the bulk action.
- Verify filters before clicking; the action applies across the database.
- Repeated clicks should not re-queue Processing or Needs Review records because they no longer match Not Requested.
- The worker must claim requests safely and be idempotent.
