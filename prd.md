# Checklist: is my PRD complete?

Use it before sharing a PRD with engineering, the plant or management. If you can't tick an item, note why (sometimes the right answer is "not known yet").

## 1. Problem
- [ ] The problem is written **without mentioning the solution**.
- [ ] It says who it happens to (a specific user or role) and in what situation.
- [ ] It has evidence: data, interviews, plant-floor observation, complaints, tickets.
- [ ] It says how much it costs not to solve it (time, money, scrap, risk, complaints).

## 2. Goal and metrics
- [ ] There is 1 main goal, not 5.
- [ ] Each metric has a **baseline**, a **target** and a **date**.
- [ ] It is defined how and by whom each metric is measured, and how often.
- [ ] There is at least one guardrail metric (to detect that improving one thing doesn't worsen another).

## 3. Users and context
- [ ] The affected roles are named (who uses it, who decides, who is impacted).
- [ ] The process or plant where it happens is described (shifts, machines, line).
- [ ] Environment constraints are stated: noise, gloves, connectivity, shifts, language, training level.

## 4. Scope
- [ ] There is a list of what is **in**.
- [ ] There is a list of what is **out** (out of scope) and why.
- [ ] A first minimal version (MVP / pilot) is distinguished from later versions.

## 5. Proposed solution
- [ ] It describes what the solution does, not how it is programmed.
- [ ] User stories or requirements are prioritized.
- [ ] Each important requirement has acceptance criteria.
- [ ] Flows, screens or diagrams are included where they help.

## 6. Risks, assumptions and dependencies
- [ ] There is a list of assumptions that, if they fail, change the plan.
- [ ] Each risk has a probability, impact and mitigation.
- [ ] Dependencies are named (areas, suppliers, systems, data, permissions).
- [ ] Applicable industrial safety, quality and regulations are considered.

## 7. Plan and launch
- [ ] There are milestones with tentative dates and owners.
- [ ] There is a plan for the pilot, training and communication to affected staff.
- [ ] There is a rollback plan in case the pilot goes badly.

## 8. Document governance
- [ ] It has an owner, date, version and status (draft, in review, approved).
- [ ] There is a list of who reviews and who approves.
- [ ] There is an open-questions section with an owner and a date.

## Red flags
- The problem is actually a disguised solution ("we need a dashboard").
- Metrics without a baseline.
- Nobody from the plant read the document before the scope was written.
- The "out of scope" section is empty.
