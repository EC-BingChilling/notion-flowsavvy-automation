# Troubleshooting

## Bulk button updates no records
- Check that records have AI Request - FS = Not Requested, not blank.
- Check Important is selected.
- Verify progress filters match the actual options in the workspace.
- Remember that the button applies to all matching database pages, not only visible rows.

## Records disappear from initialization view
If the view filters AI Request - FS is empty, a record disappears after being assigned Not Requested. This is expected filtering behavior; the page is not deleted.

## Model memory pressure
- Check Task Manager > Performance > Memory and GPU.
- Close memory-heavy applications.
- Avoid unnecessarily large context sizes.
- Do not keep the model loaded when no requests are pending.
- Benchmark a smaller quantized model if needed.

## Local API unavailable
- Confirm LM Studio's local server is started.
- Confirm base URL and model ID.
- Keep the endpoint bound to localhost.

## Duplicate FlowSavvy task risk
Never blindly retry task creation after an ambiguous timeout. Reconcile by external ID or another idempotency mechanism before retrying.
