# Release checklist & delivery doc pack template

Used in Stage 6 "publish & deliver": pre-release checks, version and artifact consistency, release method, post-release verification, and doc pack templates.

> **Rules are in SKILL.md**: the release requirements and confirmation gate are defined in Stage 6 of `SKILL.md`; this file only provides checklists, the consistency table, and templates, and does not restate rules.

## Pre-release checklist

| Category | Check item |
|----------|------------|
| Function | The core main flow runs through, no blocking defects |
| Interaction | Structurable data is all entered via controls, no "hand-type in a fixed format" text boxes; font size, tap area, defaults, and error messages fit the user persona; each control's "select → display → save" loop is verified with behavior-level cases; **every control has been clicked through in the channel the user actually uses** (against `ui-control-selection.md`'s self-check list) |
| Runtime channel | **The runtime-channel capability check table is on disk (control interaction table + runtime-constraint table)**; channel-unsupported components are built from basic components; all five runtime-constraint categories (threading & blocking, permissions & system resources, signing & distribution, real system-command output, dependency & version matrix) have conclusions; unverifiable items are stated in the delivery notes and tests are not claimed as passed |
| Code | No obvious debug leftovers, hard-coded secrets, or TODO placeholders |
| Config | Secrets/paths use config or environment variables, no real sensitive info |
| Security | Don't leak internal org names, real place/road names, budgets, or local paths |
| Docs | The delivery doc pack is on disk (usage guide / deployment & environment / test report / requirement list archive), content consistent with the actual artifact |
| Requirements | The archived requirement list contains business semantics only; control and format claims are stripped and recorded; every Must requirement in the traceability matrix points to a real existing case or smoke evidence, verification status is truthful, and moved-out items were told to the user |
| Evidence | **Real-channel smoke records and raw output are on disk**; if any unverified item exists, the report conclusion says "unverified", not "pass / releasable" |
| Version | The version number agrees everywhere, the delivery package is unique (one build script produces and signs it), and the version and build time are visible in the app or package (see the next section) |
| Diagnostics | Key failures keep the raw error (secrets redacted) and write a log file or copyable diagnostics; no rewritten phrasing or empty catch covering the original |
| Backup | Version records exist; can roll back to the last working state |

## Version & artifact consistency (mandatory check before delivery)

| Check | Requirement |
|-------|-------------|
| Version number agrees everywhere | Same version in: skill frontmatter / `Info.plist` or `package.json` / visible in the app / README / CHANGELOG / deliverable filename; any place left unchanged counts as inconsistent |
| Unique delivery package | **One build script** produces the one and only delivery package and signs it automatically; no "build-script artifact A + hand-copied signed copy B" pair |
| Build info inspectable | Version number, build time, source hash or commit visible inside the package or app, so the user can confirm which version they hold |
| Errors diagnosable | Key failure paths keep the **raw error** (secrets like passwords redacted) and write a log file, or offer copyable diagnostics in the UI; never cover the original with rewritten business phrasing |
| Failures not swallowed | No empty catch / `try?` / default value silently swallowing errors; failures need a readable reason and next step |
| Usage guide has version guidance | Says "how to confirm which version you have" and where the log is (plain everyday language, no jargon) |

## Choosing the release method

| Scenario | Method | Note |
|----------|--------|------|
| The user uses it on their own machine | Local run, give the start command | **Default exit**: local delivery, no public internet |
| Formal deployment needed | Package-deploy to the target environment | The target environment must be confirmed with the user first; no pre-assumed server / cloud / intranet |
| Share a link for others to access | Publish as an online app (via the "publish as app" capability) | Only when the user explicitly needs an online link |

## Post-release smoke verification

After release, walk at least the critical path once and confirm:

- The software starts / is accessible
- Core functions work
- The user can operate by following the usage guide
- The main flow is walked from a non-technical perspective, completable with no jargon or format knowledge
- Click through each control in the target runtime channel: open → select → UI updates immediately → reopen doesn't lose → edit echoes → saved data is correct (value-flow-back + channel smoke)
- The start command and test run command in the doc pack actually execute successfully
- Compare the version number / build time on the delivery package to confirm the user has this build (not an older copy among two)
- Re-run the critical path against the Stage 5 real-channel smoke records; the result matches the report

## Delivery doc pack (must be on disk, delivered with the release artifact)

Not just a paragraph in chat. Write at least these 4 files to disk, in the same directory as the release artifact (e.g. `docs/`); after code or process changes, update the docs before delivery as Stage 6 of SKILL.md requires.

| File | Audience | Must contain |
|------|----------|--------------|
| `Usage guide` | End user (non-technical by default) | What the software is for, how to start/access, core operation steps, common questions; **only says "click where, what happens," no explaining static version / cloud hosting / preview channel** |
| `Deployment & environment notes` | Ops / later maintainers | Environment and dependencies, config items, start command, test run command, backup and rollback |
| `Test report` | User / acceptor | The Stage 5 comprehensive test report (coverage, per-layer pass rates, defect statistics, residual issues, release recommendation) |
| `Requirement list archive` | User / acceptor | Requirement list (business semantics only), success criteria, requirements traceability matrix, fake-requirement drop record, implementation-claim stripping record |

### Usage guide template

```
## Usage guide
- What it is: one sentence on what the software does
- How to start/access: the specific command or link
- How to use: core operation steps
- How to confirm which version you have: where the version / build time is visible in the UI
- Where to check when something goes wrong: log file location or the entry to copy diagnostics
- Common questions:
  1. ...
  2. ...
```

### Deployment & environment notes template

```
## Deployment & environment notes
- Runtime environment:
- Dependencies and installation:
- Config items / environment variables:
- Start command:
- Test run command:
- Version and build info: version / build time / source hash or commit / the single build script
- Log location and diagnostics:
- Backup and rollback:
```

### Test report & requirement list

Directly archive the Stage 5 comprehensive test report, Stage 1's requirement list and traceability matrix, and the implementation-claim stripping record, keeping the original content — don't rewrite.

**On-disk verification**: before delivery, actually execute the start / test commands in the docs one by one and confirm the user can operate by following the guide; if the docs don't match the actual artifact, the gate is not passed.

**Gate**: follow the Stage 6 confirmation gate in SKILL.md; in addition, delivery does not pass if the commands in the docs fail to execute or the docs do not match the actual artifact.

> Note: the rows "Interaction", "Runtime channel", "Requirements", "Evidence", "Version", and "Diagnostics" correspond to the Stage 4/5/6 disciplines in SKILL.md and the record templates in `ui-control-selection.md` / `requirement-mining.md` / `test-case-template.md`; fill the table against those records.
