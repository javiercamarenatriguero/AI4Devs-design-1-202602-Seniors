# LTI -- The Applicant-Tracking System of the Future

---

## Table of Contents

1. [Brief Description of LTI](#1-brief-description-of-lti)
2. [Main Functions](#2-main-functions)
3. [Lean Canvas](#3-lean-canvas)
4. [Three Main Use Cases](#4-three-main-use-cases)
5. [Data Model](#5-data-model)
6. [High-Level System Design](#6-high-level-system-design)
7. [C4 Diagram -- AI Screening Engine](#7-c4-diagram--ai-screening-engine)
8. [Architecture Decision Records (ADRs)](#8-architecture-decision-records-adrs)
9. [Product Requirements Documents (PRDs)](#9-product-requirements-documents-prds)
10. [Product Roadmap](#10-product-roadmap)

---

## 1. Brief Description of LTI

### What Is LTI?

**LTI (Leading Talent Intelligence)** is a next-generation Applicant-Tracking System designed to transform how companies attract, evaluate, and hire talent. Unlike legacy ATS platforms that serve primarily as databases of resumes, LTI is built from the ground up as a **collaborative hiring intelligence platform** that puts AI at the center of every decision -- from sourcing to offer.

### Value Proposition

LTI eliminates the three biggest pain points in modern recruiting:

| Pain Point | How LTI Solves It |
|---|---|
| **Recruiter overload** | AI pre-screens and ranks candidates automatically, reducing time-to-shortlist by up to 80%. |
| **Hiring-manager disconnect** | Real-time collaboration workspace with shared scorecards, instant feedback, and transparent pipeline visibility. |
| **Unconscious bias** | Built-in bias detection engine audits job descriptions, screening criteria, and evaluation patterns before they affect outcomes. |

### Competitive Advantages over Existing ATS Solutions

Current market leaders each have significant gaps that LTI addresses:

- **Greenhouse** -- Strong on structured hiring, but lacks native AI screening and has limited real-time collaboration; heavy reliance on third-party integrations for analytics.
- **Lever** -- Good CRM capabilities, but its AI features are superficial (basic keyword matching), and pricing is opaque and expensive for mid-market companies.
- **Workday Recruiting** -- Enterprise-grade but extremely complex to configure, with poor user experience for hiring managers and slow innovation cycles.
- **iCIMS** -- Broad feature set but a legacy UI, fragmented product experience (multiple acquired products stitched together), and limited AI sophistication.

**LTI differentiators:**

1. **AI-Native Architecture** -- AI is not a bolt-on; every workflow (screening, matching, scheduling, analytics) is powered by machine learning models trained on hiring-outcome data.
2. **Real-Time Collaboration** -- Recruiters and hiring managers work in a shared live workspace (think "Figma for hiring") with instant notifications, threaded discussions on candidates, and collaborative scorecards.
3. **Predictive Hiring Analytics** -- Dashboard that predicts time-to-fill, candidate drop-off risk, offer-acceptance probability, and pipeline health, enabling proactive rather than reactive hiring.
4. **Bias Detection & DEI Guardrails** -- Automated auditing of job descriptions for gendered/exclusionary language, screening-criteria fairness analysis, and panel-composition alerts.
5. **Open Integration Ecosystem** -- First-class API with webhooks, pre-built connectors to 100+ HRIS/payroll/background-check tools, and a marketplace for community plugins.

---

## 2. Main Functions

### Core ATS Functionality (Prioritized)

The following table lists the essential functionality for any ATS, prioritized by business criticality. **P0** features are required for MVP launch; **P1** features are needed shortly after; **P2** features complete the competitive offering.

| Priority | Feature | Description |
|---|---|---|
| **P0** | Job Posting & Publishing | Create job listings and distribute to job boards and career page |
| **P0** | Application Intake | Receive and store candidate applications (resume, cover letter, form data) |
| **P0** | Resume Parsing | Extract structured data (name, email, skills, experience) from uploaded resumes |
| **P0** | Candidate Database | Centralized searchable repository of all candidates and their history |
| **P0** | Pipeline / Stage Management | Move candidates through configurable hiring stages (applied → screening → interview → offer → hired) |
| **P0** | Email Communication | Send manual and automated emails to candidates (confirmation, rejection, next steps) |
| **P0** | User Roles & Permissions | Role-based access (admin, recruiter, hiring manager, interviewer) with data isolation |
| **P0** | Basic Search & Filters | Search candidates by name, skills, status, job, date range |
| **P1** | Interview Scheduling | Schedule interviews with calendar integration (Google, Outlook) and conflict detection |
| **P1** | Structured Scorecards | Standardized evaluation forms for interviewers to submit feedback |
| **P1** | Reporting & Dashboards | Track key metrics: time-to-hire, source effectiveness, pipeline conversion rates |
| **P1** | Candidate Status Notifications | Automated status updates to candidates at each stage transition |
| **P1** | Collaborative Notes & Comments | Threaded comments on candidate profiles visible to the hiring team |
| **P1** | Duplicate Detection | Identify and merge duplicate candidate records |
| **P1** | Bulk Actions | Mass reject, tag, email, or move candidates between stages |
| **P1** | Career Page Builder | Branded, customizable careers page listing open positions |
| **P2** | AI Candidate Screening & Ranking | Intelligent scoring and ranking of candidates against job requirements |
| **P2** | Employee Referral Portal | Internal referral submission and tracking with reward management |
| **P2** | Offer Letter Management | Generate, approve, and send offer letters with e-signature integration |
| **P2** | HRIS Integration | Sync hired candidate data to downstream HR/payroll systems |
| **P2** | Advanced Analytics & Predictions | Predictive time-to-fill, drop-off risk, pipeline health forecasting |
| **P2** | DEI & Bias Detection | Audit job descriptions and pipeline progression for bias patterns |
| **P2** | Talent CRM / Nurturing | Drip campaigns and relationship management for passive candidates |
| **P2** | Custom Workflow Automation | Trigger-based automations (e.g., auto-reject below threshold, auto-advance on scorecard) |
| **P2** | GDPR / Compliance Tools | Data retention policies, right-to-deletion, consent tracking, audit logs |
| **P2** | API & Webhooks | Public REST API and event webhooks for third-party integrations |

### 2.1 Job Requisition Management
- Create, edit, and approve job requisitions with configurable approval workflows.
- AI-assisted job-description generation that optimizes for clarity, inclusivity, and SEO.
- Template library with role-based defaults (compensation bands, required competencies, interview stages).

### 2.2 Multi-Channel Candidate Sourcing
- One-click posting to 50+ job boards (LinkedIn, Indeed, Glassdoor, etc.).
- Built-in talent-CRM for passive-candidate nurturing with drip email campaigns.
- Employee referral portal with automated tracking and reward management.
- Resume import via email parsing, bulk upload, and browser extension.

### 2.3 AI-Powered Candidate Screening & Ranking
- Automatic resume parsing and structured data extraction (skills, experience, education).
- Semantic matching against job requirements (beyond keyword matching -- understands context).
- Candidate ranking with explainable scores (recruiters can see *why* a candidate scored high or low).
- Configurable knockout criteria and must-have/nice-to-have weighting.

### 2.4 Collaborative Evaluation & Interview Management
- Shared candidate profiles with timeline of all interactions.
- Structured interview kits with customizable scorecards aligned to role competencies.
- Real-time feedback submission -- hiring managers can evaluate candidates from mobile or desktop immediately after interviews.
- Panel scheduling with calendar integration (Google Calendar, Outlook) and automated conflict resolution.
- Video-interview integration (Zoom, Teams, Google Meet) with optional AI-generated interview summaries.

### 2.5 Hiring Pipeline & Workflow Automation
- Kanban-style pipeline boards with drag-and-drop stage progression.
- Configurable pipeline stages per role (phone screen, technical assessment, on-site, offer, etc.).
- Automated actions: send rejection emails, trigger background checks, notify approvers, move candidates between stages based on scorecard thresholds.
- SLA alerts when candidates stall in a stage beyond configurable time limits.

### 2.6 Predictive Analytics & Reporting
- Real-time dashboards: pipeline health, source effectiveness, time-to-hire, cost-per-hire.
- Predictive models: forecast time-to-fill, identify bottleneck stages, predict candidate drop-off.
- DEI analytics: demographic pipeline breakdown (where permitted by law), bias-pattern detection, panel-diversity scoring.
- Custom report builder with export to CSV/PDF and scheduled email delivery.

### 2.7 Offer Management & Onboarding Handoff
- Offer-letter generation with merge fields and approval workflows.
- E-signature integration (DocuSign, Adobe Sign).
- Automated onboarding handoff to HRIS with candidate data transfer.

### 2.8 Administration & Compliance
- Role-based access control (RBAC) with fine-grained permissions.
- GDPR/CCPA compliance tools: candidate data-retention policies, right-to-deletion workflows, consent tracking.
- Complete audit trail of all actions for regulatory compliance.

---

## 3. Lean Canvas (Eraser Diagram)

The following Lean Canvas summarizes LTI's business model at a glance. It identifies the key problems in the current ATS market (manual screening, lack of collaboration, unconscious bias), the proposed solutions (AI, real-time collaboration, DEI guardrails), and how LTI is positioned to capture the mid-market segment with a per-seat SaaS model. Diagram generated with [Eraser.io](https://eraser.io).

![Lean Canvas - LTI](resources/lean-diagram.png)

---

## 4. Three Main Use Cases

### Use Case 1: AI-Powered Candidate Screening and Ranking

**Actors:** Recruiter, AI Screening Engine, Candidate

**Description:** When a job requisition receives applications, the AI Screening Engine automatically parses resumes, extracts structured data, and semantically matches candidates against job requirements. Each candidate receives an explainable score. The recruiter reviews the ranked shortlist, can adjust weights, override scores, and advance top candidates to the interview stage.

**Preconditions:**
- A job requisition exists with defined requirements and screening criteria.
- Candidates have submitted applications (via job board, referral, or direct upload).

**Main Flow:**
1. Candidates submit applications through various channels.
2. The system parses resumes and extracts structured data (skills, experience, education, certifications).
3. The AI engine semantically matches each candidate against job requirements.
4. The system generates an explainable score for each candidate with reasoning.
5. The recruiter reviews the ranked candidate list.
6. The recruiter can adjust scoring weights or override individual scores.
7. The recruiter advances top candidates to the next pipeline stage.

**Postconditions:**
- Candidates are ranked and a shortlist is generated.
- Advanced candidates move to the interview stage.
- Rejected candidates receive automated notifications.

#### Use Case Diagram

```mermaid
graph LR
    Candidate((Candidate))
    Recruiter((Recruiter))

    subgraph "AI-Powered Screening"
        UC1["Submit Application"]
        UC2["Parse Resume"]
        UC3["Score & Rank Candidates"]
        UC4["Review Ranked Shortlist"]
        UC5["Adjust Scoring Weights"]
        UC6["Advance / Reject Candidate"]
    end

    Candidate --> UC1
    UC1 -->|triggers| UC2
    UC2 -->|triggers| UC3
    Recruiter --> UC4
    Recruiter --> UC5
    Recruiter --> UC6
    UC5 -.->|extends| UC4
```

#### Sequence Diagram

```mermaid
sequenceDiagram
    actor Candidate
    participant Portal as Career Portal
    participant ATS as LTI ATS
    participant AI as AI Screening Engine
    actor Recruiter

    Candidate->>Portal: Submit application
    Portal->>ATS: Store application
    ATS->>AI: Trigger screening
    AI->>AI: Parse resume & extract data
    AI->>AI: Semantic match vs. job requirements
    AI->>AI: Generate explainable score
    AI->>ATS: Return ranked results
    ATS->>Recruiter: Notify: new ranked candidates
    Recruiter->>ATS: Review shortlist
    Recruiter->>ATS: Adjust weights (optional)
    Recruiter->>ATS: Advance top candidates
    ATS->>Candidate: Send status update email
```

---

### Use Case 2: Real-Time Collaborative Candidate Evaluation

**Actors:** Recruiter, Hiring Manager, Interviewer(s)

**Description:** After interviews are conducted, interviewers submit structured feedback using scorecards in real time. The hiring manager and recruiter see feedback as it comes in on a shared candidate profile. They discuss candidates via threaded comments, compare evaluations across interviewers, and make a collaborative hire/no-hire decision -- all without leaving the platform.

**Preconditions:**
- Candidate has been advanced to the interview stage.
- Interview scorecards have been configured for the role.
- Interviews have been scheduled and conducted.

**Main Flow:**
1. Interviewer completes an interview with the candidate.
2. Interviewer opens the candidate profile and fills out the structured scorecard.
3. The system immediately notifies the recruiter and hiring manager of new feedback.
4. The hiring manager reviews the scorecard and adds threaded comments.
5. The recruiter views the aggregated evaluation summary across all interviewers.
6. Hiring manager and recruiter discuss in the collaboration thread.
7. Hiring manager makes a hire/no-hire recommendation.
8. Recruiter advances or rejects the candidate based on consensus.

**Postconditions:**
- All interview feedback is captured in structured, comparable format.
- A hire/no-hire decision is recorded with rationale.
- The candidate progresses to the offer stage or receives a rejection.

#### Use Case Diagram

```mermaid
graph LR
    Interviewer((Interviewer))
    HM((Hiring Manager))
    Recruiter((Recruiter))

    subgraph "Collaborative Evaluation"
        UC1["Submit Scorecard"]
        UC2["View Feedback"]
        UC3["Add Comments"]
        UC4["View Aggregated Evaluation"]
        UC5["Make Hire/No-Hire Recommendation"]
        UC6["Advance / Reject Candidate"]
    end

    Interviewer --> UC1
    HM --> UC2
    HM --> UC3
    HM --> UC5
    Recruiter --> UC2
    Recruiter --> UC4
    Recruiter --> UC6
    UC3 -.->|extends| UC2
```

#### Sequence Diagram

```mermaid
sequenceDiagram
    actor Interviewer
    participant ATS as LTI ATS
    participant Collab as Collaboration Engine
    actor HM as Hiring Manager
    actor Recruiter

    Interviewer->>ATS: Submit scorecard feedback
    ATS->>Collab: Broadcast new feedback event
    Collab->>HM: Real-time notification
    Collab->>Recruiter: Real-time notification
    HM->>ATS: View scorecard & add comments
    ATS->>Collab: Broadcast comment
    Collab->>Recruiter: Show comment in thread
    Recruiter->>ATS: View aggregated evaluation
    Recruiter->>Collab: Reply in discussion thread
    Collab->>HM: Show reply
    HM->>ATS: Submit hire recommendation
    ATS->>Recruiter: Notify of recommendation
    Recruiter->>ATS: Advance candidate to offer stage
    ATS->>Interviewer: Notify of decision
```

---

### Use Case 3: Bias Detection and DEI Compliance Monitoring

**Actors:** Recruiter, HR Admin, AI Bias Detection Engine

**Description:** When a recruiter drafts a job description or configures screening criteria, the AI Bias Detection Engine automatically audits the content for gendered language, exclusionary requirements, and potential adverse-impact patterns. During the hiring process, the system monitors demographic pipeline progression (where legally permitted) and alerts HR admins if statistically significant drop-off patterns emerge at any stage.

**Preconditions:**
- Organization has enabled DEI monitoring features.
- Applicable legal consent and data-collection agreements are in place.

**Main Flow:**
1. Recruiter creates or edits a job description.
2. The AI Bias Detection Engine scans the text for gendered/exclusionary language.
3. The system highlights problematic phrases and suggests neutral alternatives.
4. Recruiter accepts or dismisses suggestions and publishes the job.
5. As candidates progress through the pipeline, the system tracks stage-by-stage progression.
6. The AI engine runs adverse-impact analysis at each stage.
7. If a statistically significant drop-off pattern is detected, the system alerts the HR Admin.
8. The HR Admin reviews the DEI dashboard and investigates.
9. The HR Admin may adjust screening criteria or interview-panel composition.

**Postconditions:**
- Job descriptions are audited for inclusive language before publication.
- Pipeline demographic patterns are monitored continuously.
- Alerts are generated when potential bias is detected.

#### Use Case Diagram

```mermaid
graph LR
    Recruiter((Recruiter))
    Admin((HR Admin))

    subgraph "Bias Detection & DEI"
        UC1["Draft Job Description"]
        UC2["Audit Language for Bias"]
        UC3["Accept / Dismiss Suggestions"]
        UC4["Monitor Pipeline Demographics"]
        UC5["Receive Bias Alert"]
        UC6["Review DEI Dashboard"]
        UC7["Adjust Screening Criteria"]
    end

    Recruiter --> UC1
    UC1 -->|triggers| UC2
    Recruiter --> UC3
    Admin --> UC5
    Admin --> UC6
    Admin --> UC7
    UC4 -->|triggers| UC5
    UC7 -.->|extends| UC6
```

#### Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant ATS as LTI ATS
    participant Bias as AI Bias Detection Engine
    actor Admin as HR Admin

    Recruiter->>ATS: Draft job description
    ATS->>Bias: Trigger language audit
    Bias->>Bias: Scan for gendered/exclusionary language
    Bias->>ATS: Return findings & suggestions
    ATS->>Recruiter: Highlight issues & suggest alternatives
    Recruiter->>ATS: Accept suggestions & publish job

    Note over ATS,Bias: Ongoing pipeline monitoring

    ATS->>Bias: Send pipeline progression data
    Bias->>Bias: Run adverse-impact analysis
    Bias->>ATS: Flag: significant drop-off at Stage X
    ATS->>Admin: Alert: potential bias detected
    Admin->>ATS: Review DEI dashboard
    Admin->>ATS: Adjust screening criteria / panel composition
```

---

## 5. Data Model

The data model focuses on the 7 core entities that represent the hiring lifecycle.

### Entity-Relationship Diagram

```mermaid
erDiagram
    User {
        UUID id PK
        UUID organization_id FK
        VARCHAR email
        VARCHAR full_name
        ENUM role "admin, recruiter, hiring_manager, interviewer"
    }

    JobRequisition {
        UUID id PK
        UUID organization_id FK
        UUID hiring_manager_id FK
        VARCHAR title
        TEXT description
        ENUM status "draft, open, closed, filled"
    }

    Candidate {
        UUID id PK
        VARCHAR email
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR resume_url
        JSONB resume_parsed
        ENUM source "job_board, referral, direct, sourced"
    }

    Application {
        UUID id PK
        UUID candidate_id FK
        UUID job_requisition_id FK
        UUID current_stage_id FK
        ENUM status "active, withdrawn, rejected, hired"
        DECIMAL ai_score
        JSONB ai_score_explanation
    }

    PipelineStage {
        UUID id PK
        UUID pipeline_template_id FK
        VARCHAR name "e.g. Phone Screen"
        INTEGER stage_order
        ENUM stage_type "screening, interview, offer, hired"
    }

    Interview {
        UUID id PK
        UUID application_id FK
        UUID pipeline_stage_id FK
        ENUM type "phone, video, onsite, technical"
        TIMESTAMP scheduled_at
        ENUM status "scheduled, completed, cancelled"
    }

    Scorecard {
        UUID id PK
        UUID interview_id FK
        UUID interviewer_id FK
        ENUM overall_rating "strong_yes, yes, neutral, no, strong_no"
        TEXT recommendation
    }

    User ||--o{ JobRequisition : manages
    User ||--o{ Scorecard : submits

    JobRequisition ||--o{ Application : receives

    Candidate ||--o{ Application : submits

    Application ||--o{ Interview : schedules
    Application }o--|| PipelineStage : current_stage

    Interview ||--o{ Scorecard : evaluated_by
    Interview }o--|| PipelineStage : belongs_to
```

### Entity Descriptions

| Entity | Description | Key Attributes |
|---|---|---|
| **User** | Recruiters, hiring managers, interviewers, and admins who operate the platform. Scoped to an organization for multi-tenancy. | `role` determines permissions and available actions. |
| **JobRequisition** | An open position that needs to be filled. Contains the job description, department, salary range, and current status. Owned by a hiring manager. | `status` tracks the requisition lifecycle from draft to filled. |
| **Candidate** | A person who has applied or been sourced for one or more positions. Stores contact info and the AI-parsed resume data. | `resume_parsed` (JSONB) holds structured skills, experience, and education extracted by the AI. |
| **Application** | The junction between a Candidate and a JobRequisition. Tracks where the candidate is in the hiring pipeline and their AI-computed match score. | `ai_score` (0-100) and `ai_score_explanation` provide transparent, explainable ranking. |
| **PipelineStage** | A step in the hiring workflow (e.g., Applied, Phone Screen, Technical Interview, Offer). Ordered sequentially within a pipeline template. | `stage_order` defines the sequence; `stage_type` categorizes the kind of activity. |
| **Interview** | A scheduled meeting between interviewers and a candidate, linked to a specific pipeline stage. | `type` distinguishes phone, video, on-site, and technical interviews. |
| **Scorecard** | Structured feedback submitted by an interviewer after an interview. Captures an overall rating and free-text recommendation. | `overall_rating` uses a 5-point scale from strong_no to strong_yes. |

### Key Relationships

- A **User** manages multiple **JobRequisitions** and submits **Scorecards** as an interviewer.
- A **Candidate** submits multiple **Applications**, each tied to one **JobRequisition**.
- An **Application** progresses through **PipelineStages** and can have multiple **Interviews**.
- Each **Interview** belongs to a **PipelineStage** and is evaluated via one or more **Scorecards**.

---

## 6. High-Level System Design

### Architecture Overview

LTI uses a **microservices architecture** with 4 backend services and 2 AI services, communicating via REST (sync) and a message broker (async). Each service is independently deployable and scalable.

### Microservices

| Service | Tech | Responsibility |
|---|---|---|
| **Candidate Service** | Node.js | Candidates, applications, pipeline progression, AI scores |
| **Requisition Service** | Node.js | Job postings, requirements, pipeline stage configuration |
| **Evaluation Service** | Node.js | Interviews, scorecards, collaborative comments |
| **Notification Service** | Node.js | Email/push notifications, consumes events from all services |
| **AI Screening Service** | Python | Resume parsing, semantic matching, candidate scoring |
| **Bias Detection Service** | Python | Job description auditing, pipeline fairness analysis |

### Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript, served via CDN |
| API Gateway | Kong / Traefik (routing, auth, rate limiting) |
| Backend | Node.js (Fastify) |
| AI Services | Python (FastAPI) |
| Database | PostgreSQL (per-service schemas, RLS for multi-tenancy) |
| Cache & Real-time | Redis (cache, pub/sub for WebSocket collaboration) |
| Message Broker | RabbitMQ / Kafka (async events between services) |
| Object Storage | S3-compatible (resumes, files) |
| LLM | Any provider (Claude, GPT) for semantic analysis |
| Auth | Keycloak / Auth0 (SSO, OIDC) |
| DevOps | Kubernetes, GitHub Actions, Prometheus + Grafana |

### Architecture Decisions

Detailed ADRs are documented in the [ADRs folder](ADRs/):

| ADR | Decision |
|---|---|
| [ADR-001](ADRs/ADR-001-microservices.md) | Microservices over monolith |
| [ADR-002](ADRs/ADR-002-async-events.md) | Event-driven async communication |
| [ADR-003](ADRs/ADR-003-api-gateway.md) | API Gateway as single entry point |
| [ADR-004](ADRs/ADR-004-realtime.md) | WebSocket + Redis for real-time collaboration |
| [ADR-005](ADRs/ADR-005-ai-separation.md) | Separate AI services (Python) from backend (Node.js) |
| [ADR-006](ADRs/ADR-006-multi-tenancy.md) | Multi-tenancy via PostgreSQL Row-Level Security |

### System Architecture Diagram

```mermaid
graph TB
    SPA["React SPA"] -->|HTTPS| CDN["CDN"]
    CDN --> GW["API Gateway"]

    GW -->|REST| CandSvc["Candidate Service"]
    GW -->|REST| ReqSvc["Requisition Service"]
    GW -->|REST| EvalSvc["Evaluation Service"]
    GW -->|WebSocket| WS["WebSocket Server"]

    CandSvc -->|publish| MQ["Message Broker"]
    ReqSvc -->|publish| MQ
    EvalSvc -->|publish| MQ

    MQ -->|consume| AISvc["AI Screening Service"]
    MQ -->|consume| BiasSvc["Bias Detection Service"]
    MQ -->|consume| NotifSvc["Notification Service"]

    WS <-->|pub/sub| Redis["Redis"]
    EvalSvc -->|pub/sub| Redis

    CandSvc --> DB["PostgreSQL"]
    ReqSvc --> DB
    EvalSvc --> DB

    AISvc --> LLM["LLM API"]
    AISvc --> Storage["Object Storage"]
    BiasSvc --> LLM
    NotifSvc --> Email["Email SMTP"]
```

---

## 7. C4 Diagram -- AI Screening Engine

The AI Screening Engine is the core differentiator of LTI. This section dives deep into its architecture using the C4 model.

### Level 1: System Context

The AI Screening Engine exists within the broader LTI ecosystem. It receives candidate applications and job requirements, and produces ranked candidate lists with explainable scores.

```mermaid
graph TB
    Recruiter["Recruiter<br/>(Person)"]
    Candidate["Candidate<br/>(Person)"]

    subgraph "LTI Platform"
        ATS["LTI ATS<br/>(Software System)"]
        AIEngine["AI Screening Engine<br/>(Software System)"]
    end

    ExtLLM["External LLM API<br/>(OpenAI / Anthropic)"]
    JobBoards["Job Boards<br/>(External System)"]

    Candidate -- "Submits application" --> ATS
    JobBoards -- "Forwards applications" --> ATS
    Recruiter -- "Reviews ranked candidates" --> ATS
    ATS -- "Sends resume + job requirements" --> AIEngine
    AIEngine -- "Returns scores + explanations" --> ATS
    AIEngine -- "Calls for semantic analysis" --> ExtLLM

    style AIEngine fill:#4a90d9,color:#fff
```

### Level 2: Container Diagram

Zooming into the AI Screening Engine, we see the containers that make up the system.

```mermaid
graph TB
    subgraph "LTI ATS"
        AppServer["Application Server<br/>(Node.js)"]
        Queue["Job Queue<br/>(Message Broker)"]
    end

    subgraph "AI Screening Engine"
        APILayer["AI API<br/>(FastAPI / Python)<br/>Receives screening requests,<br/>orchestrates pipeline"]

        subgraph "Processing Pipeline"
            Parser["Resume Parser<br/>(Python Service)<br/>Extracts structured data<br/>from PDF/DOCX resumes"]
            Matcher["Semantic Matcher<br/>(Python Service)<br/>Matches candidates to<br/>job requirements"]
            Scorer["Scoring Engine<br/>(Python Service)<br/>Computes weighted scores<br/>with explanations"]
        end

        ModelStore["ML Model Store<br/>(S3 + MLflow)<br/>Versioned trained models"]
        FeatureDB["Feature Store<br/>(Redis)<br/>Cached candidate features<br/>and embeddings"]
    end

    ExtLLM["External LLM API<br/>(OpenAI / Anthropic)"]
    PG["PostgreSQL<br/>(Shared Database)"]
    S3["Object Storage<br/>(S3 - Resumes)"]

    AppServer -- "Enqueues screening job" --> Queue
    Queue -- "Dequeues job" --> APILayer
    APILayer --> Parser
    Parser --> Matcher
    Matcher --> Scorer
    Scorer -- "Returns results" --> APILayer
    APILayer -- "Writes scores" --> PG

    Parser -- "Downloads resume" --> S3
    Parser -- "Calls for extraction" --> ExtLLM
    Matcher -- "Loads embeddings" --> FeatureDB
    Matcher -- "Generates embeddings" --> ExtLLM
    Scorer -- "Loads scoring model" --> ModelStore
    Scorer -- "Caches features" --> FeatureDB

    style APILayer fill:#4a90d9,color:#fff
    style Parser fill:#5ba55b,color:#fff
    style Matcher fill:#5ba55b,color:#fff
    style Scorer fill:#5ba55b,color:#fff
```

### Level 3: Component Diagram (Scoring Engine)

Drilling into the **Scoring Engine** -- the component that produces the final candidate ranking with explainable scores.

```mermaid
graph TB
    subgraph "Semantic Matcher (upstream)"
        MatchResult["Match Results<br/>(Candidate-requirement<br/>similarity vectors)"]
    end

    subgraph "Scoring Engine"
        Orchestrator["Score Orchestrator<br/>(Component)<br/>Coordinates scoring pipeline,<br/>manages execution flow"]

        subgraph "Scoring Modules"
            SkillScorer["Skill Match Scorer<br/>(Component)<br/>Scores technical skill<br/>alignment (0-100)"]
            ExpScorer["Experience Scorer<br/>(Component)<br/>Evaluates years, seniority,<br/>domain relevance"]
            EduScorer["Education Scorer<br/>(Component)<br/>Evaluates degree, field,<br/>institution relevance"]
            CultureScorer["Culture-Fit Signals<br/>(Component)<br/>Scores communication style,<br/>values alignment cues"]
        end

        WeightEngine["Weight Aggregation<br/>Engine (Component)<br/>Applies configurable weights<br/>per requirement priority"]
        ExplainGen["Explanation Generator<br/>(Component)<br/>Produces human-readable<br/>score justifications"]
        BiasChecker["Bias Checker<br/>(Component)<br/>Validates score distribution<br/>for adverse impact"]
        ResultWriter["Result Writer<br/>(Component)<br/>Persists scores and<br/>publishes events"]
    end

    subgraph "Data Stores"
        PG["PostgreSQL"]
        Redis["Redis Cache"]
        EventBus["Event Bus<br/>(Redis Pub/Sub)"]
    end

    MatchResult --> Orchestrator
    Orchestrator --> SkillScorer
    Orchestrator --> ExpScorer
    Orchestrator --> EduScorer
    Orchestrator --> CultureScorer

    SkillScorer --> WeightEngine
    ExpScorer --> WeightEngine
    EduScorer --> WeightEngine
    CultureScorer --> WeightEngine

    WeightEngine --> ExplainGen
    WeightEngine --> BiasChecker
    BiasChecker --> ExplainGen
    ExplainGen --> ResultWriter

    ResultWriter -- "Writes application.ai_score,<br/>ai_score_explanation" --> PG
    ResultWriter -- "Caches ranking" --> Redis
    ResultWriter -- "Publishes screening.completed" --> EventBus

    style Orchestrator fill:#4a90d9,color:#fff
    style SkillScorer fill:#e8a838,color:#000
    style ExpScorer fill:#e8a838,color:#000
    style EduScorer fill:#e8a838,color:#000
    style CultureScorer fill:#e8a838,color:#000
    style WeightEngine fill:#d64545,color:#fff
    style ExplainGen fill:#5ba55b,color:#fff
    style BiasChecker fill:#9b59b6,color:#fff
    style ResultWriter fill:#5ba55b,color:#fff
```

### How the Scoring Engine Works

1. **Score Orchestrator** receives match results from the Semantic Matcher, including candidate-requirement similarity vectors and extracted structured data.

2. **Scoring Modules** run in parallel, each evaluating a different dimension:
   - **Skill Match Scorer** -- Compares candidate skills against required skills using semantic similarity (not just keyword matching). Understands that "React.js" matches "React" and that "frontend development" is related to "React".
   - **Experience Scorer** -- Evaluates total years of experience, seniority trajectory, and domain relevance. A candidate with 5 years in fintech scores differently for a fintech role than a retail role.
   - **Education Scorer** -- Evaluates educational qualifications against requirements, with configurable strictness (some roles care about degrees, others don't).
   - **Culture-Fit Signals** -- Analyzes communication style and values-alignment cues from cover letters and public profiles (strictly opt-in and transparent).

3. **Weight Aggregation Engine** combines the individual dimension scores using weights configured by the recruiter (must-have requirements weigh more than nice-to-haves). Produces a single composite score (0-100).

4. **Bias Checker** validates that the score distribution across the candidate pool does not show adverse impact against any protected group. If it detects a problematic pattern, it flags the scoring for human review.

5. **Explanation Generator** produces a human-readable justification for the score, structured as: "This candidate scored 87/100 because: Strong match on 4/5 required skills (+35), 7 years of relevant experience (+28), Master's degree in Computer Science (+12), communication style aligned with team values (+12)."

6. **Result Writer** persists the score and explanation to the database, caches the ranking in Redis for fast retrieval, and publishes a `screening.completed` event to the event bus, which triggers recruiter notifications.

---

## Appendix: Technology Stack Summary

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | React + TypeScript | Component ecosystem, large hiring pool |
| Real-time | WebSockets + Redis Pub/Sub | Sub-second collaboration updates |
| Backend | Node.js (Fastify) | Fast iteration, async I/O |
| AI Services | Python (FastAPI) | ML ecosystem (scikit-learn, transformers, pandas) |
| Database | PostgreSQL | JSONB support, RLS for multi-tenancy, mature |
| Cache | Redis | Caching, pub/sub, feature store |
| Message Broker | RabbitMQ / Kafka | Async event-driven communication |
| Object Storage | S3-compatible | Resume and file storage |
| LLM | Any provider (Claude, GPT) | Semantic analysis, resume parsing |
| Auth | Keycloak / Auth0 | SSO, OIDC, multi-tenant identity |
| Container Orchestration | Kubernetes | Auto-scaling, health checks |
| CI/CD | GitHub Actions + ArgoCD | Build, test, GitOps deployment |
| Monitoring | Prometheus + Grafana | Metrics, dashboards, alerting |

---

## 8. Architecture Decision Records (ADRs)

Key architecture decisions are documented as ADRs for transparency and future reference.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](ADRs/ADR-001-microservices.md) | Microservices over monolith | Accepted |
| [ADR-002](ADRs/ADR-002-async-events.md) | Event-driven async communication via message broker | Accepted |
| [ADR-003](ADRs/ADR-003-api-gateway.md) | API Gateway as single entry point | Accepted |
| [ADR-004](ADRs/ADR-004-realtime.md) | WebSocket + Redis for real-time collaboration | Accepted |
| [ADR-005](ADRs/ADR-005-ai-separation.md) | Separate AI services (Python) from backend (Node.js) | Accepted |
| [ADR-006](ADRs/ADR-006-multi-tenancy.md) | Multi-tenancy via PostgreSQL Row-Level Security | Accepted |

---

## 9. Product Requirements Documents (PRDs)

Detailed PRDs have been generated for the three main use cases. Each PRD follows a standardized template with user stories, functional requirements, API endpoints, acceptance criteria, and release plans.

| PRD | Feature | Priority | Status |
|---|---|---|---|
| [PRD-001](PRDs/PRD-001-ai-screening.md) | AI-Powered Candidate Screening & Ranking | P0 | Draft |
| [PRD-002](PRDs/PRD-002-collaborative-evaluation.md) | Real-Time Collaborative Candidate Evaluation | P1 | Draft |
| [PRD-003](PRDs/PRD-003-bias-detection.md) | Bias Detection & DEI Compliance Monitoring | P2 | Draft |

Additional PRDs can be generated using the [PRD meta-prompt](PRDs/metaprompt-prd.md), which includes the full list of 26 features from the prioritized backlog.

---

## 10. Product Roadmap

### Overview

The roadmap is divided into 4 phases over 12 months. Each phase builds on the previous one, delivering incremental value while maintaining a usable product from Phase 1.

```mermaid
gantt
    title LTI ATS - Product Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 1 - MVP
    Infrastructure setup           :infra, 2026-04-01, 3w
    Auth & multi-tenancy           :auth, after infra, 2w
    Job Posting & Publishing       :jobs, after auth, 3w
    Application Intake             :intake, after auth, 3w
    Resume Parsing                 :parsing, after intake, 2w
    Candidate Database & Search    :cand, after intake, 3w
    Pipeline / Stage Management    :pipe, after jobs, 3w
    Email Communication            :email, after pipe, 2w
    User Roles & Permissions       :roles, after auth, 2w
    MVP Launch                     :milestone, 2026-07-15, 0d

    section Phase 2 - Collaboration
    Interview Scheduling           :sched, 2026-07-16, 3w
    Structured Scorecards          :score, after sched, 3w
    Collaborative Comments         :collab, after score, 2w
    Real-time WebSocket updates    :ws, after collab, 2w
    Candidate Status Notifications :notif, after ws, 2w
    Reporting & Dashboards         :report, after notif, 3w
    Career Page Builder            :career, after report, 2w
    Phase 2 Launch                 :milestone, 2026-10-15, 0d

    section Phase 3 - AI & Intelligence
    AI Screening & Ranking         :ai, 2026-10-16, 4w
    Bias Detection (JD audit)      :bias1, after ai, 3w
    Bias Detection (pipeline)      :bias2, after bias1, 3w
    Predictive Analytics           :pred, after bias2, 3w
    Phase 3 Launch                 :milestone, 2027-01-15, 0d

    section Phase 4 - Scale
    HRIS Integration               :hris, 2027-01-16, 3w
    Offer Letter Management        :offer, after hris, 2w
    Employee Referral Portal       :ref, after offer, 2w
    Workflow Automation            :auto, after ref, 3w
    API & Webhooks (public)        :api, after auto, 3w
    GDPR / Compliance Tools        :gdpr, after api, 2w
    Phase 4 Launch                 :milestone, 2027-04-15, 0d
```

### Phase Details

#### Phase 1: MVP (Abril - Julio 2026) — 14 weeks

Goal: A functional ATS that can receive applications, manage candidates through a pipeline, and communicate with them.

| Week | Deliverable | Dependencies |
|---|---|---|
| 1-3 | Infrastructure: Kubernetes cluster, CI/CD, PostgreSQL, Redis, API Gateway | None |
| 3-5 | Auth (Keycloak/Auth0), multi-tenancy (RLS), User Roles | Infrastructure |
| 5-8 | Job Posting, Application Intake, Resume Parsing | Auth |
| 5-8 | Candidate Database with search | Auth |
| 8-11 | Pipeline / Stage Management | Job Posting |
| 11-13 | Email Communication (automated + manual) | Pipeline |
| 14 | QA, bug fixes, MVP launch | All above |

**Exit criteria:** A recruiter can publish a job, receive applications, view parsed resumes, move candidates through stages, and send emails.

#### Phase 2: Collaboration (Julio - Octubre 2026) — 13 weeks

Goal: Enable real-time collaboration between recruiters, hiring managers, and interviewers.

| Week | Deliverable | Dependencies |
|---|---|---|
| 1-3 | Interview Scheduling (calendar integration) | MVP |
| 4-6 | Structured Scorecards | Interview Scheduling |
| 7-8 | Collaborative Comments (threaded) | Scorecards |
| 9-10 | WebSocket real-time updates | Redis pub/sub |
| 11-12 | Candidate Status Notifications | WebSocket |
| 12-14 | Reporting Dashboards, Career Page | All above |

**Exit criteria:** An interviewer can submit a scorecard and the hiring manager sees it instantly with real-time updates, comments, and notifications.

#### Phase 3: AI & Intelligence (Octubre 2026 - Enero 2027) — 13 weeks

Goal: Deploy AI-powered screening, bias detection, and predictive analytics.

| Week | Deliverable | Dependencies |
|---|---|---|
| 1-4 | AI Screening Service: resume parsing, semantic matching, scoring | Phase 2 |
| 5-7 | Bias Detection: job description language audit | AI Screening |
| 8-10 | Bias Detection: pipeline adverse-impact analysis | Phase 2 data |
| 11-13 | Predictive Analytics: time-to-fill, drop-off risk | Reporting |

**Exit criteria:** Candidates are automatically scored with explainable AI. Job descriptions are audited for bias. Predictive dashboards forecast hiring metrics.

#### Phase 4: Scale & Ecosystem (Enero - Abril 2027) — 13 weeks

Goal: Integrations, automation, compliance, and public API for the partner ecosystem.

| Week | Deliverable | Dependencies |
|---|---|---|
| 1-3 | HRIS Integration (Workday, BambooHR) | Phase 3 |
| 4-5 | Offer Letter Management (e-signature) | HRIS |
| 6-7 | Employee Referral Portal | MVP |
| 8-10 | Custom Workflow Automation (triggers/actions) | Pipeline |
| 11-13 | Public API & Webhooks | All services |
| 13-15 | GDPR / Compliance Tools | All above |

**Exit criteria:** LTI integrates with major HRIS systems, offers a public API, supports workflow automation, and is GDPR-compliant.

### Key Milestones

| Date | Milestone |
|---|---|
| Jul 2026 | MVP Launch — First paying customers |
| Oct 2026 | Collaboration Launch — Real-time evaluation |
| Jan 2027 | AI Launch — Screening, bias detection, analytics |
| Apr 2027 | Scale Launch — Integrations, API, compliance |
