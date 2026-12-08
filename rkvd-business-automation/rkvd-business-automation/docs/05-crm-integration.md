# CRM integration

## Integration pattern
Source system → authenticated integration layer → field mapping and validation → CRM API → response handling → audit log.

## Reliability
- Use least-privilege credentials and rotate them.
- Respect API rate limits and pagination.
- Use idempotency keys where supported.
- Handle timeouts, retries and partial failures.
- Keep a mapping document for source and destination fields.
- Avoid copying sensitive fields unless there is a documented need.
