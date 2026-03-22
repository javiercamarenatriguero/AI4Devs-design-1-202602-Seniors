# PRD: Real-Time Collaborative Candidate Evaluation

## 1. Overview

Real-Time Collaborative Candidate Evaluation enables recruiters, hiring managers, and interviewers to submit, view, and discuss structured interview feedback in real time within the LTI platform. After an interview is conducted, the interviewer submits a structured scorecard with per-criterion ratings, and the system instantly broadcasts this feedback to all stakeholders. The hiring team discusses candidates through threaded comments, views aggregated evaluation summaries, and reaches a collaborative hire/no-hire decision without leaving the platform.

This feature is a core differentiator for LTI, delivering on the "Figma for hiring" promise described in the product vision. It directly addresses the hiring-manager disconnect pain point by replacing fragmented email/Slack-based feedback loops with an integrated, real-time collaboration workspace anchored to structured data.

**Priority:** P1 (post-launch, builds on P0 pipeline and P1 scorecard infrastructure)

## 2. Problem Statement

- **What pain point does this solve?** Hiring teams today collect interview feedback through disconnected channels: email threads, Slack messages, shared Google Docs, or delayed ATS form submissions. This results in lost feedback, evaluation bias (interviewers seeing others' scores before submitting their own), slow decision cycles, and an inability to trace how decisions were made.
- **Who is affected?**
  - **Interviewers** waste time context-switching between interview notes and the feedback system, and often delay submitting feedback for hours or days.
  - **Hiring Managers** lack real-time visibility into where evaluations stand and must chase interviewers for feedback.
  - **Recruiters** cannot move candidates through the pipeline efficiently because they are waiting on feedback and consensus.
- **What happens today without this feature?** In a typical ATS, feedback is submitted asynchronously with no real-time visibility. Hiring managers email interviewers to follow up. Discussions happen outside the system of record, making it impossible to audit decision rationale. Average time from last interview to hiring decision is 5-7 business days for mid-market companies.

## 3. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| Accelerate post-interview decision-making | Median time from last interview completion to hire/reject decision | Reduce from 5 days to 2 days within 90 days of launch |
| Increase scorecard completion rate | % of interview panel assignments with a submitted scorecard within 48 hours of interview completion | >= 95% |
| Improve collaboration engagement | Average number of discussion comments per candidate application during interview stages | >= 3 comments per application |
| Reduce feedback bias from anchoring | % of scorecard submissions that occur before the interviewer views other scorecards (blind submission rate) | >= 90% |
| Increase hiring manager satisfaction | Hiring Manager NPS for evaluation workflow (measured via in-app survey) | >= 50 NPS |
| Real-time delivery reliability | % of real-time notifications delivered within 500ms of the triggering event | >= 99.5% |

## 4. Scope

### In Scope

- Real-time scorecard submission and broadcast
- Blind evaluation mode: interviewers cannot see other scorecards until they submit their own
- Aggregated evaluation summary view showing all scorecard ratings across interview panel members for a given candidate application
- Threaded discussion comments on candidate applications
- Real-time notifications when feedback is submitted, with persistent storage for offline users
- Hire/no-hire recommendation workflow for hiring managers
- Scorecard reminder notifications when an interviewer has not submitted feedback within a configurable threshold after interview completion
- Mobile-responsive evaluation interface for on-the-go feedback submission
- Multi-tenancy enforcement: all data scoped to the user's organization

### Out of Scope

- **Interview scheduling and calendar integration** (covered by a separate P1 feature; this PRD assumes interviews are already scheduled)
- **AI-generated interview summaries** from video recordings (P2 feature)
- **Scorecard template builder** (assumes scorecard criteria are pre-configured per job requisition or pipeline stage; template management is a separate PRD)
- **Candidate-facing feedback** (feedback is internal-only; candidate communication is handled by the notification module)
- **Offline mode** (requires network connectivity for real-time features)
- **Custom evaluation rubrics with branching logic** (P2 complexity; V1 uses flat criterion lists)

## 5. User Stories

| ID | As a... | I want to... | So that... | Priority |
|---|---|---|---|---|
| US-001 | Interviewer | Submit a structured scorecard immediately after an interview from any device | My feedback is captured while the conversation is fresh and I do not need to context-switch later | Must have |
| US-002 | Interviewer | Rate each criterion on a 1-5 scale and add per-criterion notes | My evaluation is structured, specific, and comparable with other interviewers | Must have |
| US-003 | Interviewer | Submit my scorecard without seeing other interviewers' evaluations | I provide unbiased, independent feedback without anchoring to others' opinions | Must have |
| US-004 | Hiring Manager | Receive a real-time notification when any interviewer submits a scorecard | I can review feedback as it arrives and do not need to poll the system | Must have |
| US-005 | Hiring Manager | View an aggregated evaluation summary comparing all interviewers' ratings side-by-side | I can quickly identify consensus and disagreement across the panel | Must have |
| US-006 | Hiring Manager | Add threaded comments on a candidate's evaluation to discuss specific feedback points | I can have a structured discussion with the recruiter and panel without using email | Must have |
| US-007 | Hiring Manager | Submit a hire/no-hire recommendation with written rationale | The recruiting team has a clear decision record for audit and compliance | Must have |
| US-008 | Recruiter | View a dashboard of all pending evaluations showing which interviewers have and have not submitted scorecards | I can follow up with delinquent interviewers and keep the pipeline moving | Must have |
| US-009 | Recruiter | See the aggregated scores and recommendation to advance or reject a candidate | I can take action on the pipeline without waiting for a separate meeting | Must have |
| US-010 | Recruiter | Mark comments as private (visible only to the recruiting team) | I can have internal discussions that are not visible to interviewers | Should have |
| US-011 | Interviewer | Receive an automated reminder if I have not submitted my scorecard within 24 hours of the interview | I do not forget to submit feedback, and the hiring process is not delayed | Should have |
| US-012 | Hiring Manager | Filter and sort the aggregated evaluation by criterion or by interviewer | I can drill into specific competency areas or individual assessments | Should have |
| US-013 | Recruiter | Export the complete evaluation record (all scorecards, comments, and recommendation) as a PDF | I have a portable audit trail for compliance and record-keeping | Could have |

## 6. Functional Requirements

### FR-001: Scorecard Submission

- **Description**: An interviewer who is part of the interview panel for a completed interview can submit a scorecard with an overall rating (strong_yes / yes / neutral / no / strong_no), a free-text recommendation, and one or more criteria entries each with a criterion name, a rating (1-5), and notes.
- **Acceptance Criteria**:
  - [ ] Given an interviewer is assigned to the interview panel for a completed interview, when they navigate to the candidate evaluation page, then they see a scorecard form pre-populated with the criteria configured for that interview's pipeline stage
  - [ ] Given the interviewer fills out all required fields (overall rating and at least one criterion rating), when they click Submit, then the scorecard is saved with a submission timestamp
  - [ ] Given the interviewer has already submitted a scorecard for this interview, when they navigate to the evaluation page, then they see their submitted scorecard in read-only mode (no re-submission allowed)
  - [ ] Given the interviewer submits a scorecard, then the system verifies the interviewer belongs to the same organization as the job requisition
- **Business Rules**:
  - Each interview panel member may submit exactly one scorecard per interview
  - Scorecards cannot be edited after submission to preserve evaluation integrity
  - Criterion ratings must be integers between 1 and 5 inclusive
  - The overall rating is required; the free-text recommendation is optional but encouraged

### FR-002: Blind Evaluation Mode

- **Description**: Until an interviewer submits their own scorecard for a given interview, they cannot view any other scorecards for the same interview. After submission, all submitted scorecards become visible to them.
- **Acceptance Criteria**:
  - [ ] Given an interviewer has not submitted a scorecard for an interview, when they navigate to the candidate evaluation page, then they see only the scorecard form and no other interviewers' feedback
  - [ ] Given an interviewer has submitted a scorecard, when they navigate to the candidate evaluation page, then they see their own scorecard and all other submitted scorecards for that interview
  - [ ] Given an interviewer has not submitted a scorecard, when they attempt to view other interviewers' feedback, then the system shows only their own draft (if any) and indicates they cannot view others' feedback until they submit
- **Business Rules**:
  - Hiring Managers and Recruiters are exempt from blind mode: they can always view all submitted scorecards (they are consumers, not evaluators, in this context)
  - Blind mode applies only to users assigned to the interview panel for the specific interview
  - Blind mode is enabled by default and can be toggled at the organization level

### FR-003: Real-Time Feedback Broadcast

- **Description**: When a scorecard is submitted or a comment is created, the system broadcasts the event in real time to all relevant users. A notification is also stored for users who are offline.
- **Acceptance Criteria**:
  - [ ] Given a user has access to a candidate application and is actively viewing it, when an interviewer submits a scorecard for an interview linked to that application, then the user receives the update within 500ms containing the scorecard summary (interviewer name, overall rating, submission time)
  - [ ] Given a user is offline, when a scorecard is submitted, then a notification is stored for them to see when they return
  - [ ] Given a user is viewing the aggregated evaluation page, when a new scorecard is submitted, then the evaluation summary automatically updates without requiring a page refresh
  - [ ] Given a comment is created on a candidate application, when users are viewing the application, then they see the new comment appear in real time within 500ms
- **Business Rules**:
  - Events are broadcast only to users with access to the relevant application, determined by their role on the job requisition or interview panel membership
  - All real-time event channels are scoped per organization and application to prevent cross-tenant access

### FR-004: Aggregated Evaluation Summary

- **Description**: A read-only view that displays all submitted scorecards for a given candidate application across all interview rounds, organized by interviewer and criterion, with computed aggregate statistics.
- **Acceptance Criteria**:
  - [ ] Given a candidate application has multiple completed interviews each with submitted scorecards, when a hiring manager or recruiter views the evaluation summary, then they see a matrix with interviewers as columns and criterion names as rows, with each cell displaying the rating (1-5)
  - [ ] Given the evaluation summary is displayed, then the system computes and shows: (a) average rating per criterion across all interviewers, (b) average overall rating, (c) count of each overall rating value (e.g., 2 strong_yes, 1 yes, 1 neutral)
  - [ ] Given the evaluation summary is displayed, then each criterion's notes are accessible via a tooltip or expandable row
  - [ ] Given a hiring manager clicks on a specific interviewer's column, then the full scorecard detail is shown including the free-text recommendation
- **Business Rules**:
  - The summary includes all interview rounds for the application, grouped by pipeline stage name
  - Average ratings are rounded to one decimal place
  - Interviewers who have not yet submitted are shown as "Pending" in the matrix with no rating data

### FR-005: Threaded Comments

- **Description**: Users can post comments on a candidate application with optional threading. Comments support a private flag to restrict visibility.
- **Acceptance Criteria**:
  - [ ] Given a user with access to a candidate application, when they post a comment with non-empty content, then the comment is saved with the author, application reference, and creation timestamp
  - [ ] Given a user replies to an existing comment, when they submit the reply, then the reply is associated with the parent comment and displayed as a nested thread
  - [ ] Given a comment is marked as private, when an interviewer (who is not a Recruiter or Hiring Manager) views the comments, then the private comment is not shown
  - [ ] Given a comment thread exists, when displayed in the UI, then replies are indented under their parent and ordered by creation time ascending
- **Business Rules**:
  - Comments are immutable after creation (no edit or delete) to preserve audit integrity; a future phase may add soft-delete with audit trail
  - Private comments are visible only to Recruiters and Hiring Managers within the same organization
  - Maximum comment length: 5,000 characters
  - Threading depth is limited to 2 levels (parent and replies) to keep discussions focused

### FR-006: Hire/No-Hire Recommendation

- **Description**: The hiring manager can submit a final hire or no-hire recommendation with written rationale for a given candidate application. This recommendation is surfaced to the recruiter for pipeline action.
- **Acceptance Criteria**:
  - [ ] Given a hiring manager views the aggregated evaluation summary, when they click "Submit Recommendation", then a form appears with options "Hire" or "No-Hire" and a required free-text rationale field
  - [ ] Given the hiring manager submits a recommendation, then the recommendation and rationale are saved and the recruiter is notified
  - [ ] Given the hiring manager has submitted a recommendation, when the recruiter views the application, then the recommendation is displayed prominently at the top of the evaluation summary
  - [ ] Given a recommendation exists, when the recruiter advances or rejects the candidate, then the recommendation is preserved as part of the audit trail
- **Business Rules**:
  - Only Hiring Managers assigned to the job requisition can submit a recommendation
  - A hiring manager can submit only one recommendation per candidate application; subsequent attempts update the existing recommendation
  - The recommendation does not automatically change the application status; the recruiter must take explicit action

### FR-007: Scorecard Reminder Notifications

- **Description**: The system automatically sends reminder notifications to interviewers who have not submitted a scorecard within a configurable time threshold after the interview is marked complete.
- **Acceptance Criteria**:
  - [ ] Given an interview is complete and an assigned interviewer has not submitted a scorecard, when 24 hours have elapsed since the interview ended, then the interviewer receives an in-app and email reminder
  - [ ] Given the reminder threshold is configurable at the organization level (default: 24 hours), when the threshold is set to 12 hours, then reminders are sent 12 hours after interview completion
  - [ ] Given an interviewer submits their scorecard before the reminder threshold, then no reminder is sent
  - [ ] Given a reminder has been sent, when another 24 hours pass without submission, then a follow-up reminder is sent to both the interviewer and the recruiter assigned to the job requisition
- **Business Rules**:
  - Maximum of 3 reminders per interviewer per interview
  - Reminders are sent via both in-app notification and email
  - Escalation: after the second reminder, the recruiter is CC'd on subsequent reminders

## 7. Non-Functional Requirements

- **Performance**:
  - Scorecard submission must respond within 300ms at p95
  - The aggregated evaluation summary must load within 500ms at p95 for up to 20 interviewers per application
  - Real-time event delivery latency must be <= 500ms at p99
  - The comment list must load within 200ms at p95 for up to 100 comments per application

- **Security**:
  - All features require authentication; data access is scoped to the user's organization
  - All data access is isolated by organization to prevent cross-tenant access
  - Blind evaluation mode is enforced server-side, not just in the UI, to prevent circumvention
  - Private comment filtering is enforced server-side; private comments are never returned to unauthorized roles
  - All scorecard submissions and recommendation actions are logged in an audit trail with user identity, timestamp, and action

- **Scalability**:
  - The system must support 500 concurrent active users per organization on the evaluation feature
  - Scorecard and comment writes must handle 50 write operations per second per organization without degradation
  - Real-time event channels are scoped per application to prevent cross-tenant noise and limit fan-out

- **Accessibility**:
  - All evaluation interfaces must meet WCAG 2.1 AA compliance
  - Rating inputs (1-5 scale) must be operable via keyboard with clear focus indicators
  - Real-time updates must be announced to screen readers via ARIA live regions
  - Color is not the sole indicator of rating values; numeric labels and icons are always shown

## 8. UI/UX Considerations

### Key Screens

1. **Scorecard Submission Form** (Interviewer view)
   - Accessed from the candidate profile or via a direct link in the interview notification
   - Displays candidate name, role, interview type, and date at the top
   - Lists all evaluation criteria with 1-5 star/radio rating input and a notes text area per criterion
   - Overall rating selector (strong_yes to strong_no) with clear labels
   - Free-text recommendation field
   - Prominent "Submit" button with confirmation dialog
   - Mobile-optimized: single-column layout, large touch targets

2. **Aggregated Evaluation Summary** (Hiring Manager / Recruiter view)
   - Matrix/grid view: criteria on rows, interviewers on columns
   - Color-coded cells (green/yellow/red) with numeric rating overlay
   - "Pending" indicator for interviewers who have not submitted
   - Expandable rows to show per-criterion notes
   - Sidebar or inline panel for the recommendation submission (hiring manager) or pipeline action (recruiter)
   - Filter controls: by interview round (pipeline stage name), by criterion, by interviewer

3. **Discussion Thread** (All roles)
   - Displayed below or alongside the evaluation summary
   - Threaded comments with indentation for replies
   - Author avatar, name, and timestamp
   - "Private" badge on private comments (visible only to authorized roles)
   - Real-time: new comments animate in without page refresh
   - Inline reply button and text input

4. **Pending Evaluations Dashboard** (Recruiter view)
   - List of all candidate applications in interview stages with scorecard completion status
   - For each application: candidate name, job title, number of scorecards submitted vs. expected, days since last interview
   - Quick action: "Send Reminder" button per pending interviewer
   - Sortable by: days waiting, job requisition, completion percentage

### User Flow

1. Interviewer receives notification (in-app + email) that interview is complete.
2. Interviewer clicks link, lands on scorecard submission form.
3. Interviewer fills out criteria ratings, overall rating, and recommendation text.
4. Interviewer submits. System confirms with success message.
5. Hiring manager receives real-time notification.
6. Hiring manager opens evaluation summary, sees new scorecard appear.
7. Hiring manager reviews all scorecards, adds a comment for discussion.
8. Recruiter sees notification of comment, replies in thread.
9. After discussion, hiring manager submits hire/no-hire recommendation.
10. Recruiter receives recommendation notification, advances or rejects the candidate.

## 9. Dependencies

| Dependency | Type | Status | Notes |
|---|---|---|---|
| Interview Scheduling (P1) | Feature | In progress | Interview and interview panel records must be populated before evaluation can occur |
| Structured Scorecards (P1) | Feature | In progress | Scorecard criteria templates per pipeline stage must be configurable |
| Notification Module | Module | Available | Handles notification persistence and email dispatch |
| Pipeline Module | Module | Available | Manages application status transitions and pipeline stage movement |

## 10. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| Real-time connection drops cause missed updates | Medium | Medium | Implement reconnection with exponential backoff; on reconnect, fetch the current state via the evaluation summary; persist all events as notifications for offline users |
| Interviewers circumvent blind mode via direct API calls | High | Low | Enforce blind mode server-side (not just in the UI); return a clear error when attempting to access others' scorecards before own submission |
| High real-time fan-out for organizations with many concurrent evaluations | Medium | Low | Scope real-time channels per application rather than per organization; enforce connection limits per organization |
| Scorecard completion rate remains low despite reminders | High | Medium | Configurable reminder cadence; escalation to recruiter after 2nd reminder; surface pending-evaluations dashboard prominently; consider blocking pipeline advancement until minimum scorecard threshold met (Phase 2) |
| Race condition: two interviewers submit at nearly the same time and both see "no scorecards yet" | Low | Low | Use a uniqueness constraint on (interview, interviewer) to prevent duplicate submissions; optimistic concurrency on read |
| Comment threads become noisy and unstructured | Medium | Medium | Limit threading depth to 2 levels; private comment filtering so interviewers see only relevant discussion; Phase 2: add @mention and reaction features to reduce comment volume |

## 11. Release Plan

### Phase 1 (MVP) -- Target: 6 weeks after P1 dependencies are complete

- Scorecard submission form (FR-001) with blind evaluation mode (FR-002)
- Real-time broadcast of scorecard submissions (FR-003)
- Aggregated evaluation summary view (FR-004)
- Basic threaded comments on applications (FR-005)
- Hire/no-hire recommendation by hiring manager (FR-006)
- Persistent notifications for offline users
- Multi-tenancy enforcement on all endpoints

### Phase 2 (Enhancement) -- Target: 4 weeks after Phase 1

- Scorecard reminder notifications with configurable thresholds (FR-007)
- Pending evaluations dashboard for recruiters (US-008)
- Manual "Send Reminder" action for recruiters
- Private comments filtering (US-010)
- Evaluation summary export to PDF (US-013)
- @mention support in comments with targeted notifications
- Organization-level settings UI for blind mode and reminder configuration

### Phase 3 (Scale) -- Target: 8 weeks after Phase 2

- AI-powered evaluation insights: automatically flag consensus/disagreement patterns, highlight criteria with high variance, and suggest discussion points
- Evaluation analytics: average scorecard completion time, most common rejection criteria, interviewer calibration metrics (do some interviewers consistently rate higher/lower?)
- Configurable minimum scorecard threshold to advance candidates (e.g., "Cannot move to offer until 3 of 4 panel members have submitted scorecards")
- Integration with AI-generated interview summaries (from video recording transcripts) to auto-populate scorecard criteria notes
- Mobile native app support for push notifications and offline scorecard drafting with sync-on-reconnect

## 12. Open Questions

- [ ] Should scorecards be editable within a grace period (e.g., 30 minutes after submission) to correct mistakes, or should they be strictly immutable? Immutability favors audit integrity; editability favors usability.
- [ ] Should the hire/no-hire recommendation be stored as a dedicated entity rather than as a structured comment? A dedicated entity would make querying and reporting easier but adds data model complexity.
- [ ] What is the minimum number of submitted scorecards required before a hiring manager can submit a recommendation? Should this be configurable per organization or per job requisition?
- [ ] Should interviewers be able to see scorecards from *previous* interview rounds (e.g., phone screen scorecards visible during on-site), or should blind mode apply across rounds as well?
- [ ] How should the system handle the case where a hiring manager is also on the interview panel as an interviewer? Should they submit a scorecard AND a recommendation, or are these mutually exclusive actions?
- [ ] What is the desired behavior when an interview is rescheduled after being marked complete? Should associated scorecards be invalidated?
