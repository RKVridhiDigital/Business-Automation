# Lead follow-up template

**Trigger:** new lead received

**Preconditions:** required fields valid; consent status checked.

**Actions:**
1. Create/update CRM record.
2. Assign owner.
3. Send acknowledgement only through an approved channel and in line with consent/platform rules.
4. Create follow-up task with due date.
5. Suppress promotional messages after opt-out.

**Exception queue:** validation failure, duplicate conflict, CRM outage.

**Metrics:** response time, conversion rate, opt-out rate, duplicate rate.
