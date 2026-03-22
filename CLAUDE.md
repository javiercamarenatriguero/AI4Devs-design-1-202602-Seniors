# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a collaborative educational repository for the AI4Devs course (Design module, February 2025 Seniors cohort). Students design and document an **ATS (Applicant-Tracking System)** for a fictional startup called **LTI**, producing software design artifacts using AI assistants.

## Structure

- Each student submits a folder named `LTI-<initials>` (e.g., `LTI-ARM`) containing:
  - `LTI-<initials>.md` — main design document with all artifacts
  - `prompts.md` — prompts used with AI assistants
- `.claude/skills/skill-creator/` — Claude skill for creating new skills
- `.claude/skills/write-meta-prompt/` — Claude skill for transforming vague ideas into structured prompts
- `.claude/skills/prd-generator/` — Generate structured Product Requirements Documents (PRDs)
- `.claude/skills/adr-generator/` — Generate Architecture Decision Records (ADRs)

## Required Deliverables per Student Folder

Each student's markdown document must include:
1. Brief description of LTI software, value proposition, and competitive advantages
2. Explanation of main functions
3. Lean Canvas diagram
4. 3 main use cases with diagrams
5. Data model (entities, attributes with name/type, relationships)
6. High-level system design (explanation + diagram)
7. C4 diagram diving deep into one system component

## Contribution Workflow

This is a collaborative repo accepting PRs. Students should pull latest `main` before pushing to avoid conflicts. Each student's work is isolated to their own `LTI-<initials>/` folder.
