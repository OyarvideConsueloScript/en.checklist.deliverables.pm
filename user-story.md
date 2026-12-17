# Checklist: is my user story ready?

## Format

> **As a** [specific role], **I want** [action or capability], **so that** [outcome that matters to me].

Example: *As a shift supervisor, I want to see the accumulated scrap per machine over the last hour, so that I can decide whether to stop the line before closing the batch.*

## Checklist

### Content
- [ ] The **role** is specific ("guillotine operator", not "user").
- [ ] The **action** describes what the person needs to do, not a screen or a technology.
- [ ] The **so that** expresses a real, verifiable benefit.
- [ ] It reflects a problem you saw in interviews or observation, not an idea born at the desk.

### Size and clarity (INVEST criteria)
- [ ] **Independent**: it can be built without waiting for other stories (or the dependency is noted).
- [ ] **Negotiable**: it leaves room to discuss how to solve it.
- [ ] **Valuable**: it delivers value on its own to someone.
- [ ] **Estimable**: the team understands enough to estimate it.
- [ ] **Small**: it fits in one sprint or work cycle.
- [ ] **Testable**: you can check whether it has been achieved.

### So that work can start
- [ ] It has acceptance criteria (see `acceptance-criteria.md`).
- [ ] It is defined who validates it (business, quality, plant).
- [ ] Designs, flows or data examples are included if needed.
- [ ] Constraints were noted (gloves, noise, no wifi, shared tablet, shifts).
- [ ] Edge cases and expected errors were identified.

## How to split a large story
1. By **flow step** (first load, then edit, then report).
2. By **role** (first supervisor, then quality).
3. By **business rule** (first the common case, then the exceptions).
4. By **data or variant** (first one machine, then all of them).
5. By **quality level** (first manual, then automatic).

## Common mistakes
- "As a user I want an export button" → that's a solution, not a need.
- Technical stories in disguise ("as a developer I want to migrate the database"): carry them as separate technical tasks.
- A "so that" that repeats the action ("I want to see the report so that I can see the report").
