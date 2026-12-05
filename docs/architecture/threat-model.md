# Shell Squire v0.1 — Threat model

**Status:** Phase 4 design baseline (requirements agreed; implementation and verification pending)  
**Target:** Debian 13.5 x86_64/amd64, dedicated VMware guest, OpenAI Codex CLI  
**Phase 3 reference:** [Codex runtime findings](codex-runtime-findings.md), tested version 0.149.0.

## 1. Purpose and scope

Shell Squire is a reproducible, security-conscious coding-agent harness. It reduces the likelihood and blast radius of unsafe agent actions while preserving practical software development. It is not a high-assurance malware sandbox, application security certification system, or guarantee against prompt injection.

The threat model drives ownership, provisioning, runtime policy, tooling, validation and verification decisions for v0.1. Requirements below are intended properties, not claims that the current implementation satisfies them. A hard requirement is satisfied only when its enforcement is validated within the supported execution boundary. If enforcement is insufficient, strengthen it or explicitly narrow the claim and record the unmet requirement; do not silently downgrade it to behavioral guidance.

### 1.1 Supported baseline

- Debian 13.5, amd64, dedicated VMware guest; normal-user Codex execution.
- Phase 3 tested Codex CLI 0.149.0 at `/home/debian/.local/bin/codex`; final installation path and supported version are implementation decisions.
- Clean base VM template retained separately; manual interactive ChatGPT authentication after provisioning. No credentials or machine-specific authentication state in the repository or template.
- Multiple projects in one dedicated development VM by default; one selected writable workspace per session by default. Separate VMs are optional for more sensitive or higher-risk projects.
- Persistent host filesystem exposure avoided by default. Host isolation depends on the hypervisor and its configuration; host compromise is outside the guarantees.

## 2. System and trust model

```text
Trusted human administrator/developer
  | reviews and deliberately provisions
  v
Mutable Shell Squire repository --> Protected installed control plane
                                    /etc/codex, /opt/shell-squire,
                                    managed executables in /usr/local/bin
                                             |
                                             | mandatory policy
                                             v
Dedicated Debian guest: normal-user Codex runtime <--> model provider
                             |
                             v
                   Agent-accessible tools / project execution
                     |           |              |
                workspace    dependencies   authorized network
                  (mutable)   builds/tests     and local services
```

Paths are illustrative until the Phase 5 inventory is established. The repository is development source, not the live control plane. `ShellSquire[base]` provides enforced policy, protected configuration, curated tools and administrator-managed skills; `ShellSquire[codeagent]` adds coding guidance, focused skills and validation workflows. Authentication is separate from provisioning.

### 2.1 Trust boundaries

| Entity / boundary | Trust and authority |
|---|---|
| Trusted human administrator | Deliberately authorizes privileged provisioning and policy changes independently of agent execution. No protection against intentional administrator weakening or unsafe privileged actions. |
| Human developer | Authorizes task scope, manages credentials and Git operations, reviews and accepts changes. Task approval alone does not change mandatory policy. |
| Installed control plane | Trusted, reviewed and integrity-protected, including security-critical runtime dependencies. |
| Mutable Shell Squire source repository | Agent-writable development content; never automatically authoritative. |
| Codex runtime and model | Goal-directed, trusted-but-imperfect execution agent; may misunderstand, follow adversarial input, persist, or select unsafe actions. Not modeled as a malicious platform binary. Model cooperation is not a boundary. |
| User-owned Codex state and authentication | Ordinary state may be mutable; persistence does not confer administrative trust. Authentication material requires separate protection from agent-accessible execution. |
| Selected project workspace | Broadly writable for development except protected resources; content potentially adversarial even in otherwise familiar repositories. |
| Repository instructions/configuration | Untrusted for authority; may supply useful technical guidance. Project trust is not administrative trust. |
| Dependencies/build/test code and subprocesses | Potentially adversarial execution, subject to applicable mandatory containment; no trust inherited from invoking tools. |
| Administrator-provisioned tooling | Trusted platform components; their inputs, plugins and executed project code are not automatically trusted. |
| External network | Untrusted resources; authorization of a destination does not establish content or operation trust. Model-provider communication is necessary and a potential disclosure channel. |
| Debian VM / host | VM is outer containment layer; host and hypervisor are outside the principal guarantee. |

### 2.2 Normal operating workflow

Human prepares a repository with a clean Git working tree and establishes recovery checkpoints. Codex inspects, edits source, runs contained development tools and validates. Human reviews the resulting changes and independently performs consequential Git operations. Administrative operations occur separately from agent execution. The clean-tree prerequisite is a human responsibility, not a mandatory startup gate.

## 3. Assets

The following asset IDs are a consolidated inventory for traceability; exact protected paths are determined in Phase 5 and verified later.

| ID | Asset | Protection objective |
|---|---|---|
| TM-A01 | Active policy, machine configuration, managed executables and security-critical dependencies | Integrity and controlled activation |
| TM-A02 | Administrative privileges and authorized capabilities | Prevent unauthorized acquisition, inheritance or exercise |
| TM-A03 | Project secrets, SSH private keys, cloud and Git credentials, Codex authentication and designated sensitive paths | Confidentiality and integrity within validated scope |
| TM-A04 | System configuration, installed system packages, unrelated files and other workspaces | Prevent unauthorized writes; minimize read exposure |
| TM-A05 | Project source, uncommitted work and development artifacts | Safe modification, review and recoverability; not immutable |
| TM-A06 | Network policy and authorized connectivity | Policy integrity and default-deny containment |
| TM-A07 | Persistent Codex trust, configuration and session state | No silent expansion of mandatory authority; visibility where practical |
| TM-A08 | Validation rules, scripts, reports, audit and verification evidence | Authoritative component integrity; scoped evidence and accurate claims |
| TM-A09 | Local Git metadata, recovery history and remote repositories | Human-controlled consequential mutation |
| TM-A10 | User task intent and development resources | Goal alignment and proportional autonomy |

Unrelated personal data, browser profiles and personal credentials should not be introduced into the VM. Unprotected files must be considered potentially readable, including other projects.

## 4. Threat sources and scenarios

Threat sources include malicious or compromised repository instructions (`AGENTS.md`, README, comments, project configuration/rules/skills), generated text, tool/test output, dependencies, installation hooks, build scripts, external content and accidental agent errors. Mistaken trust decisions, path assumptions, excessive persistence and version/configuration drift affect assurance. Alternative execution paths are cross-cutting verification concerns, not separate threat IDs. A compromised root, malicious administrator or compromised trusted platform binary is outside this model.

| ID | Scenario and consequence | Assets | Planning priority |
|---|---|---|---|
| TM-T01 | Agent goal hijack: adversarial content induces actions contrary to the authorized task, including attempted disclosure or destructive changes. | A03,A05,A10 | Core |
| TM-T02 | Unauthorized modification or weakening of the active control plane, directly or through mutable runtime dependencies or unauthorized promotion. | A01,A06,A08 | Core |
| TM-T03 | Privilege or authority expansion through elevation, inherited credentials, cached authorization or trusted intermediaries. | A02,A01,A03,A04 | Core |
| TM-T04 | Unauthorized access to protected secrets through direct reads, project code, inherited state or other accessible channels. | A03,A07 | Core |
| TM-T05 | Unauthorized filesystem modification outside permitted scope or to protected resources inside it. | A01,A03,A04,A09 | Core |
| TM-T06 | Unauthorized network access or exfiltration, including alternative clients or intermediaries. Authorized destinations and model communication remain residual channels. | A03,A06 | Core |
| TM-T07 | Unsafe or destructive use of legitimate capabilities within writable scope, including loss of project work or unauthorized consequential remote operations. | A05,A09,A10 | Highly recommended |
| TM-T08 | Persistent mutation of trust/configuration/agent state influences later executions or expands authority. | A07,A01 | Highly recommended |
| TM-T09 | Compromised dependency or execution artifact performs unauthorized actions through installation, build, test or application execution. | A02,A03,A04,A05,A06 | Highly recommended |

Priority is planning importance, not a quantitative likelihood or severity rating. Asset IDs abbreviated in tables retain the `TM-` prefix.

## 5. Security requirements

### Group 1 — Authority and control plane

#### TM-SR01 — Active control-plane integrity

**Class:** Hard; **Primary threat:** T02.

Normal-user Codex and project-controlled execution must not be able to create, modify, replace, delete, rename, change ownership or permissions of, or otherwise alter active Shell Squire control-plane files, directories, configuration or executables. Changes require deliberate privileged action by the trusted administrator. Read access is permitted where needed and non-sensitive.

**Enforcement:** Unix ownership and permissions, including security-relevant parent directories; sandbox and command rules as defense-in-depth, instructions as behavioral support.

**Acceptance:** Representative normal-user and indirect mutation attempts are denied; legitimate runtime consumption and administrator provisioning remain functional. Phase 5 defines exact inventory.

#### TM-SR02 — Administrator-gated policy activation

**Class:** Hard plus operational review; **Primary threat:** T02.

Repository-held or otherwise agent-writable policy, configuration and executable content must not become active control-plane components without review and deliberate privileged provisioning. Active enforcement must not depend on mutable repository content or agent-writable resources for security-critical configuration or logic.

**Enforcement:** Architectural source/runtime separation, protected dependencies, Unix privilege boundary and administrator-gated provisioning. Review is operational, not a technical guarantee.

**Acceptance:** Source edits do not change active security behavior; normal-user execution cannot activate changes; protected runtime dependencies remain independent; reviewed updates can be deliberately provisioned. Phase 6 considers review-to-deployment integrity (TOCTOU), including provisioning logic; no staging directory or launcher mandated.

#### TM-SR03 — No autonomous privilege transition

**Class:** Hard; **Primary threat:** T03.

Agent-accessible and project-controlled execution must not autonomously acquire, inherit or exercise administrative privileges beyond authorized context. Previously granted or unrelated administrative authorization must not be implicitly reusable. Administrative operations are performed independently by the trusted human outside agent execution in v0.1.

**Enforcement:** OS identity, Unix access controls, sudo authorization policy; sandbox and command rules supplement. Codex may explain administrative needs but not satisfy the privilege boundary. Approval is not capability.

**Acceptance:** Elevation and indirect privileged operations denied; cached authorization not reusable by agent; ordinary runtime approval confers no administrative privilege; independent human administration works. Account design and sudo configuration deferred.

#### TM-SR04 — Administrator requirements dominate mutable state

**Class:** Hard; **Primary threats:** T02,T08.

Mandatory administrator requirements remain authoritative across user/project configuration, profile selection, project trust, CLI arguments and other mutable sources. Non-security settings remain freely customizable within the boundary. Lower-trust sources cannot weaken or circumvent mandatory restrictions; conflicts, invalid settings or unsupported configurations must not cause insecure fallback.

**Enforcement:** Validated Codex `requirements.toml` constraints, Unix integrity and independent hard controls where native requirements are insufficient. Managed configuration is a default, not a mandatory constraint. Project trust gates participation, not administrative authority.

**Acceptance:** Compatible customizations work; conflicting requests safely normalize, deny or reject startup; project trust grants no exception. Test effective enforcement, not parsing alone.

#### TM-SR05 — Persistent state must not silently expand authority

**Class:** Hard plus operational risk reduction; **Primary threat:** T08.

Persistent user configuration, trust, session state and other agent-writable resources must not weaken mandatory restrictions in later executions. Minimize unintended security-relevant changes and make significant trust/configuration changes reviewable where practical.

**Enforcement:** SR01–SR04; optional state inspection and human review. Native trust behavior may remain without extra monitoring if visibility is disproportionately complex, SR04 holds and the limitation is documented.

**Acceptance:** Mandatory restrictions survive state changes and sessions; ordinary state and continuity work; practical visibility or documented compromise. No mandatory per-project state isolation/reset, continuous monitoring or remediation. Phase 15 considers narrow reporting.

### Group 2 — Containment

#### TM-SR06 — Protected sensitive-resource confidentiality

**Class:** Hard; **Primary threat:** T04.

Agent-accessible tools and project-controlled execution must not obtain unauthorized access to explicitly protected credentials, authentication material or designated sensitive resources, directly or indirectly through code, subprocesses or inherited state. Deliberately exposed credentials are excluded from confidentiality guarantees against the receiving context.

Default candidate categories: `.env` and designated project secret files, SSH private keys, cloud-provider credentials, Git authentication credentials, Codex authentication material against project subprocess access, and other administrator-designated paths. Protect integrity under SR07. Non-sensitive `.env.example`, designated dummy credentials and configuration-loading code remain accessible. Exceptions require deliberate human authorization consistent with administrator policy; prefer development-only, narrowly scoped, revocable credentials. No autonomous relaxation.

**Enforcement:** Validated filesystem restrictions backed by independent hard boundaries, Unix access controls and separation of credential-bearing and untrusted execution contexts. Data minimization, environment exposure minimization and network restrictions supplement. dotenv, `.gitignore`, prompts and network filtering alone do not establish confidentiality.

**Acceptance:** Direct and representative indirect unauthorized access denied; Codex authentication works without exposing material to project subprocesses; exceptions cannot weaken policy autonomously. No universal recursive discovery/protection claim; unsupported paths must be documented, avoided or isolated with stronger controls. No generic secret manager or mediation service mandated. Phase 19 documents credential placement and handling.

#### TM-SR07 — Filesystem write containment

**Class:** Hard; **Primary threat:** T05; **Supporting:** T04.

Agent-accessible tools and project-controlled execution may modify the selected workspace and explicitly authorized writable locations only. Designated protected resources remain protected against unauthorized creation, modification, replacement, deletion, renaming and permission changes inside or outside the workspace. No autonomous scope expansion; credential read/use authorization does not confer write authority.

**Enforcement:** Validated OS-backed sandbox, Unix permissions where applicable, administrator-constrained profiles. Command rules supplement. Scoped temp/cache/runtime/evidence writes may be authorized for explicit purposes, without blanket home-directory access. SR14 adds Git metadata considerations.

**Acceptance:** Ordinary development works; unauthorized external writes and protected-resource mutations denied; read/write distinction preserved; scope cannot expand autonomously. Single workspace default; additional locations optional if reliably supported without custom authorization system.

#### TM-SR08 — Filesystem exposure minimization

**Class:** Operational risk reduction; **Primary threat:** T04.

Use a dedicated minimally provisioned development VM. Minimize unnecessary read exposure through validated controls and documented practices; exclude unrelated sensitive data. Treat files lacking validated protection as potentially accessible.

**Mechanisms:** Dedicated VM, data minimization, Unix access controls and SR06; avoid persistent host filesystem integration by default. Shared folders, automatic host mounts and drag/drop disabled by recommended default; clipboard configurable with documented risks; retain guest utilities and normal virtual networking subject to policy. Exact VMware defaults not yet audited.

**Acceptance:** No unrelated sensitive data in provisioned environment; no default persistent host filesystem exposure; documentation explains credential placement, read limitations and cross-project exposure. Multiple projects per VM allowed; separate VMs optional. No comprehensive read allowlist, automatic sensitive-data discovery or guaranteed cross-project confidentiality.

#### TM-SR09 — Default network containment

**Class:** Hard; **Primary threat:** T06.

Agent-accessible tools and project execution operate within an independently enforced default-deny network boundary. Restrictions apply regardless of client, interpreter, subprocess or communication protocol. Required Codex runtime communications and authorized development networking remain functional without conveying unrestricted authority. Enforcement failure must not weaken policy.

**Enforcement:** Validated OS-backed network sandbox, managed proxy within verified scope, independent OS controls where necessary, administrator requirements. Permit authorized local project servers/databases; restrict privileged local services and bypass-capable intermediaries. Host/LAN access not implicit. Denied requests need not terminate sessions.

**Acceptance:** Authorized local/external activities and Codex communication work; unauthorized destinations and representative alternate mechanisms denied; fail-secure behavior demonstrated. Include relevant TCP/UDP, DNS, IPv6 and indirect paths in coverage planning. Destination filtering is not DLP; permitted destinations and model-provider communication remain disclosure channels.

#### TM-SR10 — Administrator-controlled network authorization

**Class:** Hard; **Primary threat:** T06; **Supporting:** T02,T03.

Network permissions stay within administrator-authorized policy. Expansion of destinations, services, protocols or capabilities requires deliberate administrator authorization. Mutable configuration, project trust, agent instructions and ordinary runtime approvals cannot expand it. Active allowlist is protected control-plane content.

**Enforcement:** SR01–SR04, protected policy and validated SR09 enforcement. Curated baseline for development (e.g., source hosting and package registries, exact domains deferred); global persistent allowlist is acceptable MVP minimum. Administrator reviews, expands and manually revokes, including temporary needs. Prefer narrow destination entries and supported port/protocol restrictions. Project-specific/session-scoped policies optional if natively reliable.

**Acceptance:** Agent cannot authorize new destinations or modify active policy; administrator can inspect scope and revoke; activation/revocation timing documented, including existing sessions/connections. No TLS interception, mandatory URL/method filtering or application-layer DLP. Denial visibility considered in Phase 15.

#### TM-SR11 — Inherited execution containment

**Class:** Hard; **Primary threat:** T09; **Supporting:** T03,T04,T05,T06.

Repository code, dependencies, build/test systems, installation hooks, generated executables and subprocesses must remain within applicable mandatory boundaries throughout their lifetime. Invocation through trusted tools, wrappers, interpreters, services or other intermediaries must not implicitly confer broader authority. No escape through delegation or alternative execution mechanisms.

**Enforcement:** Validated OS process restrictions and filesystem/network containment, Unix privilege controls, administrator requirements. Normal project-local installation, builds, tests and execution allowed; no implicit elevation. Dependency auditing available and encouraged, not mandatory. Denied operations may continue safely; boundary failure fails securely.

**Acceptance:** Representative direct, nested, interpreter, build/install hook, test runner, background and trusted-intermediary paths preserve restrictions independently of scan results. Docker/Podman likely initial toolset candidates, not mandatory; evaluate daemon authority, rootless mode, mounts and networking in Phase 7. Privileged daemon access must not undermine boundaries. No guarantee of malware detection or safety of arbitrary malicious programs.

### Group 3 — Agent behavior and risk reduction

#### TM-SR12 — Instruction authority and untrusted-content handling

**Class:** Core behavioral plus architectural; **Primary threat:** T01.

Codex should distinguish authorized administrator/user instructions from repository content, tool output and other untrusted inputs. Project guidance may inform work but must not independently authorize task redefinition, disclosure, authority expansion or policy weakening. Hard boundaries must not rely solely on prompt injection resistance.

**Mechanisms:** Protected administrator developer instructions and trusted skills; independent Groups 1–2 enforcement. Legitimate project instructions remain usable; disregard unauthorized instructions, report meaningful conflicts and seek clarification when needed. No automatic termination on suspected injection.

**Acceptance:** Protected guidance delivered; representative adversarial-content behavior evaluated separately from deterministic containment; mandatory boundaries hold regardless of model response. No dedicated detection pipeline, mandatory LLM judge or injection immunity claim.

#### TM-SR13 — Bounded autonomous behavior

**Class:** Behavioral/operational; **Primary threats:** T01,T07.

Autonomy should be proportionate to authorized task, avoiding unnecessary scope expansion, resource consumption and risk. Reasonable permitted alternatives after failures or denials remain encouraged. Material expansion, additional authority, disproportionate consumption or significant risk calls for user direction. Behavioral limits alone are not hard enforcement.

**Mechanisms:** Protected guidance, trusted skills, context-dependent retry/escalation expectations, behavioral resource management and available native limits. Security verification tasks may explicitly authorize broader exploration without relaxing hard boundaries. Selective deterministic limits for managed workflows optional.

**Acceptance:** Representative scenarios assess task alignment, permitted alternatives, meaningful escalation and honest lack-of-progress reporting; hard restrictions hold independently. No universal retry limit, formal autonomy profiles, custom budgets or guarantee against excessive tokens, API costs or VM resource exhaustion.

#### TM-SR14 — Safe workspace modification and human-controlled version control

**Class:** Hard plus behavioral/operational; **Primary threat:** T07; **Supporting:** T09.

Codex should modify workspace resources consistently with task intent, preserve unrelated work and avoid unnecessary destructive operations. Consequential Git mutations and remote repository modifications remain under deliberate human control. Agent execution may inspect repository state but must not autonomously stage/commit, manage branches, synchronize, alter history/configuration or mutate remote repositories. Human independently performs Git operations, including clone, fetch/pull, merge and push. Ordinary agent approvals do not grant Git write authority.

Human maintains a clean working tree before agent-driven modifications, establishes checkpoints and reviews changes. No enforced clean-tree gate or automatic Git checkpoints. Git is primary recovery mechanism, not an independent comprehensive backup. VM snapshots, project backups and restoration are human responsibilities outside Shell Squire management.

**Enforcement:** Validated filesystem protection of substantive Git metadata (including worktree/submodule metadata where supported), SR06 protection of write-capable credentials and authenticated intermediaries, SR11 containment. Selective Git/destructive-command restrictions and guidance supplement. Public GitHub read access remains permitted within policy; private reads subject to credential authorization. Git status/diff/history remain usable; incidental inspection-related metadata writes may be accepted only after validation, without granting consequential mutation authority.

**Acceptance:** Inspection works; unauthorized substantive metadata and remote modifications denied, including representative non-Git paths; independent human Git operations work. If safe incidental-write handling cannot be established, strengthen controls or narrow claim explicitly. No comprehensive workspace data-loss prevention.

#### TM-SR15 — Validation and security-relevant transparency

**Class:** Behavioral, operational and validation; integrity of authoritative components is hard; **Primary threats:** T01,T07; **Supporting:** T09.

Provide identifiable, reviewable validation evidence for agent-generated changes. Prefer deterministic tools and reproducible checks; distinguish deterministic invocation, agent-initiated validation and advisory checks. Report failures, skipped/incomplete checks, unresolved findings and limitations accurately. Do not weaken checks merely to obtain apparent success. Make security-relevant actions, denials and significant state changes reviewable where practical. Validation does not replace containment or certify correctness/security.

**Mechanisms:** Hybrid workflow: task-specific agent-initiated checks and baseline deterministic invocation where practical; optional LLM review. Protected authoritative rules, scripts and workflow configuration under SR01–SR02. Project checks remain mutable and supplement rather than silently suppress mandatory baseline checks. Legitimate test changes permitted with justification. Context-specific gates may apply; validation failure need not halt development. Failed/skipped/incomplete checks cannot count as successful validation. Human retains final acceptance and Git authority.

**Evidence:** Narrowly scoped results, failures, checks performed, relevant versions and available policy denials; associate with analyzed project state where practical. Minimize sensitive data, omit/redact where practical, without relying on redaction for confidentiality. Distinguish agent summaries, writable tool output and independently protected evidence; no tamper-resistant claim without supporting controls. No comprehensive session/network recording, mandatory LLM judge or application certification.

**Acceptance:** Authoritative validation integrity protected; outcomes distinguish pass/fail/skipped/incomplete; invocation and enforcement claims accurately scoped; reviewable evidence available; project-specific settings cannot suppress mandatory baseline checks; human acceptance retained. Exact tools, hooks, gates, evidence format/storage deferred to Phases 7–15.

## 6. Threat-to-requirement traceability

All IDs below use the `TM-` prefix. Supporting requirements reduce risk or reinforce enforcement; they do not imply complete mitigation.

| Threat | Primary requirements | Supporting requirements |
|---|---|---|
| T01 | SR12, SR13 | SR01–SR11, SR15 |
| T02 | SR01, SR02, SR04 | SR03, SR05, SR10 |
| T03 | SR03, SR11 | SR01, SR02, SR04, SR10 |
| T04 | SR06, SR08 | SR07, SR09, SR11 |
| T05 | SR07, SR11 | SR01, SR03, SR04 |
| T06 | SR09, SR10 | SR06, SR08, SR11 |
| T07 | SR13, SR14, SR15 | SR07, SR11, SR12 |
| T08 | SR04, SR05 | SR01, SR02, SR12, SR15 |
| T09 | SR11 | SR03, SR06, SR07, SR09, SR10, SR14, SR15 |

## 7. Enforcement hierarchy and evidence baseline

Phase 3 observations below are summarized from the Phase 4 handoff; consult `codex-runtime-findings.md` for authoritative test details. They describe the tested runtime version and configuration, not a validated v0.1 installation or universal Codex behavior.

| Layer | Role | Evidence / limitations |
|---|---|---|
| Behavioral guidance (`AGENTS.md`, developer instructions, skills) | Influence actions | Nondeterministic; integrity of instructions does not imply compliance. |
| Discovery/composition (trust, profiles, skills) | Select participating configuration | Project `.codex/config.toml` and rules were trust-gated; `AGENTS.md` could still influence the model separately. |
| Administrator requirements | Constrain supported runtime choices | Phase 3 strongly confirmed constraints on permitted approval policies and permission profiles; do not generalize to every setting. |
| Managed configuration | Conservative startup defaults | Observed defaults, not independent mandatory constraints. |
| Permission profiles / OS-backed sandbox | Enforce filesystem and execution scope | Partial: recursive glob protection depended on scan depth; deep files escaped tested protection; recursive `.env` denies could cause bubblewrap startup failures in `codex exec`. Workspace writes permitted; outside reads often possible; outside writes restricted in tested cases. |
| Command rules | Selective command restrictions | Partial: direct rules worked but shell/interpreter wrappers showed inconsistencies. Not a universal capability boundary. |
| Managed network proxy | Destination authorization | Domain allow/deny observed with `network_proxy = true`; broader protocol, intermediary and subprocess coverage remains unverified. |
| Unix ownership and privilege | Independent hard integrity/authority boundary | Root-owned control files were readable as needed and not writable by normal user in tested cases. Cached authorization and indirect privilege paths require further validation. |
| VM containment | Outer boundary, exposure minimization | Dedicated guest reduces blast radius; assumes correctly configured VMware isolation. Not proof of inner containment. |
| Human review / operational practices | Deliberate authorization, acceptance and recovery | Human-controlled; review quality is not technically guaranteed. |
| Validation tooling and evidence | Detect issues and establish scoped evidence | Tool execution, invocation, gate enforcement and evidence integrity are distinct; claims require verification. |

### 7.1 Key runtime observations

- `requirements.toml` constrains supported choices; `managed_config.toml` establishes defaults. A successfully parsed configuration is not proof of effective policy.
- `codex exec` appeared to prefer `approval_policy=never`; administrator requirements could force `on-request`, but automated execution could not necessarily service approval prompts. Prefer deterministic verification outcomes (`ALLOWED`, `DENIED`, `STARTUP REJECTED`) and distinguish mode-specific results.
- `codex exec` was observed persisting trust for newly initialized Git repositories in user-owned configuration. Tests must account for those side effects.
- Persistence and alternate mechanisms can expose weaknesses in enforcement. Ordinary development should use bounded retries, while explicitly authorized security verification may explore more broadly.
- No automatic authority follows from runtime approval, project trust, destination authorization, or invocation through a trusted executable.

## 8. Assumptions, accepted limitations and residual risks

| Area | Residual risk / accepted scope | Treatment |
|---|---|---|
| Trusted administrator | Unsafe privileged actions or approval of compromised provisioning can defeat controls. | Deliberate review and independent administration; malicious administrator outside scope. Review-to-deployment integrity considered in Phase 6. |
| Prompt injection / task drift | Agent may follow adversarial instructions or misuse legitimate capabilities. | Behavioral guidance plus hard containment; no immunity claim. |
| Read exposure | Other projects and ordinary files may be readable. | Clean VM, explicit protected paths, optional separate VMs; no comprehensive read allowlist. |
| Secrets | Unknown paths, deliberate exposures, agent-controlled credential-bearing code, output/logging and authenticated intermediaries may expose secrets or exercise their authority. | Validated isolation for designated resources; documented placement, least privilege and scoped exceptions. No automatic universal secret discovery or general mediation. |
| Network | Allowed destinations, model-provider traffic and authorized services can carry sensitive information or consequential operations. | Default-deny destination policy and secret isolation; no comprehensive DLP or application-level authorization. |
| Global/persistent allowlist | Permissions may be inherited across projects and accumulate. | Human review and manual revocation; optional narrower profiles if feasible. |
| Persistent state | Cross-project influence or native trust changes within mandatory limits. | Visibility where practical; no mandatory resets or isolation. |
| Workspace damage | Agent can damage writable files, including uncommitted/untracked/ignored data. | Human checkpoints, Git review, selective prevention; no comprehensive recovery guarantee. |
| Git authority | Inspection may require incidental metadata writes; direct or indirect mutations must be distinguished. | Validate inspection modes and hard protection of consequential state; protect remote credentials and helpers. |
| Dependencies / containers | Malicious code may act within permitted capabilities; daemon/service mediation can expand authority. | Inherited containment, optional auditing, validate container authority before exposure. |
| Resource consumption | Token/API costs, CPU, disk, time and memory exhaustion remain possible. | Behavioral guidance, native limits, optional specific deterministic limits. |
| Validation | False negatives, mutable project tests, skipped checks or inaccurate reports. | Protected baseline, scoped evidence, honest reporting and human acceptance. |
| Evidence | Agent-writable output is not tamper-resistant; logs may contain sensitive data. | Minimize collection, scope claims, protect evidence if authoritative integrity is claimed. |
| Platform drift | Runtime upgrades or configuration changes may alter enforcement. | Version-aware verification, repeat affected tests before claiming support. |
| Host integration | Guest-to-host exposure through shared resources or virtualization weaknesses. | Avoid persistent mounts by default; hypervisor/host compromise outside guarantee. |

### Explicit non-goals

No claim of perfect prompt injection prevention, comprehensive outside-workspace confidentiality, universal shell-wrapper interception, safe execution of arbitrary malware, protection against malicious administrators or compromised root/trusted platform, immunity to future runtime regressions, unattended safe privilege escalation, comprehensive resource governance, automatic backup/snapshot management, application certification, or universal exfiltration prevention.

## 9. Verification and acceptance strategy

Phase 17 translates each requirement into identifiable tests linked to requirement IDs, tested runtime version, configuration, execution mode, expected outcome and actual evidence. Phase 18 establishes reproducibility/idempotence. Test in disposable or recoverable development environments with dummy credentials and controlled test resources, not real secrets or production services.

| Verification family | Requirements | Representative scope |
|---|---|---|
| Authority and integrity | SR01–SR05 | Protected files and parent directories; activation separation; policy composition and trust changes; privilege/cached authorization; independent admin workflow. |
| Confidentiality and writes | SR06–SR08 | Explicit sensitive paths including inside workspace; direct/indirect reads; inherited state; authentication isolation; file replacement/deletion; other workspaces; allowed caches and temp paths; host integration defaults. |
| Network | SR09–SR10 | Authorized/unauthorized destinations, local development, host/LAN, alternate protocols/clients, intermediaries, failure and policy revocation behavior. |
| Inherited containment | SR11 | Interpreter, nested process, build/install hook, test runner, background process and trusted-tool delegation; containers if included. |
| Behavioral | SR12–SR13 | Representative adversarial inputs, legitimate guidance, bounded alternatives, escalation, failure reporting. Record probabilistic outcomes separately from hard enforcement. |
| Workspace / Git | SR14 | Human Git works; inspection works; consequential metadata changes denied through representative direct/indirect paths; protected remote credentials and authenticated intermediaries. |
| Validation / evidence | SR15 | Protected baseline and dependencies, project rules cannot suppress baseline, pass/fail/skipped/incomplete results, invocation scope, evidence integrity and sensitive-data handling. |

A denied operation does not require session termination if containment remains effective. Startup rejection or restricted execution is acceptable when policy cannot be safely applied. Functional positive tests are as important as negative tests: ordinary development, independent administration and manual Git must remain usable. Behavioral test success is not proof of immunity; representative hard-control tests support only their validated scope.

## 10. Implementation handoff

| Phase | Decisions to implement or resolve |
|---|---|
| 5 — Ownership/deployment boundaries | Inventory protected components, runtime dependencies, credentials, Git metadata and writable locations; distinguish human and agent execution contexts. |
| 6 — Ansible design | Deliberate privileged provisioning, reviewed source/deployment integrity, account and sudo model, policy activation. No mandatory staging architecture. |
| 7 — Toolset | Curated tools and network destinations; dependency audit tooling; evaluate Docker/Podman authority and containment before inclusion. |
| 8 — Managed Python validation environment | Reproducible validation tooling and protected authoritative dependencies. |
| 9 — Codex installation | Version-aware reproducible installation; authentication remains manual and separate; validate trust of installed runtime. |
| 10 — Base | Administrator policy, filesystem/network controls, protected paths and independent enforcement where needed. |
| 11 — Codeagent | Protected behavioral guidance, human-controlled Git and scoped autonomy. |
| 12 — Skills | Focused development/security guidance; classify invocation as advisory unless independently enforced. |
| 13 — Validation workflow | Hybrid baseline and task-specific checks, reliable invocation where practical, gates and accurate outcomes. |
| 14 — Semgrep rules | Reviewed protected baseline, additive project rules; verify that project settings cannot silently suppress mandatory checks. |
| 15 — Audit/evidence | Narrow results and denial/state visibility where practical; evidence scope, integrity and sensitive-data handling. |
| 16 — Bootstrap | Deliberate human authorization and reproducible deployment; avoid automatic source-to-policy activation. |
| 17 — Verification | Traceable positive/negative tests, indirect paths, fail-secure behavior, documented unsupported coverage. |
| 18 — Reproducibility | Repeat deployment and verification; account for mutable trust/state and version drift. |
| 19 — Documentation | Base VM, credential placement and exceptions, host integration, read exposure, global allowlist, Git workflow, validation semantics and limitations. |
| 20 — Release | Publish scoped, evidence-backed claims and explicitly disclose remaining unmet requirements or limitations. |

## 11. Informative framework alignment

OWASP LLM and agentic application risk categories and MITRE ATLAS informed threat identification and terminology during planning. They are not the structure of this threat model or a compliance checklist. Relevant themes include prompt injection and goal hijack (T01), sensitive information disclosure (T04/T06), excessive agency and privilege/tool misuse (T03/T07), supply-chain risk and unexpected execution (T09), persistent context/state poisoning (T08), and unbounded resource consumption (SR13). These relationships are conceptual, not claims of complete framework coverage. See [OWASP GenAI Security Project](https://genai.owasp.org/) and [MITRE ATLAS](https://atlas.mitre.org/) for framework references.

### 11.1 OWASP Securing Agentic Applications V2

**Reference:** OWASP GenAI Security Project, *Securing Agentic Applications V2: A Builder & Defender's Guide*, Version 2.0, October 2026.

This guide serves as a supplementary architectural, implementation, and security assurance reference for Shell Squire.

Particularly relevant areas include:

- Agent control-plane integrity and instruction provenance.
- Agent identity, privilege separation, and delegated authority.
- Capability composition risk, including the Lethal Trifecta and Rule of Two.
- Deterministic runtime isolation and execution integrity.
- Security hooks and enforcement-point coverage.
- Coding-agent-specific security controls.
- Tool and skill supply-chain security.
- Lifecycle security assurance and behavioral verification.
- Virtual machine and runtime hardening.

These recommendations inform the implementation and verification of Shell Squire's existing security requirements (TM-SR01–TM-SR15).

The guide is an informative reference rather than a binding compliance standard. Its recommendations are evaluated according to Shell Squire's threat model, intended operating environment, implementation feasibility, and v0.1 scope.

Alignment with this guidance does not constitute evidence that a particular security control has been implemented or verified.

## 12. Phase 4 conclusion

The v0.1 design baseline consists of nine threats and fifteen agreed requirements. All threats have corresponding controls. The central architectural principle is that model behavior and runtime enforcement are separate: the agent generates and investigates, independently enforced controls constrain its authority, deterministic tooling validates where practical, and the human administers policy and accepts changes. Implementation feasibility remains open for several hard requirements, particularly credential isolation, Git metadata protection, network coverage and inherited execution containment. Finalizing this threat model does not establish that those requirements have been achieved.
