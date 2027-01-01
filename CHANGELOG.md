# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.1] - 2027-01-01

WorkBuddy marketplace metadata. No workflow or rule changes.

### Added

- **Marketplace frontmatter fields.** Both `SKILL.md` files now carry the top-level `display_name`, `display_name_en`, `author`, and `examples_zh` / `examples_en` (three items each) that the WorkBuddy open platform reads when publishing a skill. The platform only looks at these top-level keys and does not read `name_zh` / `displayName` / `metadata.display_name`, so the v1.3.0 upload was rejected with "missing display_name / display_name_en".
- `scripts/check_skill.py` CHK-01 now requires `display_name`, `display_name_en`, and `author` in both frontmatters, confirms `display_name` / `display_name_en` match `name_zh` / `name_en`, and validates that `examples_zh` / `examples_en` are single-line lists of 1-3 non-empty strings.

### Changed

- `version` bumped to **1.3.1**.

## [1.3.0] - 2026-12-31

Trigger boundaries, a lightweight fast path, a failure-pattern library, and a self-test baseline (S-01, S-03, S-04, S-05, S-06).

### Added

- **Scope boundary and counter-examples (S-04).** "When to use" becomes "When to use and when not to": one-off data scripts, single-point bug fixes in an existing system, fixed PRDs, and pure documents are named as non-applicable, with a counter-example table saying what to do instead. The frontmatter description carries the boundary so the skill stops firing where it does not fit.
- **Lightweight mode (S-05).** For a small request meeting all four conditions (single requester who is also the only user, single function, no external accounts or payments, requirements already clear), Stages 1–3 merge into one lightweight requirement sheet confirmed once. The Stage 4–6 floors are not lifted: control selection, value flow-back, runtime-channel check, real-channel smoke, Must 100% evidenced, and one versioned delivery package stay; the triggers to escalate back to the full mode are listed.
- **Failure-pattern library (S-03).** New `references/failure-patterns.md` holds 12 cards (FP-01–FP-12) distilled from real rework records: duplicate stage output, controls not clickable, green static assertions, value not flowing back, mock-only tests passing while real output misparses, traceability citing non-existent tests, UI-thread freezes, keychain/permission failures after re-signing, broken version chains, wrong attribution order, stale docs, and trading a technical limitation for a pass. Stages 4–6 point to it when the same symptom keeps returning.
- **Self-test baseline and prompt consistency checker (S-01 + S-06).** New zero-dependency `scripts/check_skill.py` with 13 checks: frontmatter fields and version; six stages and named disciplines; references inventory and listing; prompt iron rules present and numbered; iron rules identical across the three platforms except 5/6/10; rule-anchor coverage in every prompt; ZH/EN prompt parity; README version and single-source table; CHANGELOG entry; expert pack and marketplace versions; installed copies; packaged artifacts; and Markdown hygiene. `--only prompts` runs the S-06 prompt consistency checks alone.
- Iron rule 16 added to all six prompts (lightweight mode only when all four conditions hold; the control, verification, and version floors stay).
- README (both languages) documents the boundary, the lightweight mode, the failure-pattern library, and the check script.

### Changed

- Frontmatter `description` / `description_zh` / `description_en` in both `SKILL.md` files state the "not for one-off scripts or single-point fixes" boundary.
- `version` bumped to **1.3.0**.

## [1.2.0] - 2026-12-30

Rule deduplication and a single source of truth (S-02). No behavior change intended: every rule that existed in 1.1.0 is still in force, but each is now written once in its owning file.

### Changed

- **Rules live only in `SKILL.md`.** A "File roles (single source of truth)" note at the top states that `SKILL.md` is the only place where rules, disciplines, and gates are defined; `references/` only provides decision tables, check tables, templates, checklists, and case notes and points back to the matching stage in `SKILL.md`; `prompts/` are standalone condensed editions that defer to `SKILL.md`; README and the expert description define no rules.
- **`references/` trimmed of restated rules.** `ui-control-selection.md` drops the "why this guide exists" rationale, the duplicated default-assumption / boundary paragraphs, the rule-style paragraphs around the check tables, the value-flow-back criteria paragraph, and the "Connection to the six stages" table (keeping the decision table, both check-table templates, breakpoint table, anti-patterns, self-check list, and case notes). `test-case-template.md` drops duplicated rule paragraphs in §3.1–§3.3 and the report gate paragraph, and removes value-flow-back rows from §3.2 that duplicated §3.1; coverage numbers now point to Stage 5 of `SKILL.md`. `release-checklist.md`, `requirement-mining.md`, and `interview-design.md` replace restated rules and gates with pointers to the owning stage.
- **`SKILL.md` de-duplicated internally.** The three-layer root-cause block, the duplicated UAT two-track bullets (now owned by `test-case-template.md` §5), the duplicated delivery doc pack list (owned by `release-checklist.md`), the repeated RTM truthfulness list (owned by `requirement-mining.md`), and repeated gate wording are reduced to one-line rules plus references. Stage 4/5/6 gates keep every check item; only the repeated explanation was removed.
- **Prompts.** The Iron rules section in all three prompts is now a one-line-per-rule index pointing to the stage section where the full text lives, instead of restating the same rules; the duplicated value-flow-back chain in the Stage 5 paragraph is reduced to a pointer. Each prompt now declares itself a standalone condensed edition subordinate to `SKILL.md`.
- **README and expert prompt.** The feature list (both languages) and the expert agent prompt are shortened to capability descriptions; a "Single source of truth for rules" table is added to the README.
- `version` in `SKILL.md` frontmatter bumped to **1.2.0**.

## [1.1.0] - 2026-12-30

Hardening the "done" gates after a real UAT failure loop: the software passed unit tests while real-usage bugs kept coming back. Four changes make "passed" mean something that can be verified, and three of them hinge on honesty toward non-technical users.

### Added

- **Real-channel smoke gate (S-07).** Unit tests, pure-logic cases and mocks passing does not prove the software works on the user's side. Before UAT, every user-visible main flow must run once in the **real target environment** (real device / OS, network and account, file picker and permission prompts, keychain or credentials, system commands) with raw output kept as evidence. Mocks and hand-written samples are supplementary only. New `references/test-case-template.md` §3.3 with the SM-xxx smoke record table.
- **Honesty principle.** When the real environment is unavailable (no real device, device, account or network), it is forbidden to mark the item "pass" or to conclude "tests passed / releasable." Mark it **unverified** and tell the user gently in plain everyday language (no "smoke test / channel / mock / case" jargon), explaining how they can check it and what you will do if it fails. User acceptance of risk may be recorded, but the conclusion stays "unverified."
- **Traceability authenticity (S-08).** The requirements traceability matrix gains verification method / verification status / evidence location columns. Only locatable evidence is allowed (case ID, smoke ID, UAT item); "smoke-verified", "logic code", "manually reviewed" are forbidden and every cited test file or case ID must exist. Every Must requirement needs a passing executable case or real-channel smoke record; otherwise it is moved out of scope and the user told. Must-requirement verification coverage must be **100%**, reported as verified / unverified / moved-out lists. Defect records gain found / fix / re-test version and source, plus a closing rule: the same symptom a second time is marked "not fixed (reproduced)" and cannot be closed by changing only the surface symptom.
- **Runtime-constraint check table (S-09).** `references/ui-control-selection.md` now requires two tables: the control interaction table plus a runtime-constraint table covering five fixed categories — threading and blocking model, permissions and system resources, signing and distribution, real output of external commands or system APIs (raw sample in the target language and encoding), and dependency reachability plus target-environment version matrix. Conclusions must not stop at "native controls are all supported" and must attach a measured record or raw sample. New anti-patterns 13–15 and self-check items; §3.2 gains runtime click-through rows (responsive UI during long tasks, permission denied/allowed paths, credentials after restart, real command output).
- **Artifact version chain & diagnostics (S-10).** `references/release-checklist.md` adds a "version & artifact consistency" section: version number agrees in all agreed places, one build script produces the only delivery package and signs it automatically (no hand-copied signed copy), version and build time visible in the app or package, key failures keep the raw error (secrets redacted) in a log or copyable diagnostics, no swallowed errors. The usage guide gains "how to confirm which version you have" and "where the log is"; the test report §1 records version, build number, deliverable filename/hash and build time. Stage 6 gate blocks delivery if any of the three is missing.
- **Frontmatter adapted for the app display name (the interim 1.0.4.1 change submitted to the Xiaohuanxiong OPC contest).** `SKILL.md` frontmatter now uses `name_zh`, `name_en` and `displayName` (the field the app actually reads for the Chinese name); the previously added top-level `display_name`, `display_name_zh`, `display_name_en` are removed to avoid confusion. The `metadata:` block is unchanged (`display_name` / `display_description` still drive Doubao's display, and `description` remains Chinese).

### Changed

- `SKILL.md` Stage 4 gate, Stage 5 gate and Stage 6 gate updated for the above; the three Chinese prompts, three English prompts and the expert agent prompt carry the same rules (iron rules 12–15 added).
- Chinese and English `README.md`, the Chinese source package and the GitHub repository mirror are kept in sync.
- `version` in `SKILL.md` frontmatter bumped to **1.1.0**.

## [1.0.4] - 2026-12-19

### Fixed

- Stage 1 requirement confirmation could be printed twice in one turn (e.g. two identical "一、项目范围（最终锁定版）" blocks). The skill asked for the Stage 1 output and then asked to "restate" it at the confirmation gate, while the interview flow also asked for a restate-and-confirm after every step and every round — the model executed all of them and pasted the same list again.
- Added a **no-duplicate output discipline** to `SKILL.md`: a stage's output is written once; the confirmation gate presents that same output instead of writing a second restatement; revisions output only what changed; never post a draft and a "final version" in the same turn.
- Stage 1 output is now named the **Requirements Confirmation Sheet** (written once, output only once); the gate wording in `SKILL.md`, `references/requirement-mining.md` and `references/interview-design.md` no longer asks for a second restatement, and per-step / per-round confirmations restate only what is new or changed.
- The same wording is synced to the three prompts, the expert agent prompt and the Chinese source package.

### Changed

- `version` in `SKILL.md` frontmatter bumped to **1.0.4**.

## [1.0.3] - 2026-12-16

### Changed

- `description` in `SKILL.md` frontmatter is now Chinese (same text as `description_zh`). The Doubao desktop client showed an English description on local installs and in the cloud because it reads `description` / `description_en`; `description_en` keeps the English text for English tools.
- `version` in `SKILL.md` frontmatter bumped to **1.0.3**.

## [1.0.2] - 2026-12-16

### Added

- `metadata.display_name` / `metadata.display_description` in `SKILL.md` frontmatter, following the Doubao Skills spec. The Doubao desktop client shows the skill as **AI原生软件设计师** instead of the Title-Cased name (`Ai Native Software Maker`).

### Changed

- `version` in `SKILL.md` frontmatter bumped to **1.0.2** to match the release tag.

## [1.0.1] - 2026-12-16

### Changed

- Doubao wording aligned with the desktop app's two entry points: the **"New Work Task" mode (新工作任务)** loads the full skill package (SKILL.md + six references); the **"New Chat" mode (新对话)** pastes `prompts/doubao-prompt.md`. Updated the compatibility matrix, import instructions (Method 2) and the Doubao prompt scope lines.
- `SKILL.md` frontmatter now carries `display_name`, `display_name_zh`, `display_name_en`, `version`, `description_zh` and `description_en`, matching the WorkBuddy package-upload fields.
- Chinese display name set to **AI原生软件设计师** (English: AI-Native Software Designer).
- `version` in `SKILL.md` frontmatter bumped to **1.0.1** to match the release tag.

## [1.0.0] - 2026-12-13

First public release.

### Added

- **Six-stage delivery workflow** with a confirmation gate at the end of every stage: requirements → current process (AS-IS) → AI-native optimization (TO-BE) → code & test cases → software testing → publish & deliver.
- **`references/` — six method documents** (~21k characters), loaded progressively:
  - `interview-design.md` — four-step interview funnel, fake-requirement identification (cost / scenario / value), implementation-claim rewriting
  - `requirement-mining.md` — questioning toolkit and output templates
  - `ai-native-principles.md` — AI-native process optimization principles and anti-patterns
  - `ui-control-selection.md` — control selection, value-flow-back discipline, runtime-channel check, coding self-check list
  - `test-case-template.md` — five-layer test system, tiered UAT checklist, defect record template
  - `release-checklist.md` — release checklist and delivery doc pack template
- **Prompt editions split by runtime capability:**
  - `prompts/doubao-prompt.md`, `prompts/qwen-prompt.md` — chat-environment editions. The AI returns complete code plus run commands; you execute them and paste results back. Delivery artefacts are carried in documents and tables.
  - `prompts/local-agent-prompt.md` — local-execution edition, for agents that write to disk and run tests themselves but have no skills directory.
- **Compatibility matrix and per-tool import instructions** covering WorkBuddy, Claude Code, GitHub Copilot, Trae, Cursor and Codex CLI (skills-capable), plus Doubao, Qwen Office and ChatGPT (prompt-only).
- Trae-specific import guidance: upload a zip or copy into `.trae/skills/`; the three-field Create Skill form drops all six reference files.
- Note on shared skill directories: `~/.claude/skills/` is read by both Claude Code and GitHub Copilot; `.agents/skills/` is the cross-tool open-standard directory read by Copilot, Trae and Codex.

### Notes

- The prompt editions carry roughly 12% of the method. They exist for environments with no skills directory — installing the folder is always the higher-fidelity path.
- Licensed under MIT.
