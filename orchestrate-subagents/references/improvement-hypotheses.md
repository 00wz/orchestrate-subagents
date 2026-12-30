# Improvement Hypothesis Index

Each idea gets one line, regardless of the number of cases or its status. If you know the ID, go directly to the hypothesis card. Otherwise, search by problem or opportunity and proposed measure, including related topics and synonyms. Status, counts, evidence and decisions are stored only in the card. See the [registry maintenance instructions](registry-maintenance.md) for how to access and update the registry.

## Goals, expectations, and planning

- [H-001](hypotheses/H-001.md) — a different goal is substituted for the original → agree on material changes to format or scope before breaking down the task; scope reduction, prototype in place of the deliverable.
- [H-002](hypotheses/H-002.md) — an untested design is replicated → test a representative end-to-end example first; early trial, prototype, main workflow.
- [H-005](hypotheses/H-005.md) — feedback arrives late → allow an interim demonstration to the user without declaring readiness; expectations, feedback.
- [H-009](hypotheses/H-009.md) — a material area of the deliverable is missing from the plan → check that the subtask graph covers the requirements; decomposition, completeness.
- [H-012](hypotheses/H-012.md) — it is unclear how to investigate a domain-specific risk → choose a method and a benchmark; reference, example, expert, tool, domain-specific skill.
- [H-017](hypotheses/H-017.md) — necessary external prerequisites are missing at acceptance → identify and request them early; user-owned inputs, access, configuration, permissions, test environment.
- [H-018](hypotheses/H-018.md) — domain-dependent branches overlook useful specialist resources → assess available and discoverable tools before implementation; skill discovery, documentation services, compatibility, shared readiness.
- [H-022](hypotheses/H-022.md) — implementation alternatives are not compared → choose reuse, adaptation or bespoke implementation against actual constraints; reference implementations, examples, existing components, libraries.
- [H-025](hypotheses/H-025.md) — limited feature scope is mistaken for disposable quality → establish applicable quality expectations independently of scope; prototype, maintainability, testability, downstream use.
- [H-027](hypotheses/H-027.md) — a narrow modification changes neighboring properties unnecessarily → record and check the material properties to preserve against the existing result; baseline, collateral change, unchanged appearance and behavior, regression.
- [H-032](hypotheses/H-032.md) — a small continuation may bypass orchestration → signal role and continuity in the skill name and description; discovery, activation, iterative work, terminal role.
- [H-034](hypotheses/H-034.md) — open obligations disappear from recaps → maintain recoverable coordination state across context changes; compaction, resumption, handoff, decisions.
- [H-036](hypotheses/H-036.md) — scope outgrows the original organization → revisit ownership and retire obsolete assignments after material changes; expansion, replanning, redirection.
- [H-040](hypotheses/H-040.md) — a human decision can block only part of the work → map the decision to its dependent branches and evidence of completion; user input, authorization, acceptance, external gate.
- [H-041](hypotheses/H-041.md) — general preparation advice broadens the core → remove generic research and skill setup advice while retaining risk-specific verification; scope, brevity, discovery, installation.
- [H-045](hypotheses/H-045.md) — permission or technical access is mistaken for a personal prerequisite → verify completion or inapplicability before acting; authorization, human gate, external requirements.
- [H-046](hypotheses/H-046.md) — a reduced trial removes the property at risk → preserve the critical dimension in the smallest useful example; scale, variation, contrast, prototype.
- [H-052](hypotheses/H-052.md) — investigation expands without changing a decision → identify decisive evidence and a stopping condition; research scope, contrary evidence, retrieval cost.

## Delegation and handoff

- [H-004](hypotheses/H-004.md) — no one owns the whole deliverable → keep the coordinator accountable for integration and acceptance; ownership.
- [H-006](hypotheses/H-006.md) — verification cascades → justify delegation and repeat checks with a specific risk; tree depth, recursion, cost.
- [H-011](hypotheses/H-011.md) — a shared resource is scarce or two people own the same work → plan a fallback and explicitly transfer ownership; reassignment, limits.
- [H-013](hypotheses/H-013.md) — the recipient cannot access a result that was sent → hand off a self-contained result and flag the gap; missing report, transfer of materials.
- [H-021](hypotheses/H-021.md) — a failed or stalled critical branch leaves dependents waiting → use checkpoints and an explicit recovery path; progress reporting, interruption, replacement assignee, fallback.
- [H-023](hypotheses/H-023.md) — responsibility resets as existing work expands → return related extensions and regression checks to the established owner; continuity, follow-ups, iterations, maintenance.
- [H-024](hypotheses/H-024.md) — unnecessary implementation prescriptions discourage initiative → specify outcomes and binding constraints while allowing justified alternatives; delegation, design autonomy, concrete contracts.
- [H-026](hypotheses/H-026.md) — coordination and local decisions concentrate at the root → delegate coordination authority through a responsibility hierarchy alongside the dependency graph; workstream leads, recursive delegation, direct coordination, escalation, milestones, micromanagement, context cost.
- [H-028](hypotheses/H-028.md) — inherited history may consume context or anchor a new assignee, yet omit essential requirements → select a fresh, inherited or continued context deliberately and give a self-contained brief; clean context, selective transfer, reviewer independence, continuity.
- [H-030](hypotheses/H-030.md) — operational work crowds out oversight → delegate substantial execution that competes with coordination; division of labor, mixed roles, integration, accountability.
- [H-031](hypotheses/H-031.md) — small requests accumulate at the coordinator → hand indivisible work intact to a terminal executor; atomic tasks, follow-ups, recursion, role assignment.
- [H-033](hypotheses/H-033.md) — routine detail flows up the tree → report decisions, risks and inspectable evidence rather than operational histories; concise reporting, escalation, context load.
- [H-037](hypotheses/H-037.md) — individually cheap actions accumulate into recurring work → assess the series as a whole and reconsider ownership on recurrence; batching, follow-ups, cumulative cost, rechecks.
- [H-039](hypotheses/H-039.md) — multi-step contributors must read instructions they cannot use → require the skill by delegation capability and decision role; non-atomic, recursion, terminal executor, mandatory loading.
- [H-043](hypotheses/H-043.md) — state persists after a previous operation ends → verify resource availability for the next holder; reservation, release, shared environment, handoff.
- [H-050](hypotheses/H-050.md) — continuing assignments repeat setup → distinguish active unchanged instructions from missing or stale context; skill reload, reading frequency, resumption.
- [H-054](hypotheses/H-054.md) — a management chain relays the same task → add a layer only for narrower cross-agent decisions; recursion, scope, hierarchy.
- [H-057](hypotheses/H-057.md) — a verifier cannot start or return an assigned check → agree on a usable entry point and evidence route; access, execution, handoff.
- [H-058](hypotheses/H-058.md) — ownership is decided after detailed production begins → allocate the outcome before the first substantial operation; context, setup, initial assignment.
- [H-059](hypotheses/H-059.md) — a selected role must remain free of execution → explicitly reserve coordination duties and stop blocked branches; optional restriction, capacity.
- [H-061](hypotheses/H-061.md) — a contributor takes on leadership mid-assignment → require reading before the first coordination decision; role change, timing, promotion.
- [H-062](hypotheses/H-062.md) — overlap is mistaken for dependency → permit isolated preparation while gating consumption of unfinished inputs; parallelism, review preparation, resources.

## Integration and extensibility

- [H-007](hypotheses/H-007.md) — parts are incompatible → test the contract with a real adjoining component and an edge case; integration, format, units, side effects.
- [H-010](hypotheses/H-010.md) — ease of extension is unclear → trace what a representative addition would change and how to verify it; architecture, compatibility, maintainability.
- [H-019](hypotheses/H-019.md) — a technically uncertain external integration is implemented before its feasibility is established → test a small real-dependency journey early; unfamiliar runtime, external service, operational risk.
- [H-038](hypotheses/H-038.md) — checks consume incomplete parallel edits → coordinate publication or signal readiness of the affected inputs before integration; shared state, intermediate changes, handoff, stable window.
- [H-042](hypotheses/H-042.md) — parties agree to different proposals → designate who confirms the superseding terms; contract revision, conflicting assumptions, crossed messages.
- [H-044](hypotheses/H-044.md) — an extension requires synchronized edits to repeated definitions → assign one source of truth or check consistency; modularity, ownership, duplicated limits, compatibility.
- [H-053](hypotheses/H-053.md) — unrelated parts must change together → isolate independently evolving responsibilities and preserve or migrate contracts; modularity, compatibility, handover.
- [H-060](hypotheses/H-060.md) — a sequential transfer misses an early contract check → trigger it by dependency risk rather than scale; integration, handoff, edge cases.

## Acceptance and evidence

- [H-003](hypotheses/H-003.md) — local success is presented as meeting the goal → give two conclusions: correctness and alignment with the original request; completeness, readiness.
- [H-008](hypotheses/H-008.md) — an internal test substitutes for normal use → verify the normal user journey with a method suited to the criterion; input, entry point, end-to-end check.
- [H-014](hypotheses/H-014.md) — checks against different states are mixed → identify the version under review; revision, snapshot, stale result.
- [H-015](hypotheses/H-015.md) — a passing test masks a known objection → resolve the contradiction separately; negative finding, correction, blocking issue.
- [H-016](hypotheses/H-016.md) — someone else's report is presented as firsthand verification → establish the provenance and limits of the evidence; independence, secondhand account, primary material.
- [H-020](hypotheses/H-020.md) — a permissive substitute yields a false-positive integration check → test a representative violation of the verified real behavior; negative control, mock fidelity, external dependency.
- [H-029](hypotheses/H-029.md) — a reviewer sees the author's preferred verdict before assessing the work → isolate the initial assessment from inherited discussion and proposed conclusions; independent review, clean context, anchoring, self-review.
- [H-035](hypotheses/H-035.md) — a finished review is mistaken for acceptance → track each independent conclusion through correction and recheck; readiness, approval, blocked, premature closure.
- [H-047](hypotheses/H-047.md) — a check may not exercise its trigger → verify the condition separately from the response; test setup, observation window, reset, timing.
- [H-048](hypotheses/H-048.md) — independent checks share a blind spot → challenge the critical assumption with another method; verification diversity, correlated errors.
- [H-049](hypotheses/H-049.md) — a check changes after failing → preserve the discrepancy and justify the new test before rerunning; tolerance, relaxation, acceptance criterion.
- [H-051](hypotheses/H-051.md) — recurring checks require reconstruction → retain a proportionate replay method; reproducibility, regression, verification setup.
- [H-055](hypotheses/H-055.md) — an apparent success can mask a missing property → name a plausible false success and a distinguishing observation; proxy, evidence, counterexample.
- [H-056](hypotheses/H-056.md) — contributors need verification guidance without managerial instructions → consider a separately selectable verification skill; packaging, selection, coverage.
