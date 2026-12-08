# Workflow testing, privacy and security

## Test cases
- Valid event
- Missing or malformed fields
- Duplicate event
- Delayed event
- API timeout and rate limit
- Expired or revoked credential
- User opt-out
- CRM record already exists
- Human approval rejected
- Downstream service unavailable

## Security baseline
- Store secrets in a managed secret store, never in source control.
- Use least privilege and separate test/production credentials.
- Encrypt data in transit and use provider-supported encryption at rest.
- Restrict logs; redact tokens and unnecessary personal data.
- Define retention and deletion procedures.
- Review vendors, permissions and data transfers.
- Maintain an incident contact and rollback plan.

This is a general engineering checklist, not legal advice. Confirm obligations for your jurisdiction and industry.
