# Customer.io migration

Status: **not implemented**. This fork currently uses the original MongoDB, QStash and SES/PostShiba stack. Do not deploy it as a Customer.io replacement.

## Goal

Use the existing Customer.io workspace for newsletter audiences, delivery, scheduling and email assets, and the existing Railway account for the app and durable application data. Preserve the MailCheap authoring, review, public archive, REST and MCP workflows wherever feasible. Keep credentials and customer data out of the repository.

## Boundary and open decisions

- Customer.io is the source of truth for its native subscription preferences, suppression, delivery and broadcast status. MailCheap must never silently re-subscribe a suppressed or unsubscribed person.
- AI Daily and the education service remain the source of truth for membership, purchases and refunds. Existing Customer.io profiles must not be imported, overwritten or removed as part of setup without a separately scoped operation.
- Customer.io's App API supports one-time newsletters and API-triggered broadcasts. A trigger may immediately send or schedule delivery, and individual recipient IDs must already exist in the workspace. Treat scheduling as a send-capable operation, never as a harmless draft. See https://docs.customer.io/integrations/api/app/ and https://docs.customer.io/messaging/send/broadcasts/api-triggered-broadcasts/.
- Its model is not a drop-in replacement for MailCheap's provider interface, which also provisions tenants, checks domains, manages provider suspension and translates provider events. Audit each behavior and fail closed where parity is missing.
- Railway hosting does not replace MongoDB by itself. The application uses Mongoose models, account scoping, transactions and indexes throughout. Decide whether Railway-hosted MongoDB or a tested database migration best satisfies the existing-service requirement; do not claim MongoDB is removed until the code and a durable replacement are verified.
- Customer.io may schedule broadcasts, but MailCheap's QStash jobs also handle account deletion, import cleanup and other internal tasks. Inventory each job and replace it with a durable authenticated mechanism before removing QStash.
- Customer.io Assets may host message images; access, APIs, formats, size and existing asset migration need verification. It is not a substitute for private audio storage or database backups.
- The October 2026 Customer.io plan, discount and account state are historical observations, not current billing confirmation. Additional usage may incur charges.
- The public upstream AGPL-3.0 license and notices remain in place. This fork is public; never commit credentials, personal data or private workspace identifiers.

## Milestones

1. Inventory provider contracts, job consumers, MongoDB and consent flows. Record mapping and unsupported capabilities.
2. Implement a feature-flagged Customer.io adapter that defaults to disabled. Separate draft/review from scheduling and sending; classify unknown network results as requiring reconciliation, not blind retry.
3. Implement consent and suppression reconciliation, event authentication, idempotency and account boundaries. Prove that an unsubscribe cannot be reversed by synchronization.
4. Replace every QStash task with a durable alternative, and replace or reuse a durable database with migration and rollback verified on disposable data.
5. Run unit and integration tests, a disposable local end-to-end instance, then an approved single-recipient test with live readback. Verify bounced, unsubscribed and duplicate cases before any production use.
6. Configure hosting, DNS, credentials, backups and real broadcasts only within the user's authorized scope. Deployment and external mail sending require explicit authorization for the target and impact.

## Known gaps in this fork

No Customer.io adapter, database migration, job replacement, provider-event reconciliation, staging environment, or delivery verification has been added yet. The upstream `EMAIL_PROVIDER` switch still accepts only SES and PostShiba. Any prior claim that Customer.io alone replaces all MailCheap infrastructure applies to a different managed-service architecture, not this unmodified codebase.
