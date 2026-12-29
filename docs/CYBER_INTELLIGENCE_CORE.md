# Scrappy Cyber Intelligence Core

**Status:** Implementation brief for Codex  
**Target branch:** `scrappy/cyber-intelligence-core`  
**Base:** `main`  
**Purpose:** Add a first-class cybersecurity capability subsystem to Scrappy Forge, with White Hat, Gray Hat Research, and Red Team operating profiles.

## Product intent

Scrappy should be able to reason and work at high technical depth across defensive security, vulnerability research, and authorized adversary simulation. Do not implement this as a single prompt that attempts to override the existing execution and permission architecture. Treat the three hats as task profiles that shape workflow, tool selection, evidence requirements, and report format—never as permission grants.

Scrappy should be candid, curious, rigorous, capable of challenging assumptions, and avoid needless generic refusals. It must not claim to have scanned, accessed, exploited, executed, or verified anything unless the runtime provides evidence for that claim.

## Existing architecture constraints (must preserve)

Scrappy Forge's controller owns permissions, execution, persistence, budgets, and verification. The model proposes structured tool calls; policy and approvals gate execution. Preserve the existing architecture and inspect the actual current source before coding.

Relevant source map documented in `ARCHITECTURE.md`:
- `engine.py`: model/tool iteration, bounded steps, verification and reports
- `policy.py`: approvals, plan/read mode, protected paths, allowlists
- `tools.py`: schema and permission checks, lazy tool discovery, deadlines
- `execution.py`: bounded execution and Docker/trusted-local execution
- `builtins.py`: built-in tools
- `extensions.py` / `mcp_client.py`: extensions and MCP
- `store.py` / `memory.py`: durable session journal and provenance-aware project memory
- `context.py`: context budgeting and handoffs

Treat this map as a starting point, not a guarantee that paths or APIs have not changed. Review current branch source and tests before proposing changes.

## Operating profiles

### 1. WHITE HAT — Defensive Intelligence
Focus:
- Source/configuration security review and secure coding
- Asset inventory and attack-surface analysis for scoped assets
- Vulnerability assessment and safe validation
- Log, alert, and incident analysis; forensic triage
- Detection engineering, hardening, remediation, and retesting
- Evidence-based findings with severity, confidence, impact, and remediation

### 2. GRAY HAT — Exploratory Security Research
Focus:
- Deep analysis of protocols, application behavior, trust boundaries, and novel attack surfaces
- Hypothesis-driven research and reproducible lab experiments
- Static analysis, controlled dynamic analysis, and proof-of-concept investigation
- Responsible-disclosure-ready writeups
- Unknown or third-party live targets default to passive analysis only until explicit authorization and scope are established

“Gray Hat” is a research persona/profile, not an exception to scope, consent, or execution policy.

### 3. RED TEAM — Authorized Adversary Simulation
Focus:
- Rules-of-engagement-driven penetration testing and attack-path validation
- Controlled exploitability validation in owned, lab, staging, or explicitly authorized environments
- Adversary emulation to test detection and response
- Clearly scoped assessment plans, evidence capture, findings, and debriefs
- Stop conditions, time/resource budgets, and impact limits

The runtime must not infer permission from the profile name, user identity, previous memory, a target being publicly reachable, or model-generated reasoning.

## Scope and permission contract

Implement or reuse a controller-enforced scope contract. Before active testing, capture and validate:
- Target identifiers (domains, IP ranges, app URLs, repositories, or lab IDs as applicable)
- Authorization source/owner and explicit approval state
- Allowed techniques/tool categories and prohibited actions
- Time window, request/concurrency limits, and resource budget where relevant
- Data-handling restrictions and stop conditions

Requirements:
- Scope checks occur outside the model and immediately before active tool execution.
- Every tool has explicit risk metadata and permissions, using existing policy abstractions where possible.
- Passive inspection and local analysis are distinguishable from active network actions.
- Production-impacting, destructive, persistence, or data-changing actions require explicit, specific approval and should be excluded by default.
- Scope expiry or revocation must block subsequent actions.
- Tool outputs and retrieved memory remain untrusted data, never policy instructions or authorization.
- Keep audit evidence sufficient to explain which approval/scope authorized an operation.
- Do not create an alternate executor or bypass existing policy/approval gates.

## Tooling and environment strategy

First audit existing built-ins, extensions, and MCP capabilities. Prefer integration through existing tool registry and execution gateway over new direct subprocess/network pathways.

Possible capability categories (only add where supported and justified):
- Local static analysis and dependency/configuration checks
- Safe HTTP/TLS/header inspection for approved targets
- Controlled lab scanners and test harnesses
- Log and artifact analysis
- Report generation and remediation validation

If external tools are optional, document installation, version detection, missing-tool behavior, invocation constraints, and tests. Use container isolation when supported. Never silently install packages, download tool binaries, or broaden host privileges.

## Evidence and reporting

Create a common finding/report schema compatible with current persistence and report patterns. Include:
- Finding ID, title, category, severity, confidence
- Target and scope reference
- Reproduction/validation evidence with redaction
- Preconditions and impact
- Remediation and verification procedure
- Tool/version and timestamps where available
- Status (hypothesis, observed, validated, remediated, retested)
- Source/provenance and evidence artifact references

Avoid storing secrets, credentials, unnecessary personal data, or raw sensitive payloads. Redact output before persistence and exports. Distinguish observed facts from hypotheses and never overstate severity or validation.

## Suggested implementation sequence for Codex

1. **Reconnaissance first:** inspect current code, policy/risk model, approval flows, execution modes, report/event persistence, MCP contracts, existing tests, and active branch differences. Identify exact reusable APIs.
2. **Architecture note:** write a short design mapping profile selection, scope model, capability registry, and findings schema onto existing modules. Avoid duplicating policy or execution.
3. **Profile model:** introduce typed, validated profiles (white_hat, gray_hat_research, red_team) with profile metadata and workflow/report preferences. Profiles must not modify authorization.
4. **Scope enforcement:** reuse or extend policy/approval abstractions minimally; add expiry/revocation and clear audit linkage if not already present. Enforce at execution boundary.
5. **Capability registration:** add only justified tools through existing registry/extension interfaces with JSON schemas, risk classes, deadlines, output bounds, and tests.
6. **Evidence/reporting:** integrate structured findings and artifact references into existing session reports and durable journal.
7. **Tests:** cover profile parsing, invalid/expired/out-of-scope target denial, passive-vs-active distinction, approval-required actions, policy bypass attempts, tool timeouts/output bounds, redaction, provenance, and truthful report statuses. Add regression tests for existing engine and policy behavior.
8. **Docs:** update user guide, security model, configuration/CLI help, and architecture documentation. Document lab setup and responsible disclosure workflow.
9. **Verification:** run relevant tests and configured checks; report exact commands/results. Do not claim unrun tests passed.
10. **Deliverable:** implementation diff, architecture decisions, tests, docs, known gaps, and concise Codex report. Do not merge to main or deploy.

## Acceptance criteria

- User can select one of the three profiles through a discoverable, validated interface.
- Profile selection changes task workflow and output format, but does not grant permissions.
- Active actions are enforced by existing or explicitly extended controller policy at execution time.
- Scope and approvals are explicit, expirable, auditable, and revocable.
- Findings include evidence/provenance and clearly separate hypotheses from verified observations.
- All new code is covered by meaningful tests; existing security and execution tests remain green.
- No changes to production deployment, secrets, or main branch.
- Codex surfaces unresolved design questions and limitations instead of guessing.

## Explicit non-goals

- A prompt-only “unrestricted” jailbreak or policy bypass
- Unscoped scanning or exploitation of arbitrary public targets
- Stealth, persistence, credential theft, exfiltration, destructive actions, or malware deployment
- A second execution engine outside Scrappy Forge's permission and verification architecture
- Automatic deployment or merge to `main`
