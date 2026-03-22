---
name: prd-generator
description: Generate structured Product Requirements Documents (PRDs) for software features. Use this skill when the user asks to create a PRD, write product requirements, document a feature spec, or needs a product manager-style feature specification. Triggers on requests like "write a PRD", "create product requirements", "document this feature", "feature spec for X".
---

# PRD Generator

Generate complete, structured PRDs for software features following a standardized template.

## Usage

Provide the following inputs:
- **Feature name**: The feature to document
- **Priority**: P0 (MVP) / P1 (post-launch) / P2 (competitive)
- **Target users**: Which user roles benefit from this feature

## Process

1. Read the project's design document to understand the data model, architecture, and existing use cases.
2. Generate the PRD following the template in [references/prd-template.md](references/prd-template.md).
3. Save the PRD as `PRDs/PRD-NNN-feature-slug.md` (auto-increment the number based on existing PRDs in the folder).

## Writing Guidelines

1. **Be specific**: Use concrete numbers for metrics and targets, not vague terms like "fast" or "scalable".
2. **Stay product-level**: Describe WHAT the system does and WHY, not HOW it is implemented. Avoid DB field names, API endpoints, infrastructure technologies (Redis, SQS, S3, etc.), or data schemas — those belong in the technical design phase, after the PRD.
3. **AI-first mindset**: Where applicable, describe how AI enhances the feature from the user's perspective.
4. **Write acceptance criteria as testable assertions**: Use "Given X, when Y, then Z" format — in plain language, without implementation details.
5. **Keep scope tight**: A PRD covers ONE feature, not an entire module.
6. **Number everything**: User stories (US-NNN), functional requirements (FR-NNN), risks — all get IDs for traceability.
7. **Dependencies = features, not infrastructure**: List only feature-level or external service dependencies (e.g., "Interview Scheduling feature"), never infrastructure components (e.g., Redis, AWS SES).
8. **NFRs without technology**: State performance targets as numbers (e.g., "< 500ms"), but do not specify which technology achieves them.

## Output

Save the generated PRD file and inform the user of the path. If a design document exists, suggest updating its table of contents to reference the new PRD.
