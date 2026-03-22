# Prompts and Steps Log -- LTI-JCT

This document logs the prompts and steps used to generate the LTI design document.

**AI Assistant Used:** Claude Opus 4.6 (1M context) via Claude Code CLI

---

## Prompt 1: State of the art (metaprompt)

````
  Product Manager: ATS Market Research & Requirements Discovery

  Objective: Conduct comprehensive research on Applicant Tracking Systems (ATS) to inform the product design of LTI — a new ATS startup targeting modern recruitment needs.

  Context:

   - Project: LTI — a new ATS product for a startup entering the HR tech market
   - Phase: Initial product discovery (pre-design)
   - Goal: Understand the domain deeply enough to define a differentiated product strategy
   - Audience: Product team, designers, and engineers who will shape the LTI product

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  Research Areas

  1. Core ATS Functionality & Priorities

  Identify and prioritize the must-have features of any ATS product:

   - What are the non-negotiable capabilities an ATS must offer?
   - How are features typically prioritized (e.g., by company size, hiring volume, industry)?
   - What pain points do recruiters and hiring managers most commonly report?
   - Which features deliver the highest ROI for HR teams?

  2. The Recruitment Process

  Map the end-to-end hiring workflow that an ATS supports:

   - What are the key stages from job creation to offer acceptance?
   - Who are the actors involved (recruiters, hiring managers, candidates, approvers)?
   - What are the typical handoffs and bottlenecks in the process?
   - How does an ATS integrate into a broader HR ecosystem (HRIS, job boards, onboarding)?
   - What compliance or regulatory requirements commonly affect the process (GDPR, EEOC, etc.)?

  3. State of the Art: Existing ATS Tools

  Analyze the current competitive landscape:

   - What are the leading ATS solutions today?
   - How are they segmented (enterprise vs. SMB vs. startup-focused)?
   - What are their key differentiators and positioning?
   - What are the most common user complaints or unmet needs in existing tools?
   - What emerging trends are shaping the next generation of ATS products (AI, DEI features, candidate experience, integrations)?

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  Expected Output:

  Deliver a structured research report covering:

   1. Feature Priority Matrix — table of core ATS features ranked by importance and adoption
   2. Recruitment Process Flow — step-by-step description of the hiring lifecycle with actors and touchpoints
   3. Competitive Landscape Summary — comparison table of top ATS tools with strengths, weaknesses, and target segments
   4. Opportunity Areas — 3–5 whitespace opportunities or underserved needs for LTI to target

  Format: Markdown, ready to be included as the first section of the LTI design document.

````

## Prompt 2: Lean Diagram (Eraser)

````
As an experiment Product Manager, create in Mermaid format the Lean Diagram of the given ATS system and its State of the Art.
````


## Prompt 3: Use Cases

````
As an experiment Product Manager, describe the most important 3 Use Cases in order to describe the interactions of the different roles: Recruiter, HR Manager and Candidate. Use Sequence and UML diagrams in Mermaid to describe the interactions and provide a short descriptions of each.

````

## Prompt 4: Use Cases (Fix)

````
Reduce the components of the diagrams in order to keep it simple and taking the main components.

````

## Prompt 5: Data model

````
As a Senior Software Architect, define the Entity-Relationship diagram of the system taking into account the Use Cases and the Sequence Diagrams. Use Mermaid diagram code

````

## Prompt 6: High-Level Architecture

````
As a Senior Software Architect, define a High-Level Architecture of the ATS system. Take into account the following aspect:
- Clean Architecture
- Microservices
- Event-Driven Architecture
Use a modern architecture and make suggestions during the definition process. Define a Technology Stack. Create a Mermaid diagram to represent the proposal
````

## Prompt 7: Technology Stack & ADRs
````
As a Senior Software Architect, given the High-Level Architecture suggests a Technology Stack and the related ADRs in order to see why those technologies were provided.
````

## Prompt 8: Technology Stack & ADRs
````
As a Senior Software Architect, given the High-Level Architecture suggests a Technology Stack and the related ADRs in order to see why those technologies were provided.
````

## Prompt 9: C4 Diagram for AI Screening Engine
````
As a Senior Software Architect, create a detailed C4 diagram in order to explain the Ai Screening Engine. Make sure the explanations are clear enough for the different roles in the team and following these points: Context, Containers, Components, Code
````

## Prompt 10: Roadmap
````
As a Senior Software Architect & Product Manager, create a Roadmap of the entire ATS - LTI Service and provide high-level estimations. Start with an MVP and then complete the system in different phases:
- **Phase 1 (MVP)**: Minimum viable scope
- **Phase 2 (Enhancement)**: Follow-up improvements
- **Phase 3 (Scale)**: Long-term vision
````
  