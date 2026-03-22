# PRD: Bias Detection & DEI Compliance Monitoring

## 1. Overview

Bias Detection & DEI Compliance Monitoring is a P2 feature that equips HR Admins and Recruiters with automated tooling to identify, prevent, and remediate bias throughout the hiring lifecycle. The feature operates across two surfaces: (1) a real-time language auditor that scans job descriptions and screening criteria for gendered, exclusionary, or unnecessarily restrictive language before publication; and (2) a continuous pipeline monitor that performs adverse-impact analysis on candidate progression across pipeline stage transitions, alerting stakeholders when statistically significant demographic drop-off patterns emerge.

This feature is a core differentiator for LTI. Competitors like Greenhouse and Lever offer limited or bolt-on bias detection; LTI embeds it natively into every hiring workflow. It also addresses growing regulatory pressure (EEOC adverse-impact guidelines, NYC Local Law 144 on automated employment decision tools, EU AI Act) that mid-market companies increasingly face but lack tooling to manage.

## 2. Problem Statement

- **What pain point does this solve?** Unconscious bias in job descriptions, screening criteria, and stage-transition decisions leads to homogeneous candidate pools, legal liability, and reputational harm. Most mid-market companies (200-5,000 employees) lack dedicated DEI analysts, so bias goes undetected until it manifests as hiring-outcome disparity.
- **Who is affected?** Recruiters who write job descriptions and configure screening criteria; HR Admins responsible for organizational compliance and DEI reporting; indirectly, candidates from underrepresented groups who are filtered out by biased language or criteria.
- **What happens today without this feature?** Job descriptions are published without inclusive-language review. Screening criteria may include unnecessarily strict requirements (e.g., "10 years experience" for a mid-level role, or a specific degree when equivalent experience would suffice). Pipeline drop-off by demographic group goes unmonitored. Organizations learn about bias only after the fact -- through complaints, lawsuits, or annual diversity reports that reveal poor outcomes too late to correct.

## 3. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Reduce biased language in job postings | % of published job requisitions with zero unresolved bias findings (warning or critical severity) | >= 90% within 6 months of adoption |
| Increase recruiter adoption of language suggestions | Acceptance rate of bias-audit suggestions (accepted / total suggestions surfaced) | >= 60% |
| Detect adverse-impact patterns early | Median time from detecting a statistically significant drop-off to the first bias alert delivered to HR Admin | < 24 hours |
| Improve pipeline demographic parity | Reduction in four-fifths rule violations across pipeline stage transitions per organization | 30% reduction within 12 months |
| Ensure compliance audit readiness | % of organizations with a complete bias audit trail for all open job requisitions | 100% |

## 4. Scope

### In Scope

- Real-time job description language audit when a job description is created or updated
- Screening-criteria fairness analysis (flagging unnecessarily restrictive experience requirements, non-inclusive skill phrasing, and over-indexing on educational qualifications)
- Adverse-impact analysis on candidate pipeline stage transitions for each job requisition
- DEI compliance dashboard for HR Admins with per-requisition and aggregate views
- Bias audit log creation and lifecycle management (create, resolve, dismiss)
- Bias alert notifications to HR Admin and Recruiter roles
- Interview panel diversity scoring
- Exportable audit reports for regulatory compliance (CSV/PDF)

### Out of Scope

- Candidate self-identification demographic data collection (requires separate consent and legal workflow -- will be a prerequisite handled in a dedicated feature)
- Automated remediation (e.g., auto-rewriting job descriptions) -- the system suggests, humans decide
- Third-party EEOC/OFCCP report filing integration (Phase 3 consideration)
- Bias detection in interview scorecard free-text content (planned for Phase 2)
- Real-time bias detection during live interviews (out of product scope)

## 5. User Stories

| ID | As a... | I want to... | So that... | Priority |
|---|---|---|---|---|
| US-001 | Recruiter | see bias warnings inline as I draft a job description | I can fix exclusionary language before publishing | Must have |
| US-002 | Recruiter | receive specific alternative phrasing suggestions for flagged text | I do not need to guess how to rewrite biased language | Must have |
| US-003 | Recruiter | accept or dismiss individual bias suggestions with one click | I stay in my writing flow without context switching | Must have |
| US-004 | HR Admin | view a DEI compliance dashboard showing pipeline demographic breakdowns by stage | I can identify where underrepresented candidates drop off | Must have |
| US-005 | HR Admin | receive an alert when adverse-impact analysis detects a statistically significant drop-off at any pipeline stage | I can investigate and intervene before the requisition closes | Must have |
| US-006 | HR Admin | see a history of all bias audit entries for a given job requisition, including resolution status | I can demonstrate compliance in audits | Must have |
| US-007 | Recruiter | view a fairness score for my screening criteria configuration that flags unnecessarily restrictive criteria | I can widen the candidate pool without lowering quality | Should have |
| US-008 | HR Admin | export a DEI compliance report for a date range as CSV or PDF | I can share it with leadership and legal counsel | Should have |
| US-009 | HR Admin | see interview panel diversity scores for each interview based on the panel's composition | I can ensure diverse representation in evaluation panels | Should have |
| US-010 | HR Admin | configure organization-level thresholds for adverse-impact alerting (e.g., four-fifths rule threshold, minimum sample size) | I can tune sensitivity to my organization's context and legal requirements | Should have |
| US-011 | Recruiter | see a bias-audit summary badge on the job requisition list view | I can quickly identify which requisitions need attention | Nice to have |

## 6. Functional Requirements

### FR-001: Job Description Language Audit

- **Description**: When a job description is created or updated, the AI Bias Detection Engine scans the text for gendered language, exclusionary phrasing, unnecessarily aggressive tone, and ableist terms. Results are recorded in the bias audit log.
- **Acceptance Criteria**:
  - [ ] Given a Recruiter saves a job description containing "he should be a rockstar developer", when the bias audit completes, then a bias audit entry is created with warning severity, noting the gendered pronoun and aggressive tone, with suggested neutral alternatives
  - [ ] Given a Recruiter saves a job description with fully inclusive language, when the bias audit completes, then a bias audit entry is created with info severity and no findings
  - [ ] Given the bias audit returns findings, when the Recruiter views the job description editor, then flagged phrases are underlined in-context with tooltip explanations and suggested replacements
  - [ ] Given a critical-severity bias finding exists, when the Recruiter attempts to publish the job requisition, then the system displays a blocking warning requiring acknowledgment before proceeding
  - [ ] The language audit completes and returns results within 3 seconds of the job description save event
- **Business Rules**:
  - The audit runs on every save of the job description, not only on publish
  - All audit results are scoped to the same organization as the job requisition
  - Critical-severity findings block publication by default; this behavior is configurable at the organization level

### FR-002: Screening Criteria Fairness Analysis

- **Description**: When screening requirements are created or modified for a job requisition, the system evaluates them for potential adverse impact. It flags experience requirements above 8 years as potentially exclusionary, mandatory education requirements as potentially limiting, and identifies skill criteria that may correlate with demographic exclusion. Results are recorded in the bias audit log.
- **Acceptance Criteria**:
  - [ ] Given a Recruiter adds a must-have requirement with a minimum of 12 years of experience, when the fairness analysis runs, then a warning-level bias audit entry is created noting the excessive experience requirement and recommending a maximum of 8 years
  - [ ] Given a Recruiter adds a requirement for "culture fit" as a skill, when the fairness analysis runs, then a critical-severity bias audit entry is created with a suggestion to replace it with measurable behavioral criteria
  - [ ] Given a job requisition has 5 requirements where 4 are must-have education requirements, when the fairness analysis runs, then a bias audit entry is created flagging over-reliance on educational qualifications
  - [ ] The fairness analysis runs within 2 seconds of any requirement change
- **Business Rules**:
  - The minimum-years threshold for flagging is configurable at the organization level (default: 8 years)
  - Requirements are analyzed in aggregate -- if education-only requirements account for more than 40% of the total scoring weight, a warning is generated

### FR-003: Pipeline Adverse-Impact Analysis

- **Description**: The system continuously monitors candidate stage transitions for each job requisition. When the sample size reaches a configurable minimum (default: 30 applications), the system runs four-fifths rule analysis on the pass-through rate for each pipeline stage transition, segmented by available demographic dimensions. When a violation is detected, a bias audit entry is created and a bias alert notification is sent to all organization admins.
- **Acceptance Criteria**:
  - [ ] Given a job requisition has 40 applications and the pass-through rate from the Screening stage to the Interview stage is 60% for Group A but 20% for Group B, when the adverse-impact analysis runs, then a critical-severity bias audit entry is created recording the stage, the affected groups, and the selection rate ratio (0.33, below the four-fifths threshold of 0.80)
  - [ ] Given an adverse-impact violation is detected, when the bias audit entry is created, then a bias alert notification is sent to all organization admins linking to the new audit entry
  - [ ] Given a job requisition has fewer than the configured minimum sample size of applications, when the analysis check runs, then no adverse-impact analysis is performed and no audit entry is created
  - [ ] The adverse-impact analysis runs as a background job triggered whenever an application changes pipeline stage, completing within 10 seconds
- **Business Rules**:
  - Minimum sample size is configurable at the organization level (default: 30)
  - The four-fifths rule threshold is configurable at the organization level (default: 0.80)
  - Analysis is re-run on every stage transition, not on a schedule, to enable near-real-time detection
  - Demographic data availability depends on legal jurisdiction; the system must gracefully degrade when demographic data is absent (no analysis, no error)

### FR-004: DEI Compliance Dashboard

- **Description**: A dashboard view accessible to HR Admins displaying: (a) organization-wide bias audit summary (open/resolved findings by severity), (b) per-requisition pipeline demographic funnel visualization, (c) adverse-impact alerts timeline, (d) interview panel diversity scores. All data is scoped to the user's organization.
- **Acceptance Criteria**:
  - [ ] Given an HR Admin navigates to the DEI dashboard, when the page loads, then it displays aggregate counts of bias audit entries grouped by severity and resolution status for the current organization
  - [ ] Given an HR Admin selects a specific job requisition from the dashboard, when the detail view loads, then it displays a funnel chart showing candidate counts at each pipeline stage (in order), with pass-through rates and any four-fifths rule violations highlighted in red
  - [ ] Given an HR Admin views the alerts timeline, when it renders, then it shows a chronologically ordered list of warning and critical bias audit entries, filterable by audit type and date range
  - [ ] Given an HR Admin views a job requisition detail, when interview panel data exists, then a panel diversity score is displayed based on the composition of the interview panel
  - [ ] The dashboard loads initial data within 2 seconds for organizations with up to 500 active job requisitions
- **Business Rules**:
  - Dashboard is only accessible to organization admins; Recruiters can see bias audit results inline on their own requisitions but cannot access the aggregate dashboard
  - All data is strictly isolated by organization

### FR-005: Bias Audit Resolution Workflow

- **Description**: Users can interact with bias audit entries to accept suggestions (marking them resolved), dismiss findings with a reason, or escalate to HR Admin. The system tracks the full lifecycle of each audit entry.
- **Acceptance Criteria**:
  - [ ] Given a Recruiter views a job description bias finding, when they click "Accept suggestion", then the suggested text replacement is applied to the job description and the audit entry is marked as resolved
  - [ ] Given a Recruiter clicks "Dismiss" on a bias finding, when they provide a dismissal reason, then the reason is recorded in the audit entry and the finding is marked as resolved
  - [ ] Given a Recruiter dismisses a critical-severity finding, when the dismissal is saved, then a bias alert notification is sent to all organization admins informing them of the dismissal
  - [ ] Given an HR Admin views a dismissed bias finding, when they review it, then they can see the original findings, the dismissal reason, and the identity of who dismissed it
- **Business Rules**:
  - Only the job requisition owner or an organization admin can dismiss critical-severity findings
  - Dismissed entries remain in the audit log permanently for compliance; they are not deleted

### FR-006: Report Export

- **Description**: HR Admins can export DEI compliance reports covering a configurable date range. The report includes all bias audit entries, pipeline pass-through rates, panel diversity scores, and resolution status. Available in CSV and PDF format.
- **Acceptance Criteria**:
  - [ ] Given an HR Admin selects a date range and clicks "Export CSV", when the export completes, then a CSV file is generated with one row per bias audit entry, including the audit type, target, severity, resolution status, and creation date
  - [ ] Given an HR Admin selects a date range and clicks "Export PDF", when the export completes, then a PDF is generated with a formatted summary including charts and tables matching the dashboard view
  - [ ] Export completes within 15 seconds for date ranges spanning up to 12 months and up to 10,000 audit entries
- **Business Rules**:
  - Export respects organization-level data isolation
  - PDF generation runs asynchronously; the user is notified when the file is ready for download

## 7. Non-Functional Requirements

- **Performance**:
  - Job description language audit: < 3 seconds end-to-end (from save to results shown in the editor)
  - Screening-criteria fairness analysis: < 2 seconds
  - Pipeline adverse-impact analysis: < 10 seconds (asynchronous, non-blocking)
  - DEI dashboard initial load: < 2 seconds for organizations with up to 500 active requisitions
  - Report export: < 15 seconds for up to 10,000 audit entries
- **Security**:
  - Demographic data (where collected) is classified as PII and encrypted at rest and in transit
  - Bias audit entries are immutable once created; only the resolution status and dismissal reason can be updated
  - Access to the DEI dashboard is restricted to organization admins, enforced at both the API and UI layers
  - All bias-detection features require authentication with valid organization context
- **Scalability**:
  - The adverse-impact analysis job must handle organizations with up to 50,000 candidate applications across all active requisitions
  - The bias audit log is expected to grow at approximately 5-10 entries per job requisition; plan for 500,000 rows per organization per year at enterprise scale
  - Language audit requests are rate-limited to 10 per minute per user to prevent abuse of the LLM API
- **Accessibility**:
  - WCAG 2.1 AA compliance for all dashboard and inline-audit UI components
  - Bias-audit warnings in the job description editor must be perceivable by screen readers (ARIA live regions for dynamic content)
  - Color is not the sole indicator for severity levels; icons and text labels must accompany color coding

## 8. UI/UX Considerations

### Job Description Editor (Recruiter View)
- Bias warnings appear as inline underlines beneath flagged text (red for critical, amber for warning)
- Hovering over an underlined phrase opens a tooltip with: the detected issue category, an explanation, and one or more suggested alternatives
- A sidebar panel lists all current bias findings for the requisition, with "Accept" and "Dismiss" action buttons
- A bias-score badge (e.g., "Inclusivity Score: 82/100") is displayed at the top of the editor, updating in real time as suggestions are accepted

### Job Requirements Configuration (Recruiter View)
- Each screening requirement row shows a small warning icon if a bias finding exists for that requirement
- Clicking the warning icon expands an inline detail with the specific fairness concern and recommendation

### DEI Compliance Dashboard (HR Admin View)
- Top-level summary cards: total open warnings, total open critical findings, requisitions with unresolved audits, overall inclusivity trend (sparkline)
- Main panel: filterable table of job requisitions with columns for title, department, status, open bias findings count, and last audit date
- Drill-down view per requisition: pipeline funnel chart (stage-by-stage candidate counts), adverse-impact indicators per stage transition, panel diversity score per interview round
- Alerts feed: reverse-chronological list of bias alert notifications with deep links to the relevant audit entry or job requisition
- Export controls: date range picker, format selector (CSV/PDF), and download button

### User Flow: Recruiter Drafts Job Description
1. Recruiter creates a new job requisition and enters a description
2. On save (autosave or manual), the system triggers the language audit (FR-001)
3. Within 3 seconds, flagged phrases are underlined in the editor and the sidebar populates with findings
4. Recruiter reviews each finding, accepts suggestions (text is replaced inline) or dismisses with a reason
5. Inclusivity score updates in real time
6. If critical findings remain unresolved, the "Publish" button shows a warning state; clicking it displays a confirmation modal requiring explicit acknowledgment
7. On publish, the job requisition is marked as open and becomes publicly available

## 9. Dependencies

- **Candidate demographic data collection**: Adverse-impact analysis (FR-003) requires demographic data. This feature gracefully degrades without it, but full functionality depends on a separate consent-based demographic data collection feature. Until that feature ships, pipeline analysis can only detect anomalies in pass-through rates without demographic attribution.
- **AI Screening Engine (P0/P2)**: The bias checker component within the Screening Engine must publish events that this feature consumes for post-screening bias validation.
- **Pipeline / Stage Management (P0)**: Stage transitions are the data source for adverse-impact analysis. The existing stage-change event must be extended to also record stage transition history.
- **Notification Module (P0)**: Required for bias alert delivery.
- **External LLM API**: Language audit (FR-001) relies on an external LLM API for semantic analysis. Requires API key management and cost monitoring.
- **Organization-level settings**: The bias detection feature requires configurable thresholds (experience year limits, adverse-impact thresholds, sample size minimums) stored at the organization level.

## 10. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| False positives in language audit frustrate Recruiters and cause alert fatigue | Med | High | Implement confidence scores in findings; only surface findings above a configurable confidence threshold (default 0.75). Allow Recruiters to dismiss with one click and learn from dismissal patterns to improve the model. |
| Demographic data unavailable due to legal restrictions or feature dependency | High | High | Design adverse-impact analysis to degrade gracefully: when demographic data is absent, the feature monitors aggregate pass-through rate anomalies and flags statistical outliers without demographic attribution. Clearly communicate limitations in the UI. |
| LLM API latency causes language audit to exceed 3-second SLA | Med | Med | Implement a two-tier approach: fast dictionary/regex-based scan returns results instantly, followed by an async LLM-powered deep analysis that updates findings within 5 seconds. Cache LLM results for identical text blocks. |
| Regulatory variation across jurisdictions (e.g., some US states prohibit collecting certain demographic data) | High | Med | Make demographic data collection and adverse-impact analysis opt-in per jurisdiction. Store jurisdiction configuration at the organization level. Provide pre-configured templates for common regulatory frameworks (EEOC, EU, UK). |
| Bias in the bias detector itself (model reflects training data biases) | High | Low | Use multiple detection approaches (LLM + curated word lists + statistical tests) for cross-validation. Publish the word lists and detection criteria for customer review. Conduct quarterly third-party audits of detection accuracy and false-positive rates. |
| High LLM API costs at scale (many requisitions, frequent saves) | Med | Med | Rate-limit language audits to 10 per minute per user. Debounce autosave-triggered audits (5-second minimum interval). Cache identical text analysis results. Monitor cost per organization and alert on anomalies. |

## 11. Release Plan

- **Phase 1 (MVP -- 8 weeks)**:
  - FR-001: Job description language audit with inline UI warnings and suggestion acceptance
  - FR-005: Basic resolution workflow (accept/dismiss)
  - Bias audit log creation and storage
  - Dictionary/regex-based fast scan (no LLM dependency for Phase 1)
  - Recruiter-facing inline bias warnings on the job description editor

- **Phase 2 (Enhancement -- 6 weeks post-Phase 1)**:
  - FR-001 upgrade: LLM-powered deep analysis for nuanced language detection
  - FR-002: Screening criteria fairness analysis
  - FR-004: DEI compliance dashboard for HR Admins (summary cards, per-requisition funnel view)
  - FR-006: CSV export
  - Audit trail for application stage transitions
  - FR-003: Pipeline adverse-impact analysis (aggregate anomaly detection, without demographic attribution)

- **Phase 3 (Scale -- 8 weeks post-Phase 2)**:
  - FR-003 upgrade: Full adverse-impact analysis with demographic data (dependent on demographic data collection feature)
  - FR-004 upgrade: Interview panel diversity scoring
  - FR-006 upgrade: PDF export with charts
  - Organization-level threshold configuration UI (currently settings-only)
  - Expanding bias audit scope to include scorecard free-text content
  - Quarterly model accuracy reporting and third-party audit integration

## 12. Open Questions

- [ ] What demographic categories should the system support for adverse-impact analysis, and how do we handle jurisdictional variation (e.g., US EEOC categories vs. EU categories)?
- [ ] Should Recruiters be hard-blocked from publishing a job requisition with unresolved critical findings, or should the default be a soft warning with admin override? (Current proposal: configurable at the organization level, default to soft block with acknowledgment.)
- [ ] What is the acceptable false-positive rate for language audit before Recruiter trust erodes? Should we expose a per-organization sensitivity slider?
- [ ] How should the system handle job requisitions created before the feature launches -- retroactive audit or only new requisitions?
- [ ] What is the minimum interview panel size for meaningful diversity scoring, and what dimensions should panel diversity be measured on (role seniority, department, tenure)?
- [ ] Should adverse-impact alerts be sent only to HR Admins, or also to the job requisition owner and assigned hiring manager?
