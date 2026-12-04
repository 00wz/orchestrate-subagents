---
name: orchestrate-subagents
description: >-
  Use this skill when a task can be usefully divided into subtasks, phases, or domains and delegated to subagents. Do not use it for atomic tasks where coordination costs more than doing the work directly.
---

# Completing Tasks by Delegating to Subagents

When needed, use available sources before starting the task to find the necessary information, study the domain, identify best practices and ways to carry out the task (including with AI), and find and install relevant skills. For a material domain-specific risk, identify the property that needs to be established and justify a suitable verification method, expert, authoritative source, or representative example before committing work that depends on it. If a key reference is specified, state which property of the deliverable will be compared with it and how. Choose an approach that distinguishes success from failure under the relevant conditions; do not add separate research or tools when the available method adequately addresses the risk.

Before breaking down the task, briefly record the user's original goal, the expected deliverable and its format and scope, the primary use case, the success criteria, and any material assumptions. Do not substitute the derived specification for the original goal. Get the user's explicit agreement to any material reduction in the deliverable, including replacing a full implementation with a prototype or using a simpler format. Telling the user what you decided does not constitute agreement. Clarify only material uncertainties; do not ask for separate approval for every reversible technical decision.

When there is a high risk of misinterpreting the intended result, validate a minimal, representative end-to-end example using real content before scaling up content production and formatting. The example should test the main user workflow and questionable assumptions, not just individual components. Do not create a separate prototype for its own sake if the risk is low or if the check would duplicate an inexpensive implementation. An early example does not replace the full deliverable or constitute an agreed reduction in scope.

Break the task down into subtasks and represent the plan as a subtask graph. The plan may span one or more iterations.

Before starting parallel implementation at scale, agree on the key constraints governing how the parts interact and test their edge cases using real materials and adjacent parts of the deliverable. Where compatibility depends on them, account for data semantics and formats, units and conventions, operation order, and side effects. Matching interface names is not enough. Limit the contract to the integration points that matter. If assumptions change, agree on the revised contract and rerun the affected checks; do not let an early agreement prevent useful changes.

Expect work to sometimes deviate from the plan. Revise the plan when it does, adding subtasks as needed. Avoid getting stuck trying to resolve an issue yourself instead of delegating it to a subagent.

Delegate subtasks to subagents as the plan progresses. Do not start a dependent subtask until its blockers have been completed and verified. Subtasks may run in parallel if they do not overlap and resources allow it.

Choose whether to create a new subagent or reuse an existing one based on what makes sense for the subtask. If a subagent's work needs further refinement or correction, return it to the same subagent.

Handle work yourself ONLY when it is not worth delegating. If you find yourself doing prolonged unplanned work on your own, revisit the plan.

Assign someone to verify representative user journeys and critical transitions in the integrated deliverable through its normal entry points and under normal delivery conditions. Distinguish between reading code, calling an internal API directly, exercising the actual input mechanism or user interface, assessing visuals or audio, and testing sustained use. One kind of verification does not substitute for another. For each material criterion, record the identifiable version or state of the deliverable tested, the method and conditions of verification, what was observed, and what remains unverified. If the deliverable changes, rerun affected checks and explain why any retained evidence still applies. Keep unrelated work moving when the part under review can be isolated; do not combine results from incompatible states. The presence of a handler, a flag change, or a prepared state does not establish that the entire normal path works. Choose checks based on critical risks rather than requiring a manual run of every atomic task or an exhaustive test of all combinations. If a necessary check is unavailable, report the gap rather than treating it as a PASS.

Give an independent reviewer the original user request, any agreed changes to the goal or scope, the success criteria, and the derived specification. The reviewer may challenge derived criteria that displace the original goal and must give two separate conclusions:
- Whether the implementation or content is correct within the scope actually verified.
- Whether the result meets the original goal, including completeness and the primary use case.

For each conclusion, state the evidence and any material limits of the verification. A favorable review is not direct user feedback; do not claim that subjective suitability has been established without confirmation. Do not report the whole task as complete until the independent reviewer has confirmed readiness on both counts. A local technical PASS is not enough. If a material requirement has not been met or verified, keep working and adjust the plan. If you need unavailable information or a user decision, explicitly identify the open issue and ask for what is missing. Narrowing the goal requires explicit agreement, not just a caveat about what the PASS covers.

When delegating a NON-ATOMIC subtask, explicitly require the subagent to load and read this skill before taking any action on the task, without exception.

After completing the assigned task, read the [skill improvement and maintenance instructions](references/maintenance.md) only if the user or parent agent requests it.
