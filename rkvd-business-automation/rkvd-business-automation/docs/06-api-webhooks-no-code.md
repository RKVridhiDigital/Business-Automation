# APIs, webhooks and no-code automation

## API basics
An API lets systems exchange structured requests and responses. A webhook sends an event to a configured endpoint when something happens.

## Webhook handling checklist
1. Verify the sender using the provider's supported signature/authentication method.
2. Validate the event schema.
3. Record the event ID and reject duplicates safely.
4. Acknowledge promptly; process longer work asynchronously where appropriate.
5. Retry transient failures with bounded backoff.
6. Send persistent failures to a monitored review queue.

No-code tools can accelerate prototypes, but production workflows still need ownership, access controls, monitoring and documented fallbacks.
