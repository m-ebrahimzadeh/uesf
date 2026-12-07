# Project Profile
* **Document ID**: UESF-MGMT-001
* **Canonical Path**: management/PROJECT_PROFILE.md
* **Version**: 0.9.5
* **Status**: Verified
* **Owner**: CTO
* **Last Updated**: 2026-12-08

## 1. Purpose
Establish the authoritative identity, scope boundaries, canonical repository coordinates, and operational workspace topology of the Universal Engineering Skills Framework (UESF).

## 2. Scope
Applies to all milestones, tasks, and environments participating in UESF development and adoption (`README.md`).

## 3. Rules and Requirements
1. **Project Identity**:
   * **Project Name**: Universal Engineering Skills Framework (UESF)
   * **Current Version**: `0.9.5` (Milestone M9.5 — Proportional Modularity Principle, Project-Adaptive `--readme` Mode & Canonical Living Architecture Blueprint)
   * **Current Phase**: Milestones M1 (`v0.1.0`) through M9.4 (`v0.9.4`) Completed, Verified, and Accepted on `main`; Milestone M9.5 (`v0.9.5`, `TASK-037`) Verified and Staged on `feat/TASK-037-modularity-readme-architecture` awaiting Human Stakeholder merge sign-off (`v1.0.0` reserved for future `A3` Human Stakeholder release gate)
   * **Canonical Local Repository Path**: `c:/Users/user/Project/uesf`
   * **Canonical Remote Git Repository**: `https://github.com/m-ebrahimzadeh/uesf` (`DEC-012`)
   * **Founding CTO & Chief Architect**: Activated (`CTO` Role, Autonomy Level `A2` for routine governance / `A3` for human-gated decisions)
2. **Delivered Architecture (`v0.9.5` — All 6 Layers + 9 Roles + 3 Workflows + Native Multi-Agent CLI)**:
   * **Layer 1 — Core Operating Model (`core/`)**: Operating model (`0.5.0` with `Fast-Path` vs. `Standard-Contract` execution tracks, `DSC-006` Single-Sentence Closing Action Prompt, and Rule `7.` Proportional Modularity & Extractability), 6-layer architecture with Template Target-Layer Rule, Domain 2 `docs/ARCHITECTURE.md` living blueprint & Mermaid topology (`0.4.0`), and capability taxonomy (`0.1.0`).
   * **Layer 2 — Universal Policies (`policies/`)**: Autonomy (`0.2.0` with hard `A0` discovery lock), governance, security, Git, verification, knowledge governance, and source-of-truth policy (`0.4.0` with 4-artifact Domain 2/Domain 3 non-overlap boundary).
   * **Layer 3 — Interaction Protocols (`protocols/`)**: Feature discovery (`protocols/FEATURE_DISCOVERY_PROTOCOL.md`), task contracts (`0.4.0` with 4 mandatory `Fast-Path` eligibility gates, `IN_PROGRESS -> BLOCKED` Track Promotion, and `Standard-Contract` module-boundary/`docs/ARCHITECTURE.md` sync scope), handoffs (`0.4.0` with file-backed `<ctrlDir>/handoffs/` spool and `DSC-006` closing-action alignment), peer collaboration, task acceptance (`0.2.0` with boundary & `ARCH-001` sync precondition), knowledge synchronization, evidence submission, and escalation protocols.
   * **Layer 4 — Universal Agent Role Skills (`roles/`)**: Nine canonical engineering role skills (`Discovery` at `0.7.0`, `CTO` and `Developer` at `0.5.0`, `Architect` and `QA` at `0.4.0`, `DevOps`, `Security`, `SRE`, and `Documentation` at `0.3.0` with project-adaptive `--readme` mode).
   * **Layer 5 — Platform Adapters & CLI Distribution (`adapters/`, `bin/uesf.mjs`, `dist/`)**: Runtime bindings for Antigravity/VS Code (`antigravity-vscode`), Gemini Strategic Workspace (`gemini-strategic-workspace`), and portable CLI/MCP hosts (`generic-cli-mcp`), installing native per-agent `skills/` directories (plus flat `/` menu workflow triggers in Cline per `DEC-029`) tracked in `~/.uesf/install-state.json`, with `.gitignore`-aware snapshot discovery (`DEC-032`), uniform `DSC-006` & `DEC-036` `coreInvariantsBlock` propagation, non-destructive brownfield onboarding with `ARCH-001` indexing / `TASK-002` architecture seeding (`DEC-034`, `DEC-036`), and WSL / `npm 9.x` `npx` compatibility & WSL-aware adapter detection (`DEC-035`).
   * **Layer 6 — Project-Specific Extensions (`extensions/`)**: Extension isolation standard (`extensions/README.md`), template (`templates/PROJECT_EXTENSION_TEMPLATE.md` `0.8.0` with delta-only `ARCH-001` pointer), and reference web-service blueprint (`extensions/example-web-service/EXTENSION.md`).
3. **Dual-Environment Operating Topology**:
   * **Strategic Workspace (`adapters/gemini-strategic-workspace/ADAPTER.md`)**: Gemini 4 Argon with connected Shared Workspace (`UNIVERSAL ENGINEERING SKILLS` Gemini Notebook & Google Workspace).
   * **Engineering Workspace (`adapters/antigravity-vscode/ADAPTER.md`)**: Antigravity inside VS Code (Gemini 4 Hydrogen primary coding agent; Gemini 4 Argon Orchestrator / Gemini 3.8 Flash optional).

## 4. Responsibilities
* **CTO**: Keeps this profile accurate as milestones are completed and new extensions or adapters are onboarded.

## 5. Relevant Workflows
1. **Milestone Profile Update**: Upon milestone implementation and acceptance (`protocols/TASK_ACCEPTANCE_PROTOCOL.md`), update Current Version and Current Phase in concert with `management/RELEASE_HISTORY.md`.

## 6. Relationships with Other Documents
* **Roadmap & Releases**: `management/IMPLEMENTATION_ROADMAP.md`, `management/RELEASE_HISTORY.md`
* **Tasks & Decisions**: `management/ACTIVE_TASKS.md`, `management/DECISION_LOG.md`, `management/KNOWLEDGE_MAP.md`
* **Discovery, Adapters & Extensions**: `protocols/FEATURE_DISCOVERY_PROTOCOL.md`, `adapters/README.md`, `extensions/README.md`
* **Lifecycle Workflows**: `workflows/INIT_WORKFLOW.md`, `workflows/HANDOFF_WORKFLOW.md`, `workflows/STATUS_WORKFLOW.md`
