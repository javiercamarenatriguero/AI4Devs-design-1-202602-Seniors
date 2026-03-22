---
name: adr-generator
description: Generate Architecture Decision Records (ADRs) for software projects. Use this skill when the user asks to create an ADR, document an architecture decision, record a technical decision, or justify a technology choice. Triggers on requests like "create an ADR", "document this decision", "why did we choose X over Y", "record architecture decision".
---

# ADR Generator

Generate concise, structured Architecture Decision Records following the standard ADR format.

## Process

1. Read the project's design document to understand the system context.
2. Generate the ADR following the template in [references/adr-template.md](references/adr-template.md).
3. Save as `ADRs/ADR-NNN-slug.md` (auto-increment based on existing ADRs).
4. If a design document exists, suggest updating it to reference the new ADR.

## Writing Guidelines

1. **Be concise**: An ADR should fit on one screen. If it's longer, split the decision.
2. **One decision per ADR**: Don't bundle multiple decisions into one record.
3. **Focus on "why"**: The rationale matters more than the "what".
4. **List real alternatives**: Include at least 2 alternatives that were genuinely considered, with honest pros/cons.
5. **Status is important**: Always set a status (Proposed, Accepted, Deprecated, Superseded).
6. **Link related ADRs**: Reference other ADRs that influence or are influenced by this decision.
7. **Date it**: Decisions age — the date provides context for whether the decision is still relevant.
