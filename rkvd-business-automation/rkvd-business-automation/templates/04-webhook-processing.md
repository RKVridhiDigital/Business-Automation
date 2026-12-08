# Webhook processing template

1. Receive event.
2. Authenticate/verify signature.
3. Validate schema.
4. Check event ID for duplicates.
5. Persist minimal event metadata.
6. Process asynchronously if needed.
7. Retry transient errors with bounded backoff.
8. Send persistent errors to a monitored dead-letter queue.
9. Record outcome and correlation ID.

Never log secrets or full sensitive payloads by default.
