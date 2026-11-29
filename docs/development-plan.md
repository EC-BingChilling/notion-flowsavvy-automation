# Development plan

## Phase 0 — Design and workspace documentation
- [x] Verify public GitHub repository
- [x] Document current Notion schema and bulk button
- [x] Record initial local-model smoke test
- [ ] Verify Notion API schema against a sanitized test record
- [ ] Verify current FlowSavvy API contract and plan requirements

## Phase 1 — Foundation
- [ ] Package layout and dependency management
- [ ] Typed configuration and validation
- [ ] Secret-safe logging
- [ ] Unit-test framework and CI

## Phase 2 — Notion read-only client
- [ ] Authenticate from environment
- [ ] Query bounded Pending requests
- [ ] Normalize page data into internal task model
- [ ] Mocked tests and dry-run CLI

## Phase 3 — Local classification
- [ ] LM Studio local API client
- [ ] Strict JSON validation
- [ ] Allowed-category validation
- [ ] Preserve manual destination values
- [ ] Conservative review policy
- [ ] Synthetic fixtures and model benchmark

## Phase 4 — Notion write-back
- [ ] Safe claim / processing state
- [ ] Write suggestions
- [ ] Set Needs Review
- [ ] Recover from transient failures

## Phase 5 — FlowSavvy
- [ ] Verify official API contract
- [ ] Explicit approval gate
- [ ] Validate dependencies and destination
- [ ] Create task and persist task ID
- [ ] Reconcile ambiguous timeouts
- [ ] Completion synchronization

## Phase 6 — Windows operation
- [ ] Dry-run and live CLI modes
- [ ] Single-instance lock
- [ ] Windows Task Scheduler configuration
- [ ] Bounded polling, logs, and recovery

## Phase 7 — Portfolio polish
- [ ] Architecture diagram
- [ ] Reproducible setup guide
- [ ] Synthetic screenshots and examples
- [ ] CI badge, test instructions, changelog
