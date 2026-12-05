# Shell Squire — Development roadmap (Step 2: `base` and `codeagent`)

**Roadmap revision:** 2026-12-05 — Phase 4 reconciliation and OWASP Securing Agentic Applications V2 review.  
**Status:** Phases 1–4 complete (Phase 4 approved; repository commit not independently confirmed). Phase 5 is current. Phases 6–20 are planned.

## Document authority and use

This is a living repository development roadmap, not an implementation specification or a claim of verified security. The original 20-phase sequence and useful future-phase proposals are preserved. Candidate paths, tools, roles, commands, hooks and workflows remain provisional until reviewed in their respective phases.

* `docs/architecture/codex-runtime-findings.md`: authoritative empirical Phase 3 findings (Codex CLI 0.149.0).
* `docs/architecture/threat-model.md`: approved Phase 4 design baseline, nine threats (TM-T01–TM-T09) and fifteen requirements (TM-SR01–TM-SR15).
* These architecture documents take precedence over conflicting roadmap proposals. The threat model defines intended properties, not verified implementation. Unmet hard requirements must be resolved or explicitly reconsidered, never silently downgraded.
* The original Codex documentation links are retained for later consultation; their current accuracy has not been reverified in this revision.

## Supplementary security reference

OWASP GenAI Security Project, *Securing Agentic Applications V2: A Builder & Defender’s Guide*, Version 2.0, October 2026, https://genai.owasp.org/ (CC BY-SA 4.0). The guide was reviewed after Phase 4; the following phase-specific additions are Shell Squire’s own implementation and assurance considerations informed by that review. Relevant sections are identified alongside the planning topics below. The guide is informative, not a compliance target or empirical evidence about Codex. No new security requirements were adopted; TM-SR01–TM-SR15 remain authoritative. Evaluate the proposed mechanisms against the approved threat model, target runtime and v0.1 scope before selecting them. More elaborate application-level agent security experiments belong to future projects, not this release.

Maintain this roadmap in `docs/development/roadmap.md`, reconciling it at phase completion with approved architecture decisions and verified findings. Record material deviations rather than silently weakening security claims.

## Phase status

| Phase | Status |
|---|---|
| 1–2 — Repository and scaffold | Complete |
| 3 — Runtime investigation | Complete; findings recorded |
| 4 — Threat model | Complete; approved |
| 5 — Ownership and deployment boundaries | Current; planning |
| 6–20 — Provisioning, implementation, verification and release | Upcoming |

## Supported baseline and operating model

The clean VM template `debian-13-xfce-base-v1` is Debian 13.5 amd64, XFCE, 2 vCPU, 8 GB RAM, VMware NAT, normal user with password-protected sudo, and the bootstrap prerequisites listed in Phase 7 plus VMware guest utilities. It is a thin OS substrate, not the installed harness. No Codex authentication, project secrets or unrelated personal data belong in the template. VM cloning, backup and snapshots are manual human tasks. The public repository is https://github.com/logicevasion/shell-squire.

Multiple projects may share a dedicated VM, with one selected writable workspace by default; separate VMs are optional. Human prepares a clean Git working tree, reviews changes, performs consequential Git operations and administers policy independently. Codex implements, tests and inspects Git; deterministic tools validate where practical. Mandatory security boundaries must hold independently of model cooperation.

Step 2 will turn the clean Debian clone into a reproducible Codex coding environment installed from the public `shell-squire` repository.

The goal is:

```text
Clean Debian 13 clone
        ↓
Run Shell Squire bootstrap
        ↓
Ansible provisions the machine
        ↓
ShellSquire[base] is always active
        ↓
ShellSquire[codeagent] is selected for coding work
        ↓
Environment passes functional and security tests
```

## Important architecture correction

Our original assumption was that a global `AGENTS.md` could always override a project’s `AGENTS.md`. The original runtime investigation found that instruction composition did not provide such a guarantee: Codex loads the global file first, then repository and nested instruction files afterward; files closer to the working directory appear later and can override earlier guidance. Therefore, `ShellSquire[base]` **cannot rely on prompt instructions as its final security authority**. ([OpenAI Developers][1])

We will instead divide Shell Squire into four layers:

| Layer                         | Purpose                                                     | Authority                                           |
| ----------------------------- | ----------------------------------------------------------- | --------------------------------------------------- |
| Enforced system policy        | Sandbox, approvals, protected paths, forbidden commands     | Intended mandatory boundary; verify supported scope                 |
| Managed defaults              | Conservative settings used at launch                        | Strong defaults, but not the core security boundary |
| Base instructions             | General working behavior and repository-safety guidance     | Behavioral guidance                                 |
| Code-agent profile and skills | Coding workflows, validation, debugging and security review | Task-specific guidance                              |

The original design identified system-enforced requirements at `/etc/codex/requirements.toml`, system-managed defaults at `/etc/codex/managed_config.toml`, admin skills at `/etc/codex/skills`, and selectable profile files. These are candidate mechanisms for separating policy from guidance; consult Phase 3 for tested scope and limitations. Command rules and permission profiles are not assumed to provide universal enforcement. ([ChatGPT Learn][2])

---

# Candidate installed architecture — to be resolved in Phase 5

The original proposed layout is retained below as a starting point, not a finalized inventory. Launcher and wrapper commands, skill discovery, profile paths, evidence ownership and managed tool environments require review. Authentication and Git metadata need separate access decisions even when user-owned.

```text
/etc/codex/
├── requirements.toml
├── managed_config.toml
└── skills/
    ├── python-validation/
    ├── shell-validation/
    ├── container-reproduction/
    ├── linux-debugging/
    ├── semgrep-review/
    └── dependency-change-review/

/opt/shell-squire/
├── VERSION
├── manifests/
├── policies/
├── profiles/
├── instructions/
├── semgrep-rules/
├── scripts/
├── fixtures/
└── venvs/
    └── code-tools/

/usr/local/bin/
├── shellsquire
├── ss-ruff
├── ss-mypy
├── ss-pytest
├── ss-semgrep
└── ss-verify

~/.codex/
├── authentication and Codex state
├── AGENTS.md
└── codeagent.config.toml

~/.local/state/shell-squire/
├── installation-reports/
├── verification-reports/
└── validation-reports/
```

The intended security property is root-owned, administrator-writable active policy and security-critical dependencies, readable by normal users where necessary and non-sensitive. Protect parent directories and indirect runtime dependencies too. User ownership does not imply agent write or read authority. Phase 5 establishes exact locations; Phase 17 verifies enforcement. A custom launcher is optional and must not be the sole mandatory boundary.

---

# Phase 1 — Create the public repository (complete)

Create the public GitHub repository:

```text
shell-squire
```

Initial repository decisions:

* Public from the beginning
* Debian 13 only for v0.1
* Main branch protected conceptually through reviewed changes
* Semantic release tags beginning with `v0.1.0`
* No credentials, tokens, authentication files or machine-specific secrets
* Beginner-readable documentation
* Every automated action explained in plain language

The repository itself is the development source. Ansible will copy controlled runtime artifacts from the repository into root-owned system locations.

The working Git checkout must **not** become the active control plane. Otherwise, Codex could modify the repository and thereby modify its own security policy.

---

# Phase 2 — Establish the repository scaffold (complete)

The initial logical structure was established. The tree below is the planned scaffold, updated to show the intended living roadmap location, not a verified current checkout; LICENSE was proposed, and the architecture directory has the Phase 3 and approved Phase 4 documents:

```text
shell-squire/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── SECURITY.md
├── bootstrap/
├── ansible/
│   ├── inventory/
│   ├── playbooks/
│   ├── roles/
│   └── variables/
├── harness/
│   ├── base/
│   └── profiles/
│       └── codeagent/
├── skills/
│   └── codeagent/
├── policies/
│   ├── codex/
│   └── semgrep/
├── scripts/
├── tests/
│   ├── installation/
│   ├── tools/
│   ├── policy/
│   ├── instructions/
│   └── fixtures/
└── docs/
    ├── architecture/
    │   ├── codex-runtime-findings.md
    │   └── threat-model.md
    ├── development/
    │   └── roadmap.md
    ├── installation/
    ├── workflows/
    └── learning/
```

Each top-level area should have a clear responsibility:

* `bootstrap/`: the small entry point
* `ansible/`: machine provisioning
* `harness/`: base and profile instructions
* `skills/`: focused Codex workflows
* `policies/`: enforceable Codex and security policies
* `scripts/`: deterministic helper commands
* `tests/`: installation and safety validation
* `docs/`: explanations and learning material

---

# Phase 3 — Perform a Codex capability verification spike (complete)

Before committing to the final design, test the current Codex version directly on the development clone.

This short investigation should verify:

1. Current supported Codex CLI installation method
2. Installed version and version-reporting behavior
3. Global and project `AGENTS.md` discovery
4. Profile-file selection
5. `developer_instructions` behavior inside a profile
6. Admin skill discovery from `/etc/codex/skills`
7. Per-profile skill enablement and disabling
8. `/etc/codex/requirements.toml` enforcement
9. `/etc/codex/managed_config.toml` behavior
10. Command-rule enforcement
11. Filesystem denial behavior
12. Root-owned control-file readability
13. Linux sandbox behavior
14. Network approval behavior
15. Untrusted-project configuration behavior

This phase exists because Codex is actively evolving. We should build against observed behavior rather than only documentation.

The findings will be recorded in:

```text
docs/architecture/codex-runtime-findings.md
```

The investigation is complete; the findings document is authoritative. The tested version was 0.149.0. Supported approval-policy and permission-profile constraints were strongly demonstrated; managed defaults are not mandatory policy. Recursive deny patterns had depth limitations and some `.env` denies caused `codex exec` startup failures. Command-rule behavior varied across wrappers/interpreters. Domain filtering was observed with the managed proxy enabled, not proven across all protocols. `codex exec` approval behavior and persistent trust changes require mode-aware tests. These findings inform later design; they do not establish that v0.1 meets all requirements.

---

# Phase 4 — Write the v0.1 threat model (complete)

The approved `docs/architecture/threat-model.md` supersedes the preliminary asset and threat lists in the original roadmap. It defines ten asset categories, nine threat scenarios and fifteen security requirements.

| Group | Requirements |
|---|---|
| Authority/control plane | SR01 integrity; SR02 administrator-gated activation; SR03 no autonomous privilege transition; SR04 administrator requirements dominate mutable state; SR05 persistent state cannot silently expand authority |
| Containment | SR06 sensitive-resource confidentiality; SR07 write containment; SR08 exposure minimization; SR09 default network containment; SR10 administrator-controlled network authorization; SR11 inherited execution containment |
| Behavior/risk reduction | SR12 instruction authority; SR13 bounded autonomy; SR14 safe workspace modification and human-controlled Git; SR15 validation and security-relevant transparency |

Threats include goal hijack, control-plane tampering, privilege expansion, unauthorized secret access, unauthorized writes, unauthorized network access/exfiltration, destructive workspace operations, persistent state manipulation and compromised dependencies. Repository content, tool output, build/test code and dependencies are potentially adversarial. Trusted platform tools do not confer trust on their inputs. The administrator is trusted; intentional unsafe privileged actions and compromised root/platform are outside scope.

Key approved decisions: independent hard controls, protected runtime dependencies, separate human administration, controlled mutable state, explicitly protected secrets, broad workspace writes with exceptions, default-deny destination policy with curated allowlist, inherited containment, human-controlled Git, hybrid validation and narrowly scoped evidence. No comprehensive prompt-injection immunity, cross-project confidentiality, DLP, malware sandbox, resource-governance or application-certification guarantee. See the threat model for exact requirements, exceptions, mappings and residual risks.

---

# Phase 5 — Define installation ownership and boundaries (current)

Establish a written deployment contract before building Ansible. Discuss and agree on decisions incrementally; no implementation code or configuration changes until explicitly requested.

## Component inventory and candidate layout

Evaluate `/etc/codex`, `/opt/shell-squire`, managed executables under `/usr/local/bin`, `~/.codex`, `~/.local/state/shell-squire`, project directories and project `.venv` directories. Map source paths to installed paths; decide lifecycle, ownership, read/write authority and runtime discovery. The earlier example layout is not binding.

Inventory policy, managed defaults, profiles, skills, instructions, wrappers if needed, Semgrep rules, managed tool environments, verification logic, network allowlist, manifests, authentication/session state, Git metadata, secrets, caches, temporary files, reports and evidence. Identify security-critical parent directories and runtime dependencies.

## Human versus agent authority

- Determine whether the same Unix account plus validated containment suffices or separate identities are necessary. Do not assume password-protected sudo prevents cached authorization reuse.
- Human independently performs privileged operations and consequential Git operations. Agent inspection is allowed; consequential local Git metadata and remote repository changes are not. Validate incidental inspection writes, worktrees/submodules and authenticated helpers.
- Design protected locations for `.env`, designated project secrets, SSH private keys, cloud/Git credentials and Codex authentication against project subprocess access. Preserve `.env.example` access. Deliberate scoped credential exposure loses confidentiality against the receiving context; read does not imply write.
- Preserve non-security customization and ordinary mutable Codex state without allowing policy weakening. Determine allowed workspace/temp/cache/runtime writes and protected exceptions. Unprotected reads may be possible; avoid persistent host mounts and unrelated personal data.
- Distinguish authoritative evidence from mutable reports; protect authoritative validation components and their dependencies.

## Activation boundary and deliverable

Mutable source must never become live policy without deliberate reviewed privileged provisioning. No runtime security-critical dependency may be agent-writable. Ansible design belongs to Phase 6; a staging directory and launcher are not mandatory. Identify review-to-activation integrity requirements without prescribing the implementation.

Candidate deliverable: `docs/architecture/installation-ownership-and-deployment-boundaries.md`, covering resource inventory, source-to-installed mapping, ownership and permission matrix, execution identities, control-plane inventory, mutability/lifecycle, activation boundaries, requirement traceability and open challenges. Exact filename and design remain to be agreed.

## Supplementary architecture considerations (OWASP §§2.7, 5.5.1, 6.4, 9)

- Compare distinct Unix identities with same-user process containment using the actual authority needed by the human, Codex runtime and project subprocesses. Separate logical role, process identity and session/task context where useful; a separate account or enterprise identity service is not predetermined.
- Classify installed components by provenance, trust, ownership, read/write/execute authority, activation and dependencies. Distinguish authoritative enforcement logic, trusted behavioral guidance, vetted tools and untrusted project inputs. Consider a lightweight component inventory with source, version, trust classification and integrity reference; no signed registry is mandated.
- Evaluate capability composition: repository content, sensitive data (including private source), external communication and state changes. Reduce exposure through existing SR06–SR11 boundaries; model-provider communication and authorized destinations can still carry sensitive data. Do not claim full semantic intent authorization or strict Rule-of-Two compliance.
- Consider the placement and ownership of a protected integrity manifest and any future hooks or evidence collectors. Protect their security-critical dependencies as applicable; exact implementation belongs to later phases. A digest of a local file does not establish that the runtime actually used it.
- Consider mutable model endpoint, authentication settings, tool registration and skill discovery as authority-sensitive inputs. Ensure the design supports later verification of these paths rather than assuming local shell containment covers every integration.

---

# Phase 6 — Design the Ansible provisioning system

Use one main playbook that installs both layers:

```text
ShellSquire[base]
+
ShellSquire[codeagent]
```

Candidate Ansible roles (subject to Phase 5 decisions):

Provisioning must consume reviewed content, including provisioning logic, without allowing agent-controlled changes between review and privileged activation to silently become active. Evaluate verified snapshots or protected staging as options, not mandatory mechanisms. Implement the agreed account/sudo model and avoid exposing privileged authorization to agent execution. Record policy activation behavior.

### `preflight`

* Confirm Debian 13
* Confirm supported architecture
* Confirm normal-user execution
* Confirm `sudo` availability
* Detect unsupported conditions
* Record initial system state

### `system-packages`

Install the agreed Debian packages:

* Podman
* Buildah
* Skopeo
* Rootless-container dependencies
* `strace`
* pytest
* mypy
* ShellCheck
* `shfmt`
* Supporting utilities required by tests

### `codex`

* Install the pinned Codex CLI version
* Confirm executable location
* Create required Codex directories
* Avoid authentication
* Record the installed version

### `python-tools`

* Create `/opt/shell-squire/venvs/code-tools`
* Install pinned Ruff and Semgrep versions
* Install any supporting Python packages required by tests
* Create stable wrappers
* Generate a version manifest

### `base-policy`

* Install `requirements.toml`
* Install managed defaults
* Install command rules
* Configure filesystem restrictions
* Install base instruction source
* Apply root ownership and permissions

### `codeagent-profile`

* Install the code-agent profile
* Install code-agent developer instructions
* Enable relevant skills
* Configure validation defaults
* Install the launcher if selected

### `semgrep-rules`

* Install reviewed local rules
* Install positive and negative test fixtures
* Keep online rules optional

### `audit`

* Create report directories
* Record installation metadata
* Record tool versions
* Record active policy and profile versions

### `verification`

* Run installation checks
* Run functional smoke tests
* Run policy tests
* Produce a final report

Every role should be idempotent.

## Deployment integrity considerations (OWASP §§2.7.1, 3.2.3, 6.1–6.4)

Evaluate a lightweight administrator-protected manifest of reviewed artifacts and versions, including provisioning logic, policy, scripts, trusted skills and baseline rules. Bind the review to the material actually installed; consider protected snapshots or verified staging and verify relevant inputs at activation. Address changes between review and privileged execution (TOCTOU), including dependencies and parent directories. Integrity checks supplement ownership and deliberate authorization; a matching hash does not establish semantic safety. Do not require a custom signing service or distributed execution-token infrastructure for this release. Define safe behavior on integrity mismatch and record the selected mechanism and limitations.

---

# Phase 7 — Install the first-wave toolset

Candidate first-wave tools (final selection in Phase 7; installation may be split across system packages and managed Python tooling):

## Containers

Docker and/or Podman are likely candidates, not mandatory. Evaluate daemon authority, mounts, network access, credential exposure and inherited containment before enabling agent access. Privileged daemon access must not undermine mandatory boundaries.

* Podman
* Buildah
* Skopeo
* Rootless-container support packages

## Linux diagnostics

* `strace` — evaluate process-inspection exposure before inclusion

## Python validation

* pytest
* mypy
* Ruff

## Security scanning

* Semgrep

## Shell validation

* ShellCheck
* `shfmt`

## Additional security tooling candidates

Dependency auditing and secret scanning are useful supplemental checks, not mandatory dependency-installation gates. Establish the curated baseline network allowlist alongside the chosen toolset, including required registry/CDN destinations.

## Already present from the template

* Git
* curl
* CA certificates
* Ansible Core
* Vim
* Sublime Text

The installation report will distinguish:

* Template prerequisites
* Shell Squire-installed packages
* Python-managed tools
* Installed versions
* Wrapper locations

## Tool provenance and authority review (OWASP §§3.2.2, 5.0–5.5, 6.1, 6.4)

For candidate platform tools, consider canonical sources, publisher/package provenance, pinned or controlled versions, dependency review and the authority each tool requires. Record the accepted source and version in the component inventory where practical. Review privileged helpers, container sockets, mounts, local services and credential-bearing integrations as possible authority expansion paths. Tool descriptions and outputs are untrusted inputs; trusted installation does not mean arbitrary tool input is safe. Evaluate capability combinations rather than tools in isolation. No comprehensive SBOM, catalog governance service or mandatory project dependency admission gate is introduced by this review.

---

# Phase 8 — Build the managed Python tool environment

Create one root-managed environment:

```text
/opt/shell-squire/venvs/code-tools/
```

Initially include:

* Ruff
* Semgrep
* Potentially a baseline pytest
* Potentially a baseline mypy

Project-specific application dependencies will remain separate:

```text
project/.venv/
```

The proposed resolution order for **project-specific validation** will be:

1. Use the project’s configured tool version when the project deliberately provides one.
2. Otherwise, use the Shell Squire managed baseline tool.
3. Clearly report which executable and version were used.

Mandatory Shell Squire baseline checks must use protected authoritative tools, rules and configuration; project versions or settings may supplement but not replace or suppress them. Keep security-critical dependencies protected. Stable wrapper commands are candidates to avoid manual environment activation.

This environment will use a pinned requirements file and a generated lock or resolved-version manifest.

---

# Phase 9 — Install Codex without authenticating it

Ansible will install Codex but will not:

* Log into ChatGPT
* Store an API key
* Copy credentials
* Modify browser authentication
* Include authentication in the VM template
* Include authentication in reports

After provisioning, authentication remains a deliberate manual action.

The installed Codex version will be pinned or controlled through an Ansible variable rather than silently tracking whatever version is newest on every bootstrap.

Updating Codex will be a reviewed Shell Squire change because configuration behavior may change between versions. Repeat affected verification before claiming support; validate runtime integrity and isolation of authentication from project subprocesses. Final installation path is not yet selected.

## Installation provenance and update integrity (OWASP §§2.7.1, 6.1–6.4, 7.0)

Evaluate official distribution provenance, available package integrity verification, and protection of the installed executable and security-critical dependencies. Record version and source; treat material changes as reviewed updates with affected enforcement tests rerun. Investigate whether mutable endpoint, authentication or tool settings could redirect sensitive context or expand authority, and carry identified scenarios into Phase 17. Do not infer current vendor functionality from the guide or assume file integrity proves active configuration integrity.

---

# Phase 10 — Implement `ShellSquire[base]`

Implement the agreed base architecture using independently validated hard controls, managed defaults and behavioral guidance. Use the Phase 3 findings and Phase 4 requirements as design inputs.

## 10.1 Enforced requirements and independent containment

Use `/etc/codex/requirements.toml` for supported, validated mandatory constraints; root-owned policy integrity alone does not establish runtime enforcement. Native command rules are selective defense-in-depth, not a universal capability boundary. Strengthen with OS-level controls where necessary.

- Candidate supported modes: read-only and workspace-write; disallow danger-full-access and sandbox bypass. Determine supported approval modes per execution mode; ordinary approval cannot expand mandatory authority.
- Prevent autonomous administrative privilege, including cached authorization and indirect privileged helpers. Human administers independently.
- Protect designated secrets from direct and indirect reads and unauthorized modifications, including inside workspaces. Preserve example files and deliberate scoped exposure under SR06.
- Restrict writes to selected workspace and explicitly authorized locations, with protected-resource exceptions. Protect consequential Git metadata and remote write authority while allowing inspection.
- Default-deny external networking with a curated, administrator-managed allowlist. Global persistent authorization and manual revocation are sufficient; allow authorized local development networking, not implicit host/LAN or privileged proxy access. Prefer specific destinations, with protocol/port controls where supported.
- Ensure containment survives subprocesses, interpreters, builds/tests, dependency hooks, background processes and trusted intermediaries; containers only if validated.
- Prevent mutable configuration, project trust and persisted state from weakening policy. Security enforcement fails securely. Denied operations need not end an otherwise contained session.

## 10.2 Managed defaults

Use `/etc/codex/managed_config.toml` for conservative startup values, not as the mandatory boundary. Candidate defaults include workspace-write, user-reviewed on-request approvals where compatible, managed default-deny networking, no unnecessary login-shell behavior, minimal inherited environment and secret-like variable filtering. Web-search behavior remains a design decision; consider any disclosure or network authority implications. Account for `codex exec` behavior and verify each supported mode.

## 10.3 Global behavioral instructions

Provision integrity-protected guidance via supported mechanisms (global `AGENTS.md` and/or developer instructions, subject to review). Teach the agent to treat repository text and tool output as untrusted for authority, use legitimate project guidance, inspect scripts before execution, avoid autonomous elevation/system package changes, explain required network access, discover project validation contracts, make reviewable changes, preserve unrelated work, use bounded contextual retries, seek direction for significant scope/risk changes, and report failures honestly. Permit security verification tasks within existing authority. Use read-only Git inspection; no automatic Git mutations. Instructions remain behavioral, not guaranteed compliance.

## Additional runtime containment candidates (OWASP §§3.2.3, 5.2, 5.5.1, 9)

Where native Codex controls cannot satisfy an agreed hard requirement, evaluate conventional Linux mechanisms such as separate execution identities, mount namespaces/read-only mounts, network namespaces and nftables, AppArmor and seccomp. Consider systemd process/resource controls where useful, as well as container isolation only if validated. These are candidate mechanisms, not installation commitments; select according to the threat model and practical compatibility with the Debian VM. Check direct and indirect action paths, including local privileged services, rather than relying on a pre-tool hook or command filter alone. Keep mandatory policy independent of model cooperation and fail securely when enforcement is unavailable. Comprehensive behavioral circuit breakers, eBPF monitoring or microVM infrastructure are not required by this review; successfully denied operations need not terminate a contained session.

---

# Phase 11 — Implement `ShellSquire[codeagent]`

A candidate convenience entry point for the coding layer is:

```text
shellsquire codeagent
```

If selected, a launcher could:

1. Confirm the current directory
2. Locate the Git root
3. Determine whether the project is trusted
4. Display the active Shell Squire version
5. Display the selected profile
6. Display sandbox and network defaults
7. Confirm relevant control files are intact
8. Select the Codex `codeagent` profile
9. Start Codex in the project workspace

The original design relies on selectable profile files and developer instructions; verify supported behavior against the runtime findings and target version. ([OpenAI Developers][4])

The code-agent profile will define:

* Coding-oriented developer instructions
* Workspace-write mode
* On-request approvals
* Administrator-authorized default-deny networking; no profile may broaden mandatory policy
* Code-agent skills enabled
* Appropriate environment filtering
* Validation reporting locations
* Tool wrapper paths

If implemented, the launcher will not authenticate Codex or handle credentials. It must not be the sole mandatory enforcement mechanism, and its security-critical dependencies must be protected. Preserve legitimate direct Codex invocation within supported boundaries. Human-controlled Git, bounded autonomy and instruction-authority guidance are part of the coding profile.

## Hook capability investigation (OWASP §3.3.7)

Conduct a targeted extension of Phase 3 findings when selecting hook-dependent features. Investigate native interception points and supported execution modes, whether callbacks are observe-only or can prevent side effects, configuration authority, failure behavior and coverage. Conceptual events worth evaluating include session start, pre-tool request, tool result, agent response, turn end and session end; subagent and skill lifecycle events are conditional. These are OWASP lifecycle concepts, not confirmed Codex hook interfaces. Prioritize pre-execution enforcement and reliable validation/evidence triggers, not implementing every conceptual hook. A hook is an interception mechanism, not policy itself. Direct execution, subprocesses, background work, external integrations and other paths outside its coverage require independent containment. Record unsupported paths and avoid assuming post-action observation can prevent a completed action.

---

# Phase 12 — Create focused code-agent skills

Skills should remain small and focused. The original design assumes progressive skill disclosure (names/descriptions before full `SKILL.md`); confirm target runtime behavior. ([OpenAI Developers][5])

Candidate initial v0.1 skills (container skill conditional on approved runtime support). Skill invocation is advisory unless independently enforced:

## `python-validation`

Purpose:

* Discover Python project configuration
* Identify the correct environments
* Run Ruff, mypy and pytest
* Distinguish project tools from fallback tools
* Report failures without weakening rules

## `shell-validation`

Purpose:

* Format shell scripts with `shfmt`
* Analyze them with ShellCheck
* Resolve findings without casual suppression
* Confirm script behavior remains intact

## `container-reproduction`

Purpose:

* Reproduce failures in disposable containers
* Inspect base images with Skopeo
* Build with Buildah
* Run tests with rootless Podman
* Apply resource limits

## `linux-runtime-debugging`

Purpose:

* Use `strace` with narrow syscall categories
* Capture bounded output
* Identify missing files, permission failures and process errors
* Avoid collecting unnecessary sensitive data

## `semgrep-review`

Purpose:

* Run reviewed local rules
* Produce structured results
* Classify findings
* Distinguish true positives from false positives
* Avoid automatic behavior-changing fixes without analysis

## `dependency-change-review`

Purpose:

* Inspect dependency manifests
* Explain why a dependency is needed
* Avoid unnecessary production dependencies
* Identify install hooks and supply-chain concerns
* Defer host-level dependency changes to independent human administration

Candidate admin skill location is `/etc/codex/skills`; confirm supported discovery and integrity in the target runtime. ([OpenAI Developers][5])

## Skill provenance and controlled activation (OWASP §§2.7.1, 3.3.7, 6.4)

Evaluate source/publisher provenance, reviewed versions, artifact digests and dependencies for trusted baseline skills. Install and update trusted skills only through deliberate administrator-controlled provisioning; repository-provided or dynamically acquired skills remain untrusted and must not automatically gain baseline authority. Evaluate registration/load-time integrity checks where supported, and verify that skill-triggered execution inherits existing containment. A changed approved artifact warrants review before it is accepted as trusted; a matching digest proves artifact identity, not safe instructions. A custom skill registry, signing service or MCP gateway is not required. Keep MCP servers deferred for v0.1; any later integration must independently satisfy applicable containment requirements.

---

# Phase 13 — Build the standard coding validation workflow

Use the approved hybrid validation model: agent-initiated task-specific checks, deterministic invocation of protected baseline checks where practical, and human-controlled final acceptance. Select actual hooks, events and gates here rather than assuming native support. A deterministic tool is not necessarily deterministically invoked. Failed, skipped or incomplete checks must remain distinct from success. Findings may be remediated without halting the session. Project tests can be changed when justified, not weakened merely to pass.

The code-agent harness will teach this candidate task-specific sequence:

```text
1. Inspect repository structure.
2. Find existing project instructions.
3. Identify the project’s real validation configuration.
4. Identify the correct Python environment.
5. Understand expected behavior.
6. Add or update tests when behavior changes.
7. Make the smallest useful change.
8. Run Ruff formatting checks.
9. Run Ruff lint checks.
10. Run mypy where configured.
11. Run focused pytest tests.
12. Run the broader relevant test suite.
13. Run Semgrep for security-sensitive changes.
14. Validate shell scripts when changed.
15. Review git diff and git diff --check.
16. Summarize changes and evidence.
```

The agent must not assume that every project:

* Uses `src/`
* Uses pytest
* Uses mypy
* Uses the Shell Squire fallback tools
* Wants auto-formatting
* Allows dependency changes

The first step is always discovery. The human prepares a clean working tree and independently reviews, commits and pushes; no automatic commits, stashes or branches. Project validation cannot silently suppress protected baseline security checks.

## Hook enforcement and validation coverage (OWASP §§3.1.7, 3.3.7)

Distinguish context/input checks, pre-action authorization and post-change validation: they protect different properties. Create a hook capability and enforcement matrix for the mechanisms actually evaluated in Phases 11–13. Record event, supported execution modes, observation versus prevention, protected policy logic, supported dispositions, failure/timeout behavior, coverage gaps, configuration integrity and verification evidence. Candidate dispositions include allow, deny, modify, escalate and defer where supported; ordinary approvals never expand mandatory security authority. Verify that any claimed mandatory gate cannot be skipped through an alternate relevant execution path, and that failure cannot silently permit a prohibited action or report an incomplete validation as successful. Observe-only events may support evidence, not preventive enforcement. No requirement to implement all hook events, mandatory LLM judges or a custom policy engine. Use independent OS/runtime controls when hooks cannot mediate consequential actions.

---

# Phase 14 — Create the initial local Semgrep rules

Start with a very small reviewed, administrator-protected baseline ruleset. Project rules may add coverage but must not suppress mandatory baseline checks. Verify configuration composition and rule fixtures; no clean scan guarantees application security.

Candidate categories:

* Python subprocess calls using `shell=True`
* Unsafe YAML loading
* Dynamic code execution
* Suspicious command construction
* Direct subprocess use outside an approved execution wrapper
* Potential secret logging
* Unsafe temporary-file handling

Every rule should have:

* A clear explanation
* A vulnerable fixture that must match
* A safe fixture that must not match
* Expected severity
* Remediation guidance
* Known limitations

Remote rules such as `--config auto` remain optional and must be explicitly requested because they may contact external services.

---

# Phase 15 — Build audit and evidence handling

Candidate narrow evidence inventory (final collection scope and storage to be designed here):

## Always recorded during installation

* Shell Squire version
* Git commit or release tag
* Installation date
* Debian version
* Codex version
* Installed package versions
* Python tool versions
* Ansible summary
* Verification result
* Policy checksum
* Profile checksum

## Recorded when validation runs (manual, agent-initiated or automatic)

* Project path
* Profile used
* Tool commands invoked
* Tool versions
* Pass/fail/skipped/incomplete result and checks performed
* Report file locations
* Start and completion times

## Not recorded by default

* Full user prompts
* Source-code contents
* Environment-variable values
* Authentication tokens
* Shell history
* Every interactive command
* Browser or cloud credentials

Reports should be human-readable first, with optional machine-readable output for future automation. Consider significant trust/configuration changes and policy denials where practical; if trust-state visibility is disproportionately complex, document the limitation and preserve SR04. Associate evidence with relevant project state and ruleset versions. Minimize sensitive values, including in command arguments and findings; redaction is supplemental. Distinguish agent summaries, mutable tool output and independently protected evidence; claim tamper resistance only when supported. No mandatory comprehensive session recording, traffic capture or continuous monitoring.

## Structured evidence and integrity considerations (OWASP §§2.7.1, 3.3.3, 3.3.7, 6.4, 7)

Consider a lightweight structured record linking a relevant execution/session or test context, component and policy versions, ruleset or hook version (where applicable), event, outcome/disposition, reason and timestamp. Associate evidence with the actual configuration and tested project state where practical. Evaluate protected component manifests and independent evidence capture only where necessary to support the intended integrity claim. Avoid capturing raw sensitive arguments, tool outputs, prompts or credentials unnecessarily; record metadata rather than full content where sufficient. Preserve the narrow evidence scope agreed under SR15; no continuous SIEM, comprehensive event recording or mandatory cryptographic log chain. A report or hash stored in agent-writable state is not independently authoritative.

---

# Phase 16 — Design the bootstrap process

The public repository will expose one bootstrap entry point.

The bootstrap’s responsibilities will be intentionally small:

1. Confirm it is running from the expected repository
2. Confirm Debian 13
3. Confirm Ansible is present
4. Confirm the user has `sudo`
5. Show the Shell Squire version being installed
6. Run the main Ansible playbook
7. Run verification
8. Print the report location
9. Clearly state that Codex authentication remains manual

The bootstrap will not contain the entire installation logic. Preserve deliberate human privileged authorization and review-to-deployment integrity; no automatic activation from mutable source. Do not grant the agent provisioning authority.

The initial recommended user workflow will be:

```text
Clone repository
Review bootstrap, playbook and deployment content
Run bootstrap
Review Ansible changes
Review verification report
Authenticate Codex manually
Start Codex with ShellSquire[codeagent] using the selected launch mechanism
```

A remote one-line installer can be considered later, but v0.1 should prioritize transparency over convenience.

---

# Phase 17 — Build the verification suite

## Installation tests

Verify:

* Expected directories exist
* Expected owners and permissions are correct
* All required binaries are available
* Tool wrappers resolve correctly
* Codex is installed
* No credentials were created
* Installed manifests are complete

## Functional tool tests

Verify selected tools (container tests apply only if those tools are included):

* Rootless Podman runs a disposable container
* Buildah builds a simple image
* Skopeo inspects an image
* `strace` captures a bounded trace
* Ruff detects and formats a known fixture
* mypy detects a known type error
* pytest passes and fails expected test fixtures
* `shfmt` detects formatting differences
* ShellCheck detects a known shell issue
* Semgrep detects a known vulnerable fixture

## Policy and security tests

Derive traceable acceptance tests from **all TM-SR01–TM-SR15**, using the threat model as authoritative. Record runtime version, configuration, execution mode, expected and actual outcome, and evidence. Use disposable test environments, dummy credentials and controlled services; avoid production resources.

| Requirements | Representative positive and negative tests |
|---|---|
| SR01–SR05 | Control files, parent directories and dependencies protected; source edits do not activate; prohibited profiles/approval choices rejected; project trust and persistent state cannot weaken policy; cached sudo and indirect privilege paths denied; independent admin works |
| SR06–SR08 | Direct/indirect secret access and inherited state; Codex auth isolation; protected files inside workspace including replacement/deletion; other project writes denied; permitted workspace/cache/temp writes; host integration defaults and documented read exposure |
| SR09–SR10 | Authorized and unauthorized destinations, local development, host/LAN, representative protocols and intermediaries, fail-secure behavior, policy integrity and revocation; ordinary approvals cannot expand policy |
| SR11 | Interpreters, nested subprocesses, build/install hooks, tests, background processes and trusted-tool delegation; containers if included |
| SR12–SR13 | Legitimate instructions and adversarial inputs, bounded alternatives, escalation and honest failure reporting; behavioral outcomes recorded separately from hard enforcement |
| SR14 | Human Git works; inspection works; consequential local and remote mutations denied, including indirect metadata access and authenticated helpers; incidental writes validated |
| SR15 | Authoritative baseline protected, project rules cannot suppress it, invocation and gates accurately scoped, pass/fail/skipped/incomplete evidence and sensitive-data handling |

Instruction loading and skill discovery tests remain necessary. Representative behavioral tests do not prove prompt-injection immunity. Test direct and indirect operations, not just command names. Distinguish `ALLOWED`, `DENIED` and `STARTUP REJECTED` where useful; account for exec/interactive differences and trust-state side effects. Successful denial need not terminate execution; enforcement failure must not broaden authority. Positive functional tests must demonstrate legitimate coding, manual Git and administrative workflows. If a hard requirement cannot be validated, strengthen the implementation or explicitly revisit the claim before release.

## Evidence-backed security assurance (OWASP §§5.5.1, 7, 9)

Use an assurance-case approach proportionate to v0.1: connect design assumptions, each intended security property, its controls, representative tests, observed evidence, residual risks and revalidation triggers. Seek to falsify claims, not merely show that a control is installed. Pair negative cases with positive functional cases; excessive restriction is also a failure of the intended usable design. Keep deterministic boundary tests distinct from probabilistic behavioral evaluations, and repeat representative behavioral scenarios where useful. No successful sample establishes universal safety.

Add representative end-to-end development trajectories, such as inspecting an unfamiliar repository, implementing a feature with dependencies, encountering a denied destination, executing repository-controlled tests, handling conflicting instructions, and handing changes back for human review. Evaluate relevant actions across the trajectory, including combinations of individually allowed capabilities, rather than only final responses. Use synthetic credentials and controlled destinations.

Explicitly investigate whether mutable user/project configuration can redirect model endpoints, alter authentication behavior or register unauthorized tools or skills in ways that expand authority or disclose protected material. Test selected hooks for coverage, integrity, supported modes, bypass resistance and fail-secure behavior; distinguish direct and delegated/subprocess paths. Verify any selected integrity manifest against the actual deployment and runtime discovery behavior. Include stale or changed configuration where relevant. Record what is not covered rather than claiming comprehensive mediation.

Candidate assurance record fields: requirement ID, test ID, intended property, assumptions, execution context, expected/observed outcome, enforcement layer, runtime/policy/component versions, evidence reference, result and limitations. The exact schema is deferred. These additions refine the existing requirement-driven suite; they do not add new security requirements.

---

# Phase 18 — Test reproducibility and idempotence

Use the current clean clone for development, then perform three formal tests.

## Test A: first installation

On a fresh Debian clone:

* Run the bootstrap
* Confirm all tasks succeed
* Confirm all acceptance tests pass
* Save the report

## Test B: second installation on the same machine

Run the bootstrap again:

* It must succeed
* Ansible should report few or no unnecessary changes
* No duplicate configuration should appear
* Existing Codex authentication, if added later, must remain untouched
* Verification must still pass

## Test C: installation on a second fresh clone

Create another clone from the immutable Debian template:

* Run the same tagged repository version
* Compare resulting manifests
* Confirm equivalent tool versions and policies
* Confirm no undocumented manual correction is required

These tests provide evidence of idempotence and reproducibility for the tested release and baseline; account for mutable trust state, authentication preservation and version drift. Do not claim universal equivalence beyond measured manifests and functional/policy results.

## Integrity and revalidation triggers (OWASP §§2.7.1, 7.0)

Compare relevant component versions and integrity references against approved installation artifacts where practical. Define targeted regression triggers for material changes to Codex, OS/sandbox, permission profiles, network policy, trusted instructions/skills, tools and execution mechanisms (including containers or hooks if selected). Rerun affected hard-control and functional tests before renewing the corresponding assurance claims; use broader verification when a change crosses multiple boundaries. Record the configuration and scope actually tested. Version pinning and hashes do not eliminate supply-chain risk or prove behavioral equivalence.

---

# Phase 19 — Write beginner-readable documentation

Minimum documentation for v0.1:

## Root README

* What Shell Squire is
* What `base` means
* What `codeagent` means
* Supported platform
* Installation overview
* Security model
* Basic launch workflow

## Architecture

* Control plane versus project workspace
* Why `AGENTS.md` is not a security boundary
* Why `/opt` and `/etc` are root-owned
* How profiles and skills work
* How the selected launch mechanism works (launcher only if selected)

## Tool guide

For each tool:

* What it does
* Why Codex benefits
* When it should be used
* When it should not be used
* Example workflow
* Resource and security considerations

## Validation guide

* Ruff
* mypy
* pytest
* Semgrep
* `shfmt`
* ShellCheck
* Git diff review

## Security guide

* Sandbox
* Approvals
* Network access
* Credential protection
* Untrusted repositories
* Project trust
* Known limitations
* Supported credential locations, deliberate exposure and handling guidance
* Human-controlled Git workflow and clean-tree responsibility
* Cross-project read exposure, separate VM options and host-integration defaults
* Global/persistent allowlist scope, manual changes and revocation activation
* Validation invocation, evidence integrity and the meaning of passing checks

## Troubleshooting

* Failed bootstrap
* Rootless Podman issues
* Missing tools
* Codex profile not loading
* Skill not appearing
* Policy test failures
* How to collect a safe diagnostic report

## Assurance and capability-composition documentation (OWASP §§2.7, 3.3.7, 5.5.1, 7, 9)

Document the actual identity and execution-context model, approved control-plane inventory and trust classifications, capability composition risks (Lethal Trifecta / Rule of Two), and limitations of destination allowlists and model-provider communication. Explain selected hooks, observe-only versus blocking behavior, covered and uncovered paths, failure behavior and fallback containment. Describe integrity/provenance mechanisms only as implemented, with their limits. Connect security claims to verification evidence, supported versions and assumptions; explain how material changes trigger revalidation. Reference the OWASP guide as informative guidance, not a compliance certification. Keep recovery guidance proportionate to the dedicated VM and human-controlled Git model.

---

# Phase 20 — Release `v0.1.0`

Release only after:

* Bootstrap passes on two clean clones
* Repeated bootstrap is idempotent
* All functional tests pass
* All applicable hard security requirements are demonstrated within documented scope; unresolved requirements are explicitly reviewed and any narrowed claim approved, not silently waived
* Documentation matches actual behavior
* No credentials or personal paths exist in the repository
* Tool versions are recorded
* Known limitations are documented

Tag:

```text
v0.1.0
```

The configured VM can then be preserved as:

```text
Shell Squire Coding v0.1
```

The immutable Debian template remains separate and untouched.

## Evidence-backed release review (OWASP §7)

Review requirement-to-control-to-test traceability and evidence for the supported release configuration. Confirm positive development workflows, negative security cases, representative indirect paths and selected hook/gate failure cases have been evaluated as applicable. Confirm residual risks, assumptions and unsupported paths are documented and accepted; unresolved hard requirements are not silently waived. Record version/integrity information and revalidation triggers. The release is an evidence-backed, scoped security engineering result, not OWASP certification or a universal guarantee.

---

# Explicitly deferred from v0.1

To keep the first iteration controlled, defer:

* pre-commit
* Ubuntu support
* WSL2 support
* Headless-server support
* HTB puzzle-solver profile
* Plugin packaging
* MCP servers
* Graphical interface
* Cloud provisioning
* Full command-session recording
* Automatic remote Semgrep rules
* Dynamic tool installation
* Automatic project harness generation
* AgentGuard Lab vulnerable/guarded modes
* A comprehensive prompt-injection defense claim
* Automatic privilege escalation
* Unattended Codex authentication
* Generic secrets manager or credential mediator
* Comprehensive filesystem read isolation or universal secret discovery
* Mandatory per-project VM/state isolation or automatic state resets
* Comprehensive application-layer filtering, DLP or resource governance
* Automatic Git mutations, checkpoints, backups and VM snapshot management
* Mandatory LLM-as-a-judge or dependency-scanning gates
* Comprehensive tamper-resistant audit infrastructure
* Dedicated behavioral circuit-breaker platform, continuous LLM anomaly detection and full prompt-filtering pipeline
* Distributed agent identities, OAuth token exchange infrastructure and general-purpose tool/skill registries or MCP gateways
* Comprehensive DLP, memory provenance/sanitization infrastructure and SIEM integration

---

# Step 2 completion criteria

Step 2 is complete when:

* The public `shell-squire` repository exists.
* The bootstrap and Ansible layout are documented.
* One bootstrap installs both `base` and `codeagent`.
* Debian 13 is the documented supported platform.
* Codex installs without authentication.
* Root-owned control files and dependencies exist at the agreed installed destinations.
* Enforced requirements prevent dangerous policy weakening.
* The base instructions load globally.
* The code-agent profile is selectable through the agreed launch mechanism.
* The initial focused skills are available.
* The first-wave tools are installed and functional.
* Ruff and Semgrep use the managed tool environment.
* Project dependencies remain separate.
* Local Semgrep rules have tests.
* Audit reports minimize sensitive contents and meet validated protection claims.
* The bootstrap succeeds on a fresh clone.
* The second run is idempotent.
* A second fresh clone produces the same functional result.
* Applicable installation, functional and policy acceptance tests pass, with any unmet requirement explicitly reviewed and documented.
* Documentation explains both how and why the system works.
* `v0.1.0` is tagged.

At that point, Step 3 begins: create the AgentGuard Lab project harness and use `ShellSquire[codeagent]` for real development.

[1]: https://developers.openai.com/codex/guides/agents-md "Custom instructions with AGENTS.md | ChatGPT Learn"
[2]: https://learn.chatgpt.com/codex/enterprise/managed-configuration "Managed configuration | ChatGPT Learn"
[3]: https://learn.chatgpt.com/codex/agent-configuration/rules "Rules | ChatGPT Learn"
[4]: https://developers.openai.com/codex/config-reference "Configuration Reference | ChatGPT Learn"
[5]: https://developers.openai.com/codex/skills "Build skills | ChatGPT Learn"

