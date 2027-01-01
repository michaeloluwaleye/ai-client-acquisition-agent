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
- [x] Research safety regression: 5/5 saved synthetic model responses passed strengthened evidence safeguards after correction. This validates the safeguards, not raw extraction accuracy.
- [ ] Improve extraction accuracy, complete approved-source workflow validation, and test failure recovery and concurrency.
- [ ] Verify five real prospect records and evidence sources.
- [x] Test deterministic fit scoring and evidence-completeness routing with synthetic data.
- [x] Verify a controlled Google Sheets write-back to the intended synthetic row (three cells updated).
- [x] Human review ledger: 4/4 synthetic decision-recording tests passed.
- [x] Match both initial services and generate synthetic outreach drafts; simulate follow-up, suppression and appointment flows (5/5 simulation tests).
- [x] Local appointment/calendar simulation: 11/11 tests passed, including conflict handling. Monitoring dashboard verified; no duplicate simulation event IDs reported.
- [ ] Implement authenticated human approval and persistent cross-scenario suppression; integrate approved-source retrieval, sandbox email/calendar, reply management and external alerts.
- [ ] Execute connected end-to-end integration tests.
- [ ] Complete UAT and a safe demo.

## Development milestones

| Phase | Status |
|---|---|
| Qualification engine | Synthetic acceptance tests passed (16/16); concurrency and failure-recovery testing pending |
| AI research and enrichment | Partial: 5/5 strengthened safeguard replay tests passed; live-source retrieval and extraction accuracy improvements pending |
| Human review | Partial: 4/4 decision-recording tests passed; authenticated approval pending |
| Service matching and outreach | Partial: two catalogue products matched and synthetic drafts generated; no live email |
| Follow-ups and reply management | Partial: scheduling and suppression simulated; persistent cross-scenario controls and inbox integration pending |
| Appointment setting | Partial: 5/5 outreach/booking simulations and 11/11 local calendar tests passed; external calendar integration pending |
| Monitoring and deployment | Partial: dashboard verified; external alerts and connected end-to-end tests pending |

All four development scenarios were reported inactive. No live outreach or real appointments have been initiated. Later phases were tested using individual modules and synthetic inputs, not a fully connected workflow. Coverage of the development architecture does not establish production readiness.

### AI output validation finding
Four of five additional synthetic extraction responses contained unsupported claims. After validation rules were strengthened, all five saved responses passed the safety replay checks. This demonstrates detection and rejection of unsupported content, not a 100% accurate model. Human evidence verification remains mandatory. Commercial performance and live-source research have not been established.

## Related portfolio projects
- [YouTube Comment Intelligence Agent](https://github.com/michaeloluwaleye/youtube-comment-intelligence-agent) — deployed controlled live pilot.
- [AI Lead Qualification & Sales Routing Agent](https://github.com/michaeloluwaleye/ai-lead-qualification-sales-routing-agent) — implemented, UAT-tested portfolio MVP.

## Disclosure
This public repository intentionally excludes complete scenario blueprints, proprietary implementation logic, credentials, account metadata, private prompts and real prospect records. Examples will be synthetic or redacted. No automated sending in v1.

## Licence
No open-source licence is granted at this stage. All rights reserved unless otherwise stated.

## Disclaimer
This is a self-directed internal development project; targets are not validated customer results.

## Test evidence

[Read the synthetic milestone report](docs/synthetic-milestones.md) for observed outcomes, replay limitations and deployment prerequisites.

[Connected test results](docs/connected-validation.md) · [Pilot readiness assessment](docs/pilot-readiness.md)
