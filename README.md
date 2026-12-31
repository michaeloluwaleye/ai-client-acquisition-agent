# AI Client Acquisition & Appointment Setting Agent

**Status: In development — internal proof of concept, not a deployed client product.**

An internal B2B prospect research, qualification, human-reviewed outreach and appointment-setting workflow for a UK AI automation consultancy. The initial test market is UK recruitment businesses; the planned service catalogue will support multiple AI automation products.

## Business problem
Prospect discovery, research, qualification and follow-up are time-consuming. This project explores evidence-grounded automation without inventing business problems or sending unsolicited messages automatically.

## MVP scope
- Research UK recruitment agencies: five initial prospects, then a target batch of 25.
- Record verifiable company facts, source URLs and research dates.
- Apply transparent fit scoring and exception handling.
- Prepare AI-assisted outreach drafts for explicit human approval.
- Track review and follow-up statuses.

## High-level workflow
Google Sheets → Make.com validation → research/enrichment → deterministic fit scoring → AI-assisted draft → human review → CRM tracking and notifications.

## Current progress — 31 December 2026
- [x] Imported a 26-column Google Sheets prospect tracker.
- [x] Confirmed Make.com Search Rows reads synthetic test record TEST-001.
- [x] Import and inspect a validation router with a fallback branch; verify synthetic opted-out and missing-website cases reach fallback.
- [x] Verify initial Router routing with three synthetic cases: valid record, opt-out and missing website.
- [x] Expanded qualification engine v3.3: 16/16 synthetic acceptance tests passed, including Hot/Warm/Cold scoring, evidence completeness, UK scope, opt-outs, invalid input, duplicate prevention, stale research and approval preservation.
- [x] Repeat search returned zero eligible synthetic records after processing.
- [x] AI research lab: successful structured evidence extraction from synthetic research material after schema corrections; four additional simulated evidence-validation tests passed.
- [ ] Complete AI research negative tests, approved-source workflow validation, failure-recovery and concurrency testing.
- [ ] Verify five real prospect records and evidence sources.
- [x] Test deterministic fit scoring and evidence-completeness routing with synthetic data; no outreach generation yet.
- [x] Verify a controlled Google Sheets write-back to the intended synthetic row (three cells updated).
- [ ] Implement separate human approval, suppression and contact-eligibility gates.
- [ ] Implement service matching against an expandable catalogue and test AI-assisted draft generation (review only; no sending).
- [ ] Build follow-up and reply management, appointment setting, and operational monitoring.
- [ ] Complete UAT and a safe demo.

## Development milestones

| Phase | Status |
|---|---|
| Qualification engine | Synthetic acceptance tests passed (16/16); concurrency and failure-recovery testing pending |
| AI research and enrichment | Partial: structured extraction demonstrated; negative and source-workflow tests pending |
| Human review | Planned |
| Service matching and outreach | Planned |
| Follow-ups and reply management | Planned |
| Appointment setting | Planned |
| Monitoring and deployment | Planned |

Both development scenarios remain inactive. No live outreach or appointments have been initiated. The reported tests used isolated synthetic data; production readiness, commercial performance and live-source research have not been established.

## Related portfolio projects
- [YouTube Comment Intelligence Agent](https://github.com/michaeloluwaleye/youtube-comment-intelligence-agent) — deployed controlled live pilot.
- [AI Lead Qualification & Sales Routing Agent](https://github.com/michaeloluwaleye/ai-lead-qualification-sales-routing-agent) — implemented, UAT-tested portfolio MVP.

## Disclosure
This public repository intentionally excludes complete scenario blueprints, proprietary implementation logic, credentials, account metadata, private prompts and real prospect records. Examples will be synthetic or redacted. No automated sending in v1.

## Licence
No open-source licence is granted at this stage. All rights reserved unless otherwise stated.

## Disclaimer
This is a self-directed internal development project; targets are not validated customer results.
