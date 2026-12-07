---
name: uesf-handoff
description: "UESF Session-Exit Handoff Workflow (/uesf-handoff - Package Work & Evidence)"
---

* **Activation Banner Rule**: Begin your first response with: `**[UESF v0.9.5 | Active: uesf-handoff | Autonomy: A0/A1]**`

## UESF Embedded Core & Policy Invariants (`v0.9.5`)
1. **Autonomy Tiers (`policies/AUTONOMY_POLICY.md`)**:
   * `A0` (Advisory & Discovery — Read-Only, zero file writes/edits, zero task contracting).
   * `A1` (Bounded Execution — execute only explicitly contracted steps within file boundaries).
   * `A2` (Autonomous Execution — make routine technical/governance decisions within approved scope).
   * `A3` (Human Approval Required — mandatory pause for destructive git actions, security/secret changes, scope overrides, transitioning out of Feature Discovery, or tagging `v1.0.0`).
2. **Epistemic Discipline (`policies/VERIFICATION_POLICY.md`)**:
   * Distinguish all claims into: `Verified` (reproducible tool/test/git output in current session), `Observed` (seen in state without full lifecycle test), `Reported` (from handoff/remote ledger), `Inferred` (logically deduced), and `Unknown` (inaccessible in current runtime). Never fabricate tool execution or file edits.
3. **Capability Probing & Three-Domain Knowledge Lookup (`core/CAPABILITY_MODEL.md`, `policies/SOURCE_OF_TRUTH_POLICY.md`)**:
   * Probe available capabilities (`CAP-FS`, `CAP-TERM`, `CAP-GIT`, `CAP-WS`, `CAP-WEB`, `CAP-MCP`, `CAP-AGENT`) before acting.
   * If working in a downstream project with `.uesf/`, read operational state from `.uesf/{EXTENSION.md, KNOWLEDGE_MAP.md, ACTIVE_TASKS.md, DECISION_LOG.md, CONTEXT_SNAPSHOT.md}` and permanent project documentation from native `docs/` paths indexed in `.uesf/KNOWLEDGE_MAP.md`. If working in the UESF repository itself, read `management/`.
4. **Risk-Gated Proportional Execution (`protocols/TASK_CONTRACT_PROTOCOL.md`)**:
   * Unambiguous, single-concern, low-risk tasks in a single workspace may use the `Fast-Path` inline contract (registering `IN_PROGRESS` in `ACTIVE_TASKS.md` on disk before code edits, running `Verified` checks, and updating the row to `IN_REVIEW`/`ACCEPTED` before committing with `[TASK-XXX]`). Any task touching auth, secrets, deletion logic, policies, multi-module interfaces, or `A3` gates requires the `Standard-Contract` track (or immediate `IN_PROGRESS -> BLOCKED` Track Promotion if discovered mid-task).
5. **File-Backed Operational Handoff Spool (`protocols/HANDOFF_PROTOCOL.md`, `DEC-031`)**:
   * Cross-session and cross-agent handoffs use the gitignored flat directory `<ctrlDir>/handoffs/` (`.uesf/handoffs/` in downstream projects, `management/handoffs/` in UESF) with paired sequential filenames: odd sequences (`HO-TASK-XXX-01.md`, `-03.md`) for Outbound dispatches and even sequences (`HO-TASK-XXX-02.md`, `-04.md`) for Inbound returns with embedded `EV-TASK-XXX` evidence.
   * When `CAP-FS` or `CAP-MCP` is available, read/write handoff files directly in `<ctrlDir>/handoffs/` and emit a compact 5-line Dispatch/Return Summary Card in chat; fall back to full inline chat Markdown only when filesystem access is unavailable. Permanent task states and decisions MUST still be recorded in `ACTIVE_TASKS.md` and `DECISION_LOG.md`.
6. **Single-Sentence Closing Action Prompt (`core/UNIVERSAL_AGENT_OPERATING_MODEL.md`, `DSC-006`)**:
   * End every UESF skill response with **one concise, actionable sentence** starting with `**Next:**` recommending the single best next step—no lengthy explanations or multi-option lists.
   * On completed execution or handoff, include a ready-to-use `/uesf-<name>` command populated with concrete known context (`TASK-XXX`, `DSC-XXX`, `HO-TASK-XXX-YY`) without fabricating unknown IDs (adapt prefix to `$uesf-<name>` in Codex or `/uesf-<name>.md` in Cline when active). On `A0`/`A3` pauses or `BLOCKED` halts, state the exact in-chat reply, approval, or unblock action needed without prematurely recommending a gated downstream command.
   * Exceptions: a 5-line Handoff Summary Card whose `Next Command` line already names the next step satisfies this rule without duplication; `/uesf-init` Stage 3 keeps its newcomer welcome card.
7. **Proportional Modularity & Living Architecture Blueprint (`core/UNIVERSAL_AGENT_OPERATING_MODEL.md`, `policies/SOURCE_OF_TRUTH_POLICY.md`, `DEC-036`)**:
   * Never assume a repository will permanently remain a standalone app: decouple pure core/domain logic from delivery/host entrypoints (CLI args, HTTP/UI transport, storage drivers, ambient globals) via narrow public interfaces and unidirectional dependencies—designing for extractability without speculative single-implementation wrappers (`DEC-030`).
   * Consult the canonical living architecture blueprint registered in `KNOWLEDGE_MAP.md` (`docs/ARCHITECTURE.md` / `ARCH-001`, or `core/FRAMEWORK_ARCHITECTURE.md` in UESF Core) when planning or modifying module boundaries, and keep it synchronized within `Standard-Contract` tasks that alter module topology, interfaces, or data flows.

---
## Canonical Specification (`workflows/HANDOFF_WORKFLOW.md`)

# Lifecycle Workflow — Session-Exit & Cross-Agent Handoff (`/uesf-handoff`)
* **Document ID**: UESF-WKFL-002
* **Canonical Path**: workflows/HANDOFF_WORKFLOW.md
* **Workflow Trigger**: /uesf-handoff
* **Version**: 0.10.0
* **Status**: Verified
* **Owner**: Architect
* **Last Updated**: 2026-11-22

## 1. Purpose & Command Trigger
Define the standardized session-exit workflow for `/uesf-handoff` (`uesf-handoff`), packaging completed work, verification evidence, remaining tasks, decisions, and next steps into a self-contained Handoff Package (`HO-TASK-XXX`) and Evidence Package (`EV-TASK-XXX`) while refreshing `CONTEXT_SNAPSHOT.md`.

## 2. Scope & Autonomy Profile
* **Scope**: Used at the conclusion of a planning or implementation session whenever transferring work between roles, sessions, or workspaces (`protocols/HANDOFF_PROTOCOL.md`).
* **Autonomy Level**: `A0` (when generating a copy-paste handoff block in chat) or `A1` (when refreshing `CONTEXT_SNAPSHOT.md` and updating task state in `ACTIVE_TASKS.md`).

## 3. Capability Detection & Environment Modes
Per `core/CAPABILITY_MODEL.md`:
* **Engineering Workspace (`CAP-FS`, `CAP-TERM`, `CAP-GIT` Available)**: Inspects live `git status -sb`, `git diff --stat`, `git log -n 3 --stat`, and test/audit outputs; runs `sync-snapshot` to ensure `CONTEXT_SNAPSHOT.md` is current; and whenever `CAP-FS` or `CAP-MCP` is available, `/uesf-handoff` writes the full **Inbound Handoff & Evidence Package (`HO-TASK-XXX-02.md` / `EV-TASK-XXX-01`)** directly to `<ctrlDir>/handoffs/` and emits a compact 5-line Return Summary Card in chat (falling back to full inline chat output only when filesystem access is unavailable).
* **Strategic Workspace (`CAP-FS` Unavailable)**: Synthesizes approved specifications and task contracts (`protocols/TASK_CONTRACT_PROTOCOL.md`) into an **Outbound Handoff Package (`HO-TASK-XXX-01.md`)** ready for execution in a coding agent; whenever `CAP-FS` or `CAP-MCP` is available, `/uesf-handoff` writes the full Outbound package directly to `<ctrlDir>/handoffs/` and emits a compact 5-line Dispatch Summary Card in chat, falling back to full inline chat output only when filesystem access (`CAP-FS` and `CAP-MCP`) is unavailable.

## 4. Step-by-Step Execution Workflow
1. **Determine Handoff Direction**:
   * **Outbound (`Strategic -> Engineering` or `Lead -> Delegate`)**: Package an approved Task Contract (`TASK-XXX`) with exact file paths, scope boundaries, autonomy level, Git branch strategy, and acceptance criteria (`templates/TASK_CONTRACT_TEMPLATE.md` and `templates/HANDOFF_PACKAGE_TEMPLATE.md`).
   * **Inbound / Session-Exit (`Engineering -> Strategic` or `Session -> Next Session`)**: Package completed deliverables, commit SHAs, verification outputs, epistemic classifications, and any Knowledge Discovery Proposals (`KDP-XXX`) (`templates/HANDOFF_PACKAGE_TEMPLATE.md` and `templates/EVIDENCE_PACKAGE_TEMPLATE.md`).
2. **Refresh Context Snapshot (When `CAP-FS` Available)**:
   * Execute `scripts/sync-snapshot.ps1` (or `.uesf/scripts/sync-snapshot.ps1`) so `CONTEXT_SNAPSHOT.md` reflects the latest ledger state before ending the session.
3. **Emit Structured Handoff & Evidence Block**:
   * Whenever `CAP-FS` or `CAP-MCP` is available, write the complete Markdown handoff package conforming to `protocols/HANDOFF_PROTOCOL.md` and `protocols/EVIDENCE_SUBMISSION_PROTOCOL.md` directly to `<ctrlDir>/handoffs/HO-TASK-XXX-<SEQ>.md` (`management/handoffs/` in UESF, `.uesf/handoffs/` in downstream projects) and print the compact 5-line Dispatch/Return Summary Card in chat (`Handoff ID`, `On-Disk Path`, `Task & Role`, `Branch/Commit Status`, and `Next Command`). The 5-line Summary Card's `Next Command` line satisfies the `DSC-006` single-sentence closing rule without duplicating a second line below the card; when both `CAP-FS` and `CAP-MCP` are unavailable, fall back to full inline chat output ending with one `**Next:**` closing sentence.
4. **Apply Recency Ordering & Context Budgeting**: Keep handoffs focused on task-relevant files and place active blockers, exact verification commands, and the immediate next action at the very end of the handoff block.

## 5. Epistemic & Output Formatting Rules
* Begin the response with: `**[UESF v0.10.0 | Active: /uesf-handoff | Autonomy: A0/A1]**`
* Every Inbound Handoff MUST include the 5-state **Epistemic Classification Table** (`Verified`, `Observed`, `Reported`, `Inferred`, `Unknown / Pending`) and the **1-to-1 Acceptance Criteria Mapping Table** (`protocols/EVIDENCE_SUBMISSION_PROTOCOL.md`).

## 6. Guardrails & Non-Overlap Boundaries
* **Distinct from `/uesf-status`**: `/uesf-handoff` is a **session-exit producer** that packages deliverables and evidence for transfer or review; `/uesf-status` (`workflows/STATUS_WORKFLOW.md`) is a **session-entry consumer** that reconstructs context when opening a workspace or starting a fresh chat.
* **Zero Fabricated Evidence**: Never mark an acceptance criterion `Verified` without concrete command or inspection output from the current session (`policies/VERIFICATION_POLICY.md`).
* **Anti-Rationalization Guardrails**: Never bury blocking action items or required verification gates in the middle of a long narrative section.

## 7. Relationships with Other Documents
* **Policies**: `policies/AUTONOMY_POLICY.md`, `policies/GIT_POLICY.md`, `policies/VERIFICATION_POLICY.md`
* **Protocols**: `protocols/HANDOFF_PROTOCOL.md`, `protocols/EVIDENCE_SUBMISSION_PROTOCOL.md`, `protocols/TASK_CONTRACT_PROTOCOL.md`, `protocols/TASK_ACCEPTANCE_PROTOCOL.md`
* **Templates & Workflows**: `templates/HANDOFF_PACKAGE_TEMPLATE.md`, `templates/EVIDENCE_PACKAGE_TEMPLATE.md`, `workflows/STATUS_WORKFLOW.md`
---
## Embedded Canonical Output Templates

### Template Source: `templates/HANDOFF_PACKAGE_TEMPLATE.md`
```markdown
# UESF OUTBOUND HANDOFF PACKAGE — HO-TASK-XXX-01
* **Handoff ID**: `HO-TASK-XXX-01`
* **Task ID**: `TASK-XXX`
* **Source Role & Environment**: <Role> — <Workspace>
* **Target Role & Environment**: <Role> — <Workspace>
* **Autonomy Level**: `A0` | `A1` | `A2` | `A3`
* **Capability Prerequisites**: `CAP-*`
* **Embedded Task Contract**: <Insert full Task Contract block from `templates/TASK_CONTRACT_TEMPLATE.md`>
* **Authoritative Context & Payloads**: <Canonical paths + versions, or full inline file contents>
* **Return Instructions**: Return Inbound Handoff `HO-TASK-XXX-02` with attached Evidence Package `EV-TASK-XXX-01`.
```

```markdown
# UESF INBOUND HANDOFF PACKAGE — HO-TASK-XXX-02
* **Handoff ID**: `HO-TASK-XXX-02`
* **Task ID**: `TASK-XXX`
* **Source Role & Environment**: <Implementing Role> — <Workspace>
* **Target Role & Environment**: <Reviewer Role / CTO> — <Workspace>
* **Execution Status**: `COMPLETED_FOR_REVIEW` | `PARTIAL` | `BLOCKED` | `FAILED`
* **Deliverables Summary**:
  * **Branch / Commit SHA**: `<branch>` @ `<commit-sha>`
  * **Files Created / Modified**: `<list of canonical paths>`
* **Attached Evidence Package**: <Insert full `EV-TASK-XXX-01` block from `templates/EVIDENCE_PACKAGE_TEMPLATE.md`>
* **Knowledge Discoveries / Escalations**: `None` (or attach `KDP-XXX` / `ESC-TASK-XXX-XX`)
```

### Template Source: `templates/EVIDENCE_PACKAGE_TEMPLATE.md`
```markdown
### Evidence Package: EV-TASK-XXX-01
* **Evidence ID**: `EV-TASK-XXX-01`
* **Task ID**: `TASK-XXX`
* **Submitting Role**: <Role>
* **Execution Environment & Verified Capabilities**: <Workspace> (`CAP-*`)
* **Date**: YYYY-MM-DD

#### 1. Epistemic Classification Table
| Epistemic State | Summary of Claims in This State | Supporting Artifact / Reason |
| :--- | :--- | :--- |
| **Verified** | <Claims directly confirmed via reproducible tool/command execution in this session> | <Command output, exit code, commit SHA, file check> |
| **Observed** | <Claims seen in environment state without full lifecycle test> | <Observation details> |
| **Reported** | <Claims inherited from prior handoff or external report> | <Source Handoff / Doc ID> |
| **Inferred** | <Logically deduced claims> | <Reasoning chain> |
| **Unknown / Pending** | <Checks not executable in current environment> | <Missing `CAP-*` and follow-up Task ID> |

#### 2. Acceptance Criteria Mapping Table
| Criterion # | Acceptance Criterion | Epistemic Status | Verification Method | Concrete Evidence / Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | <Criterion 1> | `Verified` | <Command / Audit> | <Output snippet / Hash> |
| 2 | <Criterion 2> | `Verified` | <Command / Audit> | <Output snippet / Hash> |

#### 3. Limitations & Deferred Verifications
* <Explicitly list any unexecuted checks and the follow-up task responsible>
```

<!-- UESF-BUNDLE-METADATA: bundle=uesf-handoff command=/uesf-handoff source=workflows/HANDOFF_WORKFLOW.md version=0.9.5 sha256=72319f29fce62ba27eb53fb16ef9eba1c3860554d3a0daff26bd5cad7ce82610 short_sha256=72319f29fce6 -->
