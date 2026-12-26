# JurisGuide Uganda

An independent educational legal-technology prototype working across ten Ugandan Acts. Run with any static HTTP server, e.g. `python -m http.server 8080 --directory dist`. Tests: `node --test tests/*.test.cjs`. No account, AI service, backend or dependency required.

## Short project explanation (under 500 words)

**Problem.** Everyday legal issues in Uganda can be difficult to navigate. People may not know which law is relevant, what information they need, or when to seek advice. A generalized chatbot can also confidently invent rules or miss exceptions.

**Solution.** JurisGuide provides an accessible mobile-first navigator for housing, employment, contracts, consumer transactions, privacy, public records, electronic transactions, corporate compliance, workplace safety and constitutional human rights. Each module identifies a specific Act, explains selected provisions in plain language, links to the source and provides a structured checklist. A small deterministic rules engine highlights potential issues, missing facts and facts reported by the user. For example, equal monthly residential rent of UGX 300,000 and a requested UGX 600,000 security deposit produces a review flag under the deposit comparison in the Landlord and Tenant Act. The advanced matter workspace combines several legal areas in one dossier: select a research bundle, assess each Act, record evidence availability and non-identifying dates, and export source-linked findings. The app also links to relevant agencies, Justice Centres Uganda and selected judgments for further reading. Users can print or save a report to prepare for professional advice.

**Benefits.** It narrows the research task, encourages users to preserve relevant documents and makes the reasoning and legal references visible. It requires no AI API, sign-in, payments or uploaded documents. It can be extended by adding source-reviewed modules and regression tests.

**Limitations and ethical considerations.** This is a selection of educational checks, not a comprehensive legal corpus, lawyer, court, validity certificate, advice, prediction or deadline calculator. The legal editions displayed are dated and later amendments, regulations and judgments require independent verification; the prototype is not professionally reviewed. It relies on self-reported facts and does not infer the legality of an agreement from a “fact noted.” Unclear facts are surfaced rather than guessed. The app does not collect names, identity details or private documents; answers are kept temporarily in page memory and printed or downloaded only by the user. Hosting providers may keep routine technical logs. A qualified Ugandan advocate should verify a real case, document or deadline.

## Suggested 3-minute demo
1. Open the home screen and search for a topic (20 seconds).
2. Choose housing, load the fictional deposit example and show the calculation, missing information and cited source (50 seconds).
3. Open the contract module, compare the threshold, then open privacy and show its different workflow (50 seconds).
4. Print or download the report and open the source library and legal help (40 seconds).
5. Explain the limitation: no legal verdicts, no real data collection, and source editions must be kept current (20 seconds).

## Source policy
Source links and edition dates are included in each module and report. Research was checked on 26 December 2026; the source texts are not represented as a complete current consolidation. New modules require review of applicable sections, commencement, amendments and legal exceptions, and tests for missing facts. Do not publish this as a legal service without professional review.

## Advanced workflow (version 2)

- Ten Acts and five cross-Act bundles. No account or uploads required by the app itself; the hosted preview is access-controlled.
- Matter-level aggregate issue counts distinguish assessed and unassessed Acts. Edits invalidate stale findings until reassessment.
- Evidence availability statuses and structured event dates are kept locally in page memory.
- Formal printable and downloadable dossier with individual findings, source links and review limitations. Related judgments are research references, not summaries of their holdings.
- No automated legal limitation, jurisdiction, safety certification or professional advice. Urgent danger, detention, or time-sensitive cases are referred for timely qualified help.

## Strategy analysis (version 2)
The strategy workspace frames each selected matter as an issue, governing legal source, application to self-reported facts, counter-position to test, evidence gaps, and practical preparation questions. The user chooses a research, negotiation, advocate consultation, or compliance-review objective. It produces a prioritized action plan and includes a structured strategy section in the combined dossier. The framework is deterministic: it will not invent facts, impersonate a lawyer, automatically contact another party, or claim an outcome. Unassessed modules have no factual application. Urgent concerns trigger human referral, and possible opposing explanations are distinguished from actual statements.

## Case-law research library (version 3)
Nine curated case-law leads, seven with Lawpoint commentary links; every record has a ULII judgment link or judgment PDF, court and date, reported result, distinguishing considerations, evidence to examine, and a transparent verification label. Case citations are surfaced by Act and in the strategy and downloadable dossier. Matched case-law is a research lead, not a finding applicable to a user. Index-level review does not certify the full judgment or later treatment. No automatic scraping, AI training, or citator is provided.
