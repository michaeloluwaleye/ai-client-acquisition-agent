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

The tests used a local mail sink, a test calendar and a shared local database. A separate exercise recorded a synthetic recovery alert in a private issue. Source-policy tests used mock responses. Human sign-off, live-source validation, distributed concurrency, provider integration and unattended operation remain unverified. These results do not demonstrate customer acquisition or conversion rates.
