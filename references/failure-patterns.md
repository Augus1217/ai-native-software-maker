# Failure-pattern library (from real rework records)

> Use it when, in Stages 4–6, a problem "keeps coming back", "tests are green but the user cannot use it", "the user says it still does not work", or "the same symptom appears a second time": match the pattern here first, then act under the matching discipline. This file records symptoms, root causes, and real cases only; the rules live in the disciplines of `SKILL.md`.

Each card has six lines: **Symptom / Common misjudgement / Real root cause / Early signal / Correct handling / Owning discipline**.

## Index

| ID | One line | Usual stage | Owning discipline (SKILL.md) |
|---|---|---|---|
| FP-01 | The same stage output is posted twice | 1 | No-duplicate output discipline |
| FP-02 | Control is there but not clickable: the channel never implemented the interaction | 4 | Runtime-channel discipline 1–3 |
| FP-03 | Static assertions are green, the interaction is broken | 4–5 | Value-flow-back discipline 4 |
| FP-04 | Selection never shows / a default is saved as if chosen | 4–5 | Value-flow-back discipline 1–3 |
| FP-05 | Mock unit tests are green, parsing the real output breaks | 5 | Real-channel smoke discipline 1–2 |
| FP-06 | The traceability matrix cites evidence that does not exist | 4–5 | Stage 4 step 6, Stage 5 gate |
| FP-07 | A long task freezes the UI | 4 | Runtime-channel discipline 4 (runtime-constraint table) |
| FP-08 | Credentials / permissions break after re-signing or a new environment | 4–5 | Runtime-channel discipline 4 (runtime-constraint table) |
| FP-09 | Version chain broken: two copies / constant version / swallowed errors | 6 | Stage 6 steps 1, 3 and the gate |
| FP-10 | Wrong order of attribution: swapping sibling control forms | 4 | Runtime-channel discipline 2, handling order |
| FP-11 | Docs stuck on an old build | 6 | Stage 6 step 4 and the gate |
| FP-12 | Trading a "technical limitation" for a passing acceptance | 5 | Tiered UAT criteria (test-case-template §5) |

---

## FP-01 The same stage output is posted twice

- **Symptom**: a single reply carries two nearly identical "Requirements Confirmation Sheet (final)"; or a draft version is followed by a "final version".
- **Common misjudgement**: sampling duplication, a temperature problem.
- **Real root cause**: the instructions contained two actions — "produce the stage output" and "restate it at the gate" — the template and the prompt each asked for another restatement, and there was no global rule that the same content is written once.
- **Early signal**: wording like "final version" or "the above is the confirmed content"; the user asking "why did you send it again".
- **Correct handling**: write the output once; the gate presents that same output; revisions list only what changed.
- **Owning discipline**: `SKILL.md` No-duplicate output discipline.

## FP-02 Control is there but not clickable

- **Symptom**: a date or enum control does nothing when tapped; buttons, mask close, and list switching on the same page all work.
- **Common misjudgement**: wrong data binding, a missing event handler, wrong control choice — so the control keeps being swapped.
- **Real root cause**: the target runtime channel (preview environment / embedded page / real device) never implemented that component's interaction. "The platform has the control" does not mean "the channel can click it".
- **Early signal**: basic interactions on the page all work and only structured controls do not; the IDE simulator works but the user's channel does not.
- **Correct handling**: check the channel support list and renderer implementation → build the interaction from basic components (`view` + `tap` + loop + selected state) → suspect business code last.
- **Owning discipline**: `SKILL.md` Stage 4 Runtime-channel discipline 1–3.

## FP-03 Static assertions are green, the interaction is broken

- **Symptom**: unit tests pass, tag counts, placeholders and binding names all check out, and the user still "cannot select anything" in UAT.
- **Common misjudgement**: the cases are green, so the user must be doing it wrong.
- **Real root cause**: static assertions bypass rendering and event dispatch; there are no behavior-level cases, so the defect waits for UAT.
- **Early signal**: tests only assert "the component exists" or "the binding name exists"; nobody ever simulated a real selection.
- **Correct handling**: extract "select → state update → display refresh" into a pure logic module with behavior-level cases; system tests click through in the real channel.
- **Owning discipline**: `SKILL.md` Stage 4 Value-flow-back discipline 4, Stage 5 step 3.

## FP-04 Selection never shows / a default is saved as if chosen

- **Symptom**: nothing changes on screen after selecting, so the user judges it "cannot enter"; or the saved record holds a default the user never picked; the edit page is blank or shows internal numeric codes.
- **Common misjudgement**: a small display issue, or a storage problem.
- **Real root cause**: the select handler updates the data model but not the derived data the view renders from; an empty-form default is written into the to-save data; editing does not echo original values; picker index and business id are not converted.
- **Early signal**: the view is rendered from an array that is never rebuilt; saved data contains values the user never tapped; an existing record opens blank.
- **Correct handling**: walk the value-flow-back breakpoint table in `ui-control-selection.md`; write behavior-level cases for every control family.
- **Owning discipline**: `SKILL.md` Stage 4 Value-flow-back discipline 1–3.

## FP-05 Mock unit tests are green, parsing the real output breaks

- **Symptom** (real case: a macOS desktop client): 44 unit tests green, while the real `smbutil view` output under a Chinese locale had `Disk` glued into the share name by column alignment, producing 7 malformed mount directories.
- **Common misjudgement**: tests passed, so it must be an environment difference; just tweak the message-cleaning function.
- **Real root cause**: every unit test used a fake process runner and a hand-written fixture; the system command's output under CJK wide characters and column alignment differs from the fixture; no real stdout sample was ever captured.
- **Early signal**: test doubles replace every external dependency of the main flow; the parser assumes splitting on spaces; no real command output sample exists in the repo.
- **Correct handling**: capture real output under the target language and encoding, run the main flow as a real-channel smoke and keep the stdout, then fix the parser against the real sample.
- **Owning discipline**: `SKILL.md` Stage 4 Runtime-channel discipline 4–5, Stage 5 Real-channel smoke discipline 1–2.

## FP-06 The traceability matrix cites evidence that does not exist

- **Symptom** (real case: the same macOS client): the matrix's "verification method" column read "smoke-verified / logic code / ConnectionStoreTests" — the test file did not exist and two Must requirements had never been implemented.
- **Common misjudgement**: the matrix is paperwork; filling every cell is enough.
- **Real root cause**: no rule that only locatable evidence counts, and no handling for "no evidence → move out of scope".
- **Early signal**: the evidence column is not a case ID / smoke ID / UAT item; "smoke-verified" and "logic code" repeat across rows; cited test files cannot be found in the repo.
- **Correct handling**: replace each row with evidence that really exists; if there is none, move the requirement out of scope and tell the user.
- **Owning discipline**: `SKILL.md` Stage 4 step 6, Stage 5 gate (Must requirements verification coverage 100%).

## FP-07 A long task freezes the UI

- **Symptom**: after clicking connect / import the window spins and stops responding; the user thinks it is broken and clicks repeatedly.
- **Common misjudgement**: change the copy, add a hint, blame the network.
- **Real root cause**: a long-running system command or file copy is called synchronously on the main thread; there is no background queue, no progress, no cancel.
- **Early signal**: the runtime-channel check table has no "threading & blocking" row; every call runs on the UI thread; no progress feedback anywhere.
- **Correct handling**: move the long work off the UI thread; show progress or allow cancel; add the threading row to the check table and measure it.
- **Owning discipline**: `SKILL.md` Stage 4 Runtime-channel discipline 4 (runtime-constraint table · threading & blocking).

## FP-08 Credentials / permissions break after re-signing or a new environment

- **Symptom**: after re-signing, the keychain no longer yields the password and the user must re-enter it every time; the file picker fails on first use or files cannot be saved.
- **Common misjudgement**: an account problem, or user error.
- **Real root cause**: ad-hoc re-signing leaves the keychain entry's ACL unmatched; the file picker never handled security-scoped access; the check table never listed permissions and signing.
- **Early signal**: works on the dev machine, fails with another build or another machine; neither the permission-denied nor the permission-allowed path was ever walked.
- **Correct handling**: confirm the "permissions & system resources" and "signing & distribution" rows of the runtime-constraint table, walk both the first-time denied and allowed paths, and check it still works after a restart.
- **Owning discipline**: `SKILL.md` Stage 4 Runtime-channel discipline 4 (runtime-constraint table · permissions / signing).

## FP-09 Version chain broken: two copies / constant version / swallowed errors

- **Symptom** (real case: the same macOS client): an unsigned `dist/` build coexists with an ad-hoc-signed `wb-` build; the version stays 1.0.0 forever; a failure only shows "connection failed" with no log.
- **Common misjudgement**: it works, that is enough; "friendlier errors" means rewriting the message.
- **Real root cause**: no single build script, a hand-copied signed copy; the version is never injected; catch blocks swallow the raw error with `try?`.
- **Early signal**: more than one delivery package; no way to tell which build is installed; no log file; a rewritten message is impossible to trace.
- **Correct handling**: one build script produces the one delivery package and signs it automatically; version and build time are visible; key failures keep the raw error (secrets redacted) in a log.
- **Owning discipline**: `SKILL.md` Stage 6 steps 1, 3 and the gate; `release-checklist.md` "Version and artifact consistency".

## FP-10 Wrong order of attribution: swapping sibling control forms

- **Symptom**: after "not clickable", date is swapped to time and then to selector; the symptom stays and new problems appear.
- **Common misjudgement**: the control choice must be wrong.
- **Real root cause**: it is a channel capability gap, not a form problem; swapping form cannot fix it and introduces the same class of new defects.
- **Early signal**: the same symptom fixed three times, each time with a different control; the user keeps saying "still no reaction when I tap".
- **Correct handling**: check the channel implementation first → build from basic components or switch to a verifiable channel → suspect business code last.
- **Owning discipline**: `SKILL.md` Stage 4 Runtime-channel discipline 2 and the handling order for "not clickable".

## FP-11 Docs stuck on an old build

- **Symptom** (real case: the same macOS client): the delivery doc still said 39 tests and UAT pending; five files were then changed and five tests added, and the doc was never updated.
- **Common misjudgement**: fix the features first and patch the docs at the end.
- **Real root cause**: no closing condition that docs must be updated whenever code or process changes, and no pre-delivery check that docs match the artifact.
- **Early signal**: the doc date is earlier than the last code change; numbers in the report do not match a fresh rerun.
- **Correct handling**: before delivery verify doc dates, numbers, and version agree with the artifact; update docs before delivering after any change.
- **Owning discipline**: `SKILL.md` Stage 6 step 4 and the gate.

## FP-12 Trading a "technical limitation" for a passing acceptance

- **Symptom**: a non-technical user reports "not clickable" and gets "that is a static-version limitation"; or a technical user hitting the same defect a second time only gets "fixed".
- **Common misjudgement**: once the limitation is explained, the user will accept it.
- **Real root cause**: a platform / channel constraint is treated as a cost the user should bear; the second occurrence of the same defect gets no root cause.
- **Early signal**: the acceptance record has no reviewer background tier; explanations mention "static version / preview channel / transpile"; the defect entry only says "fixed".
- **Correct handling**: use two sets of criteria by background; a non-technical reviewer fails it while any control is still unclickable; a technical reviewer gets the full root-cause chain on the second occurrence.
- **Owning discipline**: `SKILL.md` Stage 5 UAT and tiered criteria (`test-case-template.md` §5).

---

## Adding an entry

- A new failure pattern must state its **real source** (project / date) and **reproduction conditions**; entries without physical evidence are not accepted.
- IDs are append-only and never reused; keep the six-line card structure, do not turn it into prose.
- If a new entry needs a new rule, change the matching stage in `SKILL.md` first, then add the card and the index row here.
