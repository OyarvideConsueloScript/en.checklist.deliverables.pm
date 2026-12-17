# Checklist: acceptance criteria

Acceptance criteria say **when a story is done**, in terms anyone can verify.

## Two formats

**A. Given / When / Then**

> **Given** the operator has logged in on the line 2 tablet,
> **when** they log a scrap entry indicating the reason,
> **then** the system adds the quantity to the batch scrap and shows the new total in under 2 seconds.

**B. List of rules**

- The scrap reason is mandatory.
- The quantity must be an integer greater than 0.
- If there is no connection, the record is saved and synchronized on reconnection.

Use A for flows with steps; B for rules and validations.

## Checklist

- [ ] Each criterion is **verifiable**: someone can say "pass" or "fail".
- [ ] It avoids vague words: "fast", "easy", "intuitive", "friendly". If they appear, they are replaced by a number or a test ("a new operator completes it in under 1 minute without help").
- [ ] It covers the **happy path**.
- [ ] It covers **errors and edge cases** (empty data, out-of-range values, no connection, permissions).
- [ ] It includes **concrete data** (values, formats, units, limits).
- [ ] It includes **non-functional requirements** when they matter: response time, accessibility, language, devices.
- [ ] There are criteria about **traceability** if applicable (who, when, what changed).
- [ ] There is a **measurement** criterion if the story depends on a metric (for example, "event X is recorded to measure usage").
- [ ] They are written in language that business, plant and development understand.
- [ ] No technical solution is mandated inside the criterion.
- [ ] There are between 3 and 8 criteria per story (if there are more, the story is probably large).

## Definition of Ready vs. Definition of Done

| | Definition of Ready | Definition of Done |
|---|---|---|
| Question | Can we start? | Are we done? |
| Includes | Clear story, criteria, design, dependencies resolved | Criteria met, tested, documented, approved by whoever validates |

## Example of poor vs. good wording

| Poor | Good |
|---|---|
| The screen loads fast. | The screen shows the data in under 3 seconds with 200 records. |
| The operator can log scrap easily. | An operator who has never used the tablet logs a scrap entry in under 1 minute following only the screen. |
| The report is correct. | The report total matches the sum of the shift's records (difference of 0). |
