# Lead capture and follow-ups

## Reference flow
Form submission → validation → consent check → CRM record create/update → owner assignment → acknowledgement → scheduled follow-up task.

## Good practices
- Collect only fields needed for the stated purpose.
- Explain how submitted information will be used.
- Record the source and timestamp of consent where applicable.
- Prevent duplicate records using a stable business identifier.
- Stop promotional follow-ups when consent is absent or withdrawn.
- Route uncertain or high-value cases to a person.

## Example fields
`lead_id`, `created_at`, `source`, `name`, `business_email`, `interest`,
`consent_status`, `owner_id`, `lifecycle_stage`.
