# Demo 1: Lead form to CRM

**Goal:** capture a new enquiry and create a CRM task.

**Trigger:** a fictional website form submission.

**Steps:**
1. Validate required fields.
2. Check consent status.
3. Search CRM for an existing record.
4. Create or update the record.
5. Assign an owner using a simple territory rule.
6. Create a follow-up task.
7. Log outcome and notify the team.

**Failure paths:** invalid data → correction queue; no consent → no promotional follow-up; CRM unavailable → retry queue.

**Success measures:** valid-record rate, duplicate rate, time to first response.
