# PRD Template

Use this exact structure when generating PRDs.

---

# PRD: [Feature Name]

## 1. Overview
Brief description of the feature, why it matters, and how it fits into the platform.

## 2. Problem Statement
- What pain point does this solve?
- Who is affected?
- What happens today without this feature?

## 3. Goals & Success Metrics

| Goal | Metric | Target |
|---|---|---|
| [Goal 1] | [How to measure] | [Target value] |

## 4. Scope

### In Scope
- Bullet list of what IS included in this feature

### Out of Scope
- Bullet list of what is NOT included (and why)

## 5. User Stories

| ID | As a... | I want to... | So that... | Priority |
|---|---|---|---|---|
| US-001 | [role] | [action] | [benefit] | Must have |

## 6. Functional Requirements

### FR-001: [Requirement Title]
- **Description**: What the system must do, in plain language from the user's perspective.
- **Acceptance Criteria**:
  - [ ] Given [context], when [action], then [expected result]
  - [ ] Given [context], when [action], then [expected result]
- **Business Rules**: Constraints or logic rules (no DB fields, no API details)

(Repeat for each requirement)

## 7. Non-Functional Requirements

- **Performance**: Response time and throughput targets as numbers (e.g., "< 500ms", ">= 99.5% uptime"). Do not specify which technology achieves them.
- **Security**: Auth requirements, data privacy, and compliance needs (e.g., GDPR, WCAG). Do not specify implementation (no JWT, Redis, RLS, etc.).
- **Scalability**: Expected user load and growth (e.g., "support 500 concurrent users"). No infrastructure specifics.
- **Accessibility**: WCAG compliance level and key requirements.

## 8. UI/UX Considerations

- Key screens or interactions
- Wireframe references (if applicable)
- User flow description

## 9. Dependencies

- Other **features** or **modules** this depends on (not infrastructure)
- External **services** required (e.g., "calendar integration", "e-signature provider")

## 10. Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|---|---|---|---|
| [Risk 1] | High/Med/Low | High/Med/Low | [Strategy] |

## 11. Release Plan

- **Phase 1 (MVP)**: Minimum viable scope
- **Phase 2 (Enhancement)**: Follow-up improvements
- **Phase 3 (Scale)**: Long-term vision

## 12. Open Questions

- [ ] Question 1
- [ ] Question 2
