# Questioning toolkit & output templates

Used in Stage 1, alongside `interview-design.md` (interview methodology and fake-requirement identification). This file provides concrete questioning tools and record templates.

> Division: `interview-design.md` covers "how to talk" (interview funnel, audience strategies, fake-requirement identification); this file covers "what to ask with and how to record" (questioning tools + output templates + truthfulness rules for the RTM).

## 5W1H questioning framework

| Dimension | What to clarify |
|-----------|-----------------|
| Who | Who uses it? Who benefits? Who is the final decision maker? |
| What | What exactly to do? What is the input and the expected output? |
| When | How often? Any timeliness requirement? |
| Where | In what scenario/environment does it happen? |
| Why | Why now? What is the cost of not doing it? |
| How | How is it done now? How is it expected to be done? |

## User story template

Describe each requirement in one sentence as "role + goal + benefit":

```
As a [role], I want to [do something] so that [I get some benefit].
```

Example: As a store manager, I want to auto-summarize each store's sales data every day, so that I can skip manual reconciliation and see the business in time.

## Pain point — scenario — benefit

Ask three layers for every requirement, working with the "three identification tests" in `interview-design.md`:

1. Pain point: what is most annoying / time-consuming / error-prone right now?
2. Scenario: at what exact moment and step does this pain happen?
3. Benefit: what do you expect to save after solving it (time / money / error rate)?

## Key follow-up techniques

- "What outcome do you ultimately want?" — push "wanted features" into "wanted results."
- "If you could only do one thing, which would you solve first?" — force out the priority.
- "How do you do this manually today? Walk me through it." — surface the current state and set up Stage 2.
- "What counts as special / exceptional?" — surface boundaries and edge cases.

## Business case template (borrowed from international consulting firms' delivery methodology)

Use "problem → cost → goal → benefit" to verify there is real value behind each requirement — the core tool for identifying fake needs:

```
| Element | Content |
|---------|---------|
| Problem | What concrete problem exists now |
| Cost    | What you lose if unsolved (time / money / error rate) |
| Goal    | What outcome to achieve |
| Benefit | What you get after solving (measurable) |
```

If neither "cost" nor "benefit" can be filled in → very likely a fake need; go back to the identification tests in `interview-design.md` to re-confirm.

## Requirements Traceability Matrix (RTM)

Keeps every requirement traceable — and keeps the **verification conclusion truthful**: who raised it, which scenario, what value, and **which executable piece of evidence verifies it**. Prevents requirements from appearing out of nowhere, drifting midway, or having "not built" written as "verified."

```
| ID  | Requirement description | Source | Source scenario | Business value | Priority | Verification method | Verification status | Evidence location |
|-----|-------------------------|--------|-----------------|----------------|----------|---------------------|---------------------|-------------------|
| R1  | As a ...                | Manager| Daily reconcile | Save 2 hours   | Must     | TC-012 / SM-003     | verified            | tests/daily.test.js (TC-012) |
```

**Authenticity requirements (mandatory)**:

- "Verification method" may only contain **locatable executable evidence**: a case ID (TC-xxx), a real-channel smoke ID (SM-xxx), or a UAT item number (UAT-xx); "Evidence location" must point to a real existing file path + case ID/line.
- **Forbidden**: phrases that cannot be located to a concrete item — "smoke-verified", "logic code", "manually reviewed", "implemented", "self-tested". Any test file name or case ID cited **must actually exist**; check them item by item before Stage 5 ends.
- "Verification status" is one of three: verified / unverified / not applicable. Anything not meeting the evidence requirement above is "unverified" — never "verified."
- Every Must requirement needs at least one **passing** executable case or real-channel smoke record; if that cannot be done, it must be moved out of this round's scope in Stage 4 or Stage 5, changed to "won't do this round," and the user told (update the Requirements Confirmation Sheet). **Never leave it in the requirement list as delivered.**
- The comprehensive test report must state "Must requirements verification coverage = verified Must requirements / total Must requirements", required to be **100%**, and list three separate lists: verified / unverified / moved out of scope (see `test-case-template.md`).

## Requirement priority (MoSCoW)

| Level | Meaning | Handling |
|-------|---------|----------|
| Must | Without it, it's not this software | Required in v1 |
| Should | Important but can be deferred | Do early, can defer |
| Could | Nice to have | Do when time allows |
| Won't | Explicitly excluded this round | Record in the "won't do" list |

## Requirements Confirmation Sheet template (Stage 1 output, written only once)

```
## Requirement list
- Target users (who the end user is; note it may be multiple audiences):
- Core scenarios:
- Requirement items:
  | ID  | Description (user story) | Source | Source scenario | Business value | Priority |
  |-----|--------------------------|--------|-----------------|----------------|----------|
  | R1  | As a ... I want ... so that ... | ... | ... | ... | Must   |
- Success criteria (what counts as done):
  | ID  | Acceptance criterion | Measurable indicator |
  |-----|----------------------|----------------------|
  | A1  | ...                  | ...                  |
- Fake-requirement drop record:
  | Rejected need | Reason | Identification test |
  |---------------|--------|---------------------|
- Won't do this round:
```

**Gate**: the sheet above is the Stage 1 output — output only this one; confirmation follows the Stage 1 confirmation gate in SKILL.md (present it as-is and ask the user to confirm; never restate it separately or paste the whole text again), and Stage 2 starts only after confirmation.
