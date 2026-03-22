# PRD: AI-Powered Candidate Screening & Ranking

## 1. Overview

AI-Powered Candidate Screening & Ranking is the core differentiating feature of the LTI platform. When candidates apply to a job requisition, the system automatically parses their resumes, extracts structured data, semantically matches them against the job's requirements, and produces a ranked shortlist with explainable scores. This replaces the manual resume-review bottleneck that consumes 60%+ of recruiter time today.

The feature spans the full screening pipeline: resume parsing, semantic matching, weighted scoring, bias checking, explanation generation, and ranked-list presentation. It is the first P0 AI capability and the foundation upon which later features (predictive analytics, automated workflow triggers, DEI auditing) are built.

---

## 2. Problem Statement

- **What pain point does this solve?** Recruiters manually review every resume against job requirements -- a repetitive, error-prone, and time-intensive task. For a requisition that receives 200 applications, a recruiter spends 15-30 hours on initial screening alone. Screening quality also degrades with volume (fatigue bias, inconsistency).
- **Who is affected?** Recruiters (primary), Hiring Managers (secondary -- they receive low-quality shortlists or wait too long for them), and Candidates (tertiary -- delayed response times hurt employer brand).
- **What happens today without this feature?** Recruiters open each resume individually, skim for keyword matches, and make subjective pass/fail decisions. There is no scoring consistency across candidates, no audit trail for screening decisions, and no mechanism to detect if screening criteria inadvertently disadvantage certain groups. Hiring managers receive shortlists days or weeks after applications arrive, with no visibility into why candidates were included or excluded.

---

## 3. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Reduce recruiter screening time | Average hours from application receipt to shortlist delivery per requisition | < 2 hours (down from 15-30 hours manual) |
| Improve screening throughput | Number of applications scored per minute per requisition | >= 50 applications/minute |
| Increase shortlist quality | Percentage of AI-shortlisted candidates who advance past the first interview stage | >= 70% |
| Ensure score explainability | Percentage of users who rate AI explanations as "clear" or "very clear" (in-app survey) | >= 80% |
| Maintain fairness | Adverse-impact ratio (selection rate of any protected group / selection rate of majority group) | >= 0.80 (four-fifths rule) |
| Drive recruiter adoption | Percentage of open requisitions with AI screening enabled | >= 90% within 60 days of launch |

---

## 4. Scope

### In Scope
- Automatic resume parsing and structured data extraction
- Semantic matching of parsed candidate data against job requirements
- Weighted scoring engine that respects job requirement priority (must-have vs. nice-to-have) and weight
- Explainable score generation storing the candidate's AI score (0–100) and a structured explanation
- Ranked candidate list UI for Recruiters and Hiring Managers, sortable and filterable by score, dimension, and requirement match
- Recruiter ability to adjust requirement weights and trigger re-scoring
- Knockout criteria: automatic rejection of candidates who fail to meet any must-have job requirement
- Bias check on score distribution before results are finalized
- Real-time notifications to Recruiter and Hiring Manager when screening completes
- Batch screening on first enable (score all existing applications for a job requisition) and incremental screening as new applications arrive

### Out of Scope
- **Culture-fit scoring** -- deferred to Phase 2; requires additional data sources (cover letters, public profiles) and ethical review
- **Automated stage advancement** -- candidates are scored and ranked but not automatically advanced to the next pipeline stage; this belongs to the Workflow Automation feature (P2)
- **Interview-stage AI** (AI interview summaries, scorecard analysis) -- separate feature
- **Candidate-facing score visibility** -- candidates do not see their AI scores; recruiter/hiring-manager only
- **Training custom models per organization** -- Phase 1 uses shared models; per-org fine-tuning is Phase 3
- **DEI dashboard and adverse-impact reporting** -- the bias checker flags issues inline, but the full DEI analytics dashboard is a separate PRD

---

## 5. User Stories

| ID | As a... | I want to... | So that... | Priority |
|---|---|---|---|---|
| US-001 | Recruiter | see a ranked list of candidates for a job requisition, sorted by AI score | I can focus my time on the most qualified candidates first | Must have |
| US-002 | Recruiter | view a human-readable explanation of why each candidate received their score | I can trust the AI's recommendation and justify my shortlist to the hiring manager | Must have |
| US-003 | Recruiter | adjust the weights on job requirements and re-score all candidates | I can tune the screening criteria as I learn what the hiring manager actually values | Must have |
| US-004 | Recruiter | set knockout criteria on must-have requirements so candidates who don't meet them are auto-rejected | I don't waste time reviewing clearly unqualified candidates | Must have |
| US-005 | Recruiter | manually override the AI score for a specific candidate | I can account for context the AI may have missed (e.g., internal referral, known entity) | Must have |
| US-006 | Hiring Manager | view the ranked candidate list and score explanations for my requisitions | I have visibility into the pipeline and can provide early input on candidate quality | Must have |
| US-007 | Hiring Manager | filter the ranked list by specific requirement categories (skill, experience, education) | I can quickly find candidates who excel in the dimensions I care about most | Should have |
| US-008 | Recruiter | receive a notification when AI screening is complete for a new batch of applications | I know when the shortlist is ready for review without polling the system | Must have |
| US-009 | Recruiter | see which candidates were auto-rejected by knockout criteria and the specific reason | I can audit knockout decisions and rescue false negatives | Should have |
| US-010 | Recruiter | be alerted if the AI bias checker detects a problematic score distribution | I can investigate and adjust criteria before the bias affects outcomes | Must have |
| US-011 | Recruiter | trigger a re-screen of all candidates for a requisition after modifying job requirements | the scores reflect the latest requirements without losing previous score history | Should have |

---

## 6. Functional Requirements

### FR-001: Resume Parsing & Structured Data Extraction

- **Description**: When a candidate applies to a job requisition, the system retrieves their resume, extracts structured data, and stores the result for use in screening.
- **Acceptance Criteria**:
  - [ ] Given a PDF or DOCX resume, when the screening pipeline is triggered, then the system extracts skills, work experience (title, company, dates, description), education (degree, field, institution, graduation year), certifications, and contact info.
  - [ ] Given a resume that cannot be parsed (corrupt file, image-only PDF without OCR), when parsing fails, then the system leaves the candidate's AI score blank, logs the error, and notifies the Recruiter that manual review is needed.
  - [ ] Given a candidate who has already had their resume parsed for a previous application, when a new application is submitted with the same resume file, then the system reuses the previously parsed resume data without re-parsing.
- **Business Rules**:
  - Supported formats: PDF, DOCX, DOC, RTF, TXT.
  - Maximum resume file size: 10 MB.
  - Resume parsing must complete within 30 seconds per resume.

### FR-002: Semantic Matching Against Job Requirements

- **Description**: For each application, the system compares the candidate's structured resume data against all job requirements for the requisition. Matching uses semantic similarity (embedding-based), not keyword matching.
- **Acceptance Criteria**:
  - [ ] Given a job requirement for the "React" skill, when matching against a candidate whose resume includes "React.js", then the system identifies this as a strong match (similarity >= 0.90).
  - [ ] Given a job requirement for 5 years of relevant experience, when matching against a candidate with 3 years of relevant experience, then the system scores this requirement proportionally (3/5 = 60%) rather than as a binary pass/fail.
  - [ ] Given a job requirement for a "Bachelor's in Computer Science", when matching against a candidate with a "B.S. in Software Engineering", then the system recognizes this as a close match (similarity >= 0.80).
- **Business Rules**:
  - Semantic embeddings are generated via the External LLM API (OpenAI/Anthropic) and cached for reuse.
  - Each requirement produces a dimension score from 0 to 100.
  - Experience comparisons use proportional scoring: score = min(candidate_years / required_years, 1.0) × 100.

### FR-003: Weighted Score Computation

- **Description**: The system computes a composite AI score (0–100) by aggregating dimension scores from FR-002, weighted by each requirement's weight and priority.
- **Acceptance Criteria**:
  - [ ] Given a job requisition with three requirements (weights 0.50, 0.30, 0.20), when scoring a candidate, then ai_score = (dim1 × 0.50) + (dim2 × 0.30) + (dim3 × 0.20).
  - [ ] Given a must-have job requirement, when a candidate scores below 20/100 on that requirement, then the candidate is auto-rejected with a reason indicating which must-have requirement was not met.
  - [ ] Given all requirement weights for a job requisition sum to less than 1.00, when computing scores, then the system normalizes weights to sum to 1.00 before aggregation.
- **Business Rules**:
  - Knockout threshold for must-have requirements: score < 20/100 on any single must-have dimension.
  - Nice-to-have requirements contribute to the score but never trigger knockout.
  - If a job requisition has zero requirements, screening is skipped and the recruiter is notified.

### FR-004: Explainable Score Generation

- **Description**: For each scored application, the system generates a structured, human-readable explanation and stores it alongside the score.
- **Acceptance Criteria**:
  - [ ] Given a scored application, when the explanation is generated, then it contains an overall score, a per-requirement breakdown (requirement name, category, candidate evidence, score, weight), knockout flags with reasons, and a generation timestamp.
  - [ ] Given a candidate who scored 87/100, when a recruiter views the explanation, then they see a natural-language summary such as: "Strong match on 4/5 required skills (+35), 7 years of relevant experience exceeds 5-year minimum (+28), Master's in CS meets education requirement (+12), AWS certification bonus (+12)."
  - [ ] Given a candidate who was auto-rejected, when the explanation is viewed, then it clearly states which must-have requirement caused the rejection and the candidate's score on that dimension.
- **Business Rules**:
  - Explanations must never reference protected characteristics (age, gender, ethnicity, disability).
  - Each dimension explanation must cite specific evidence from the candidate's resume (e.g., "Candidate lists 'React.js' with 4 years experience").

### FR-005: Ranked Candidate List UI

- **Description**: Provide a ranked candidate list view within the job requisition detail page, accessible to Recruiters and Hiring Managers.
- **Acceptance Criteria**:
  - [ ] Given a job requisition with 150 scored applications, when the Recruiter opens the screening tab, then candidates are displayed in descending AI score order with pagination (25 per page), and the page loads within 500ms.
  - [ ] Given the ranked list, when a Recruiter clicks on a candidate row, then a side panel shows the full score explanation with per-requirement breakdown.
  - [ ] Given the ranked list, when a Hiring Manager views the list, then they see the same scores and explanations as the Recruiter but cannot modify weights or override scores.
  - [ ] Given the ranked list, when a Recruiter applies a filter by requirement category (e.g., "skill"), then candidates are re-sorted by their score on that dimension only.
  - [ ] Given the ranked list, when a Recruiter selects multiple candidates and clicks "Advance to next stage", then each selected candidate is advanced to the next pipeline stage.
- **Business Rules**:
  - The list is scoped to the user's organization — users can only see candidates in their own organization.
  - Hiring Managers can only see requisitions they are assigned to.

### FR-006: Weight Adjustment & Re-Scoring

- **Description**: Recruiters can modify requirement weights for a job requisition and trigger a re-scoring of all active applications.
- **Acceptance Criteria**:
  - [ ] Given a Recruiter updates a requirement's weight from 0.30 to 0.50, when they click "Re-score", then all active applications for that job requisition are re-scored asynchronously.
  - [ ] Given re-scoring is triggered, when it completes, then the Recruiter is notified that re-scoring is complete and the new top-ranked candidate is indicated.
  - [ ] Given re-scoring is triggered, when previous scores exist, then the system preserves the previous scores in a score history log before overwriting.
- **Business Rules**:
  - Only Recruiters and Admins can modify requirement weights.
  - Re-scoring is processed asynchronously. The UI shows a "Scoring in progress" indicator until processing completes.
  - Maximum one re-scoring job per requisition at a time; subsequent requests are queued.

### FR-007: Manual Score Override

- **Description**: Recruiters can manually override the AI score for a specific candidate, providing a reason.
- **Acceptance Criteria**:
  - [ ] Given a Recruiter overrides a candidate's score from 45 to 80, when they submit the override with a reason, then the candidate's score is updated to 80, and the override is recorded with the reason, the original AI score, and who made the change and when.
  - [ ] Given a score has been overridden, when the ranked list is displayed, then the candidate row shows a visual indicator (badge) that the score was manually overridden.
  - [ ] Given a Hiring Manager views an overridden score, then they can see the override reason and the original AI score.
- **Business Rules**:
  - Override scores must be between 0 and 100.
  - Overridden applications are excluded from bias-check distribution analysis (since the score is human-assigned).

### FR-008: Bias Check on Score Distribution

- **Description**: After scoring all candidates for a job requisition, the system runs an adverse-impact analysis on the score distribution and logs findings to the bias audit log.
- **Acceptance Criteria**:
  - [ ] Given scoring is complete for a batch of applications, when the bias checker runs, then it records a bias audit entry for the requisition containing the statistical analysis.
  - [ ] Given the adverse-impact ratio for any identifiable group falls below 0.80, when the bias checker completes, then a warning-level bias alert is created for the Recruiter.
  - [ ] Given no demographic data is available for candidates (i.e., DEI monitoring is not enabled for the organization), when the bias checker runs, then it skips demographic analysis and only validates that score distribution is not anomalously clustered (standard deviation check).
- **Business Rules**:
  - Bias checking is mandatory and cannot be disabled.
  - Demographic data used for bias analysis is never exposed to the Recruiter or Hiring Manager -- only aggregate statistical findings are visible.
  - Bias audit records are immutable (append-only) for regulatory compliance.

---

## 7. Non-Functional Requirements

- **Performance**:
  - Resume parsing: <= 30 seconds per resume (P95).
  - Scoring pipeline (parse + match + score) for a single application: <= 45 seconds (P95).
  - Batch screening of 200 applications for one requisition: <= 15 minutes (P95).
  - Ranked list loads in < 500ms (P95) for up to 1,000 applications per requisition.
  - Re-scoring 200 applications: <= 10 minutes.

- **Security**:
  - All AI API calls are authenticated per organization; no cross-tenant data leakage.
  - Resume files are accessed via time-limited secure URLs.
  - Score explanations must never contain raw PII beyond what is already in the candidate profile (no SSN, date of birth, etc.).
  - All LLM API calls must use data-processing agreements (DPA) compliant endpoints; no candidate data used for model training.
  - All data access is scoped to the user's organization.

- **Scalability**:
  - Support concurrent screening for up to 500 active job requisitions per organization.
  - Handle burst of 1,000 new applications in a 5-minute window (e.g., after a popular job board posting) without degradation.
  - The AI service auto-scales horizontally to handle burst load.

- **Accessibility**:
  - WCAG 2.1 AA compliance for all screening UI components.
  - Score explanations available as structured text (not only visual charts) for screen readers.
  - Keyboard navigation support for the ranked list, filters, and candidate detail panel.

---

## 8. UI/UX Considerations

### Key Screens

1. **Screening Tab (within JobRequisition detail page)**
   - Default view: ranked candidate list in a table with columns: Rank, Candidate Name, AI Score (progress bar + number), Top Matched Skills (tag chips), Source, Applied Date, Actions (Advance / Reject / View).
   - Score column is color-coded: green (>= 75), yellow (50-74), red (< 50).
   - Batch actions toolbar: select multiple candidates and "Advance to [next stage name]" or "Reject".
   - "Screening in progress" banner with progress percentage when async scoring is running.

2. **Score Explanation Panel (slide-over from candidate row)**
   - Summary sentence at the top (natural language).
   - Breakdown table: one row per job requirement, showing requirement name, category, candidate evidence, dimension score (bar chart), and weight.
   - Knockout flags highlighted in red with specific reason.
   - Override section: current score, override input, reason text field, submit button. Visible only to Recruiters.
   - Score history accordion (if re-scored or overridden).

3. **Weight Configuration Modal (accessible from Screening Tab header)**
   - List of all job requirements for the requisition.
   - Slider or numeric input for each weight (0.00 - 1.00).
   - Toggle for priority (must-have / nice-to-have).
   - Knockout threshold display.
   - "Save & Re-score" button with confirmation dialog.

4. **Bias Alert Banner**
   - Inline alert within the Screening Tab when a warning or critical bias finding exists for this requisition.
   - Links to a detail view showing aggregate findings (no individual demographics exposed).

### User Flow

1. Recruiter opens a job requisition that has received applications.
2. System shows "Screening in progress" if scoring is still running, or the ranked list if complete.
3. Recruiter reviews the top candidates, clicks to expand explanations.
4. Optionally adjusts weights and triggers re-scoring.
5. Selects top candidates and advances them to the next pipeline stage.
6. If a bias alert appears, recruiter reviews findings and adjusts requirements.

---

## 9. Dependencies

| Dependency | Type | Status | Notes |
|---|---|---|---|
| Resume Parsing (Application Intake, P0) | Internal feature | Available | Applications must exist with a resume file attached |
| Job Requisition Management (P0) | Internal feature | Available | Job requisitions and their requirements must exist |
| Pipeline/Stage Management (P0) | Internal feature | Available | A screening stage must be defined in the pipeline |
| User Roles & Permissions (P0) | Internal feature | Available | RBAC for Recruiter vs. Hiring Manager access |
| External LLM API (OpenAI / Anthropic) | External service | Active | DPA in place; production API keys provisioned |

---

## 10. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| LLM API rate limits or outages cause screening delays | High | Medium | Implement retry with exponential backoff (3 retries, max 60s). Cache embeddings aggressively. Maintain a fallback keyword-matching scorer that produces approximate scores if LLM is unavailable for > 5 minutes. |
| AI scores perceived as unfair or biased by recruiters | High | Medium | Mandatory bias checker on every scoring run. Transparent explanations citing specific evidence. Score override capability. Bias audit log for compliance. |
| Resume parsing fails on non-standard formats (image PDFs, portfolios) | Medium | High | OCR fallback for image-based PDFs. Graceful degradation: unparseable resumes flagged for manual review, not silently dropped. Track parse failure rate as operational metric. |
| LLM costs exceed budget at scale | Medium | Medium | Batch embedding requests to reduce API calls. Cache parsed/embedded data per candidate (reuse across applications). Set per-organization monthly LLM cost cap with alerting at 80% threshold. |
| Recruiters distrust AI scores and ignore them | High | Low | Invest in explanation quality (US-002). Provide override mechanism (US-005). Run internal A/B test comparing AI shortlist vs. recruiter manual shortlist to demonstrate accuracy. |
| Candidate data sent to LLM violates privacy regulations | High | Low | Use DPA-compliant LLM endpoints only. Strip PII (name, email, phone) before sending to LLM -- only send skills, experience, education. Log all LLM API calls for audit. Organization-level opt-in for AI screening. |
| Re-scoring storms: recruiter adjusts weights repeatedly, flooding the queue | Low | Medium | Debounce re-score requests: minimum 2-minute cooldown per requisition. Maximum one active scoring job per requisition; subsequent requests wait in queue. |

---

## 11. Release Plan

### Phase 1 -- MVP (Weeks 1-6)
- Resume parsing for PDF and DOCX formats.
- Semantic matching against job requirements (skill and experience categories only).
- Weighted score computation with must-have knockout.
- Explainable score generation and storage.
- Ranked candidate list UI with sort, pagination, and score expansion panel.
- Asynchronous processing with real-time screening completion notifications.
- Basic bias check (score distribution standard deviation; no demographic analysis yet).

### Phase 2 -- Enhancement (Weeks 7-10)
- Education and certification category scoring.
- Weight adjustment UI and re-scoring workflow.
- Manual score override with audit trail.
- Bias checker with four-fifths rule analysis (requires DEI data collection feature).
- Candidate filter by dimension scores.
- Score history tracking across re-scores and overrides.
- Parse support for DOC, RTF, TXT formats and OCR fallback for image PDFs.

### Phase 3 -- Scale (Weeks 11-16)
- Culture-fit signal scoring (opt-in, with ethical review).
- Per-organization model fine-tuning using historical hiring outcomes.
- Automated workflow triggers based on score thresholds (feed into Workflow Automation feature).
- Comparative analytics: AI score vs. actual hire outcome correlation dashboard.
- Multi-language resume parsing (Spanish, French, German, Portuguese).

---

## 12. Open Questions

- [ ] What is the knockout threshold for must-have requirements? Current proposal is 20/100 per dimension -- should this be configurable per organization or per requisition?
- [ ] Should Hiring Managers be able to adjust weights, or is this strictly a Recruiter capability? Current spec restricts to Recruiter/Admin.
- [ ] How do we handle candidates who apply to multiple requisitions within the same organization? Should parsed resume data be shared across applications (current approach) or re-parsed each time?
- [ ] What is the acceptable monthly LLM API cost per organization for screening? This determines caching strategy aggressiveness and whether we batch or stream embedding requests.
- [ ] Should score override require approval from a second Recruiter or Admin, or is a single Recruiter sufficient?
- [ ] What is the minimum number of applications required before the bias checker can produce statistically meaningful results? Proposed: 30 applications minimum.
- [ ] Do we need to support screening for requisitions imported from external ATS during migration, where job requirements may not exist?
