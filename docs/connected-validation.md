# Connected synthetic validation

31 December 2026

A local test runner passed synthetic data through 27 module calls across four inactive development workflows. It reused a saved model response. No new AI request, live outreach or provider booking was made.

| Check | Observed outcome |
|---|---|
| Duplicate processing | Two processes raced to register one prospect. One succeeded and the other returned a duplicate. |
| Review | A test identity approved the prospect and draft separately. Invalid credentials, replayed approval and a changed draft were blocked. Rejection cases stopped before delivery. |
| Connection failure | The isolated receiver disconnected after acceptance. Retrying left one captured message. An alert survived a database restart. |
| Replies and scheduling | Interest stopped follow-ups. A simulated booking succeeded, an overlapping slot was refused, and rescheduling and cancellation succeeded. |
| Opt-out | A later unsubscribe persisted across restart and blocked a different identifier for the same test domain. |

## Human acceptance follow-up

The repository owner separately approved one synthetic prospect and its exact draft. Both decisions were verified against the private review record. A subsequent connected run used these decisions and passed ten grouped checks. Prospect approval alone left delivery blocked. Synchronising again after restart recorded no duplicate approvals. The local sink captured one message in this run and the test calendar had no remaining bookings after cancellation.

Four additional worker interruptions tested delivery recovery. Matching receipts restored the recorded delivery status without a resend. Unknown and conflicting receipts required review. Suppression blocked further processing. An orchestration replay with a missing draft approval stopped before calling any workflow modules.

These results cover the synthetic revision only. Source-policy tests used mock responses. Live-source validation, distributed concurrency, external provider integration and unattended operation remain unverified. No real email, appointment or production activation was authorised. These results do not demonstrate customer acquisition or conversion rates.
