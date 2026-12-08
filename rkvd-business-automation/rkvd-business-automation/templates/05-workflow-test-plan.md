# Workflow test plan

- Workflow/version:
- Owner:
- Test environment:
- Test data source:
- Expected result:

| Case | Input/condition | Expected behavior | Actual result | Pass? |
|---|---|---|---|---|
| Happy path | Valid event | Completes once | | |
| Duplicate | Same event ID | No duplicate action | | |
| Invalid | Missing required field | Safe rejection/queue | | |
| Timeout | Downstream unavailable | Bounded retry/fallback | | |
| Opt-out | Consent withdrawn | Suppress promotional sends | | |
| Permission | Insufficient access | Deny and alert | | |
