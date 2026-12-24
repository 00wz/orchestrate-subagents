# Maintaining the Improvement Registry

## Who uses the registry and when

Work on the underlying task does not require opening the registry. During the [retrospective](maintenance.md), participants, including the coordinator, do not read the index, the hypothesis cards, or these instructions, and do not receive a summary of them. Each participant records their own observations first; the agent tree then finishes aggregating them.

Only after that, **only the root agent, and only on a separate, explicit request from the user**, carries out the requested operation: read-only analysis, recording evidence, or considering a change. Do not delegate reading or editing the registry to the subtree. Do not add an entry automatically after every run. A direct request to change the maintenance procedure itself or the storage structure is a separate operation. It does not require a task retrospective or an evidence threshold, and it does not itself create evidence or a decision to accept a hypothesis.

## What can be carried over

| In the source materials for the task, **outside the distributed repository** | In the skill |
|---|---|
| The original record made before reading the hypotheses, the precise observation, feedback, the verification record, who checked what and how, and links where needed. When recording evidence, keep the mapping from its assigned `S` back to the original case here as well. | The generalized orchestration problem, proposed measure, transferable observation, type and strength of evidence, limitations, and decision. `H`, `E`, and `S` are internal registry numbers, not environment identifiers. |

Apply this filter **throughout the package**, including the main text, examples, index, filenames, cards, and decision history. Do not copy project names or requirements, implementation excerpts, task commands or logs, verbatim messages, people's names, accounts, system session or agent IDs, local machine paths, links to working materials, or other identifying details. Making an absolute path relative or moving a raw log to another directory in the repository does not solve the problem. Links between the skill's own documents must be relative. Do not create an external archive of primary materials without a separate need and permission.

Before writing, ask whether a reader who has not seen the original project will understand **why** the measure is proposed and **what the observation does not prove**. For example: “The user reported a failure on the normal path; the reviewer called an internal operation and did not reproduce the failure firsthand.” If removing the details makes the evidence unclear or makes it impossible to tell the case from a duplicate, do not invent facts or increase the count. State the limits of verification. Add later corrections separately, explaining what changed in the conclusion and why. Do not restore the original quote or overwrite the original assessment.

## How to find an entry and what to change

1. **Find the idea, not the session.** If you know the `H` ID, open `hypotheses/H-NNN.md` directly. Otherwise, search the [index](improvement-hypotheses.md) by problem, action, and synonyms. Check neighboring topics if the proposal spans more than one. Read only the candidate cards. If the search is ambiguous or finds nothing, compare the wording against the other short index entries; do not read all the evidence in sequence. Matching words do not necessarily mean the problem and proposed measure are the same.
2. **Establish the source.** One unit of experience is one completed task in the domain, in its original session. Continuations in other sessions, participants, repeat checks, and later clarifications all belong to the same `S`. If an ID has already been assigned, use the one in the task materials. For a genuinely new case, search the cards only for `S` IDs in evidence lines and take the next number after the highest one (the first is `S-001`). Record it in the task materials or tell whoever holds them. No separate source file is needed. When merging copies, check for collisions **before** writing. If the provenance or previous ID cannot be recovered, do not create a supposedly independent case: defer recording it, or add only an uncounted clarification to an established source.
3. **Match the proposal.** If the problem and measure are the same, add to the existing card; repeating the same observation from the same `S` adds nothing. For a clarification from the same case, append a correction to the existing `E` without rewriting the original observation or assessment. [Review the formulation](#revising-a-hypothesis) against the accumulated evidence. When merging or superseding cards, preserve the old IDs, decisions and links.
4. **Make the smallest change needed.** Assign a new hypothesis the next number after the highest `H` in the index, give it its own card, and add exactly one searchable line under the appropriate topic. If you rename a hypothesis, keep its ID and update the same line. Assign new evidence the next `E` number within the card. Do not reuse assigned IDs. Put the case ID `S` next to `E` without a link. Add a provenance caveat directly to the evidence only if it affects its weight or whether it counts: for example, the proposal was made before the cards were read, but agreement came later. When adding evidence, do not rewrite the index if the meaning and search terms are unchanged.
5. **Check the entry.** An index link points to one card. Every `E` has an `S`, and the same case has the same ID in all cards. The counter matches the number of **distinct counted** `S` IDs in the card after applying recorded corrections. A correction or later agreement does not become a new confirmation. Apply the filter for transferable content to the changed lines, including titles and links. Tell the user what was added, what was deliberately not counted, which questions remain open, and whether the rule currently in force changed.

## Revising a hypothesis

The proposal is a synthesis of the evidence, not a quotation from the first contributor. When adding evidence and again before acceptance, review the problem, proposed action, rationale, scope, expected benefit and limitations.

- **Same measure:** Improve wording in place. Clarify applicability or remove unsupported assumptions as the evidence warrants. For revisions beyond copyediting, record what changed and why under **Decisions and corrections**. Reassess each existing `E` against the revised proposal, noting any change in counting by `E` ID without overwriting the original record. Recalculate the count of distinct qualifying `S` IDs using those corrections. If a pending proposal falls below the threshold, return it to **collecting evidence**.
- **Different measure:** A materially different solution or an addition that could be adopted independently belongs in a separate hypothesis. Use a matching card or create a new `H` and cross-reference it as needed. Do not double-count sources or automatically transfer confirmations. Changing a recommendation into an obligation is a substantive change, not a wording fix.
- **Existing rule:** A proposal to weaken or remove an adopted rule needs its own hypothesis linked to that rule and its original card, if any. Preserve the earlier decision. Apply the same evidence threshold and acceptance procedure as for an addition. A lack of demonstrated benefit alone does not establish harm or redundancy. Revising a card does not itself change the rule in force.

## How to weigh evidence and make decisions

- Independent confirmation requires **a different task and a different original session**, an independently formulated proposal made before reading the registry or hearing a summary, and an observation that supports the need for that specific measure. Do not count later agreement, duplicates, indirect signals, or unclear provenance. If coverage is incomplete or the required order was not followed, identify exactly which parts of the record can be used and which cannot.
- Distinguish firsthand observation, direct feedback, reviewed material, and secondhand accounts. Preserve conflicting results, limitations, and negative or null effects. Inaccessibility of primary material does not refute the evidence, but it does not justify claiming to have verified it firsthand. **Observed problem ≠ expected benefit ≠ verified effect.** Record the need for a rule separately from what happened when the rule was later applied.
- Statuses: **collecting evidence**, **threshold met — review required**, **being tested**, **accepted**, **rejected**, **superseded**. Do not delete closed cards; they are still useful for finding duplicates. By default, **three independent confirmations of need** make a hypothesis eligible for review, not for implementation. Before deciding, assess causality, counterevidence, transferability, and the cost of the measure. If the effect has not been tested, propose a limited test rather than promising a benefit.
- Accepting a registry hypothesis requires meeting the threshold, completing the analysis, and receiving **a separate, explicit request from the user**. In the card, tie the decision to the confirmations and rationale, include a relative link to the changed instructions, and record the result of any follow-up verification. Record a negative result just as you would a positive one. Editorial review of the wording does not demonstrate an effect in practice. Directly editing the procedure does not waive these requirements for other proposals.

## Applying an accepted change

Implement only the supported scope of the accepted measure. Adapt the wording for clarity, brevity and consistency with the skill. Do not introduce new requirements, restrictions, exceptions, implementation mechanisms or conditions of applicability, or change the force of an existing instruction, unless the accepted measure specifically covers that change. Handle any additional idea separately through the proposal and acceptance process.

Check the full change, including deletions and replacements, in both directions:

1. **From the hypothesis to the skill:** Is every material part of the accepted measure represented, with the same scope, exceptions and degree of obligation?
2. **From the skill to the hypothesis:** Which part of the accepted measure justifies each change in behavior? Check neighboring rules for side effects, including permission becoming obligation or advice becoming prohibition. Revert any unsupported change before finalizing.

## Minimum format

**Index line:** `[H-NNN](hypotheses/H-NNN.md) — problem → distinguishing action; terms readers might use to find it.` Do not copy histories, counts, or decisions into the index: the card is the only source for them.

**Card `hypotheses/H-NNN.md`:**

```markdown
# H-NNN. Short name of the measure
- Status: collecting evidence.
- Change type (optional): add / modify / weaken / remove / merge.
- Proposal and rationale:
- Expected benefit and limitations (potential harm or limits of applicability):
- Independent confirmations of need: 0 / 3.
- Verified benefit of the change to the skill: not tested.

## Evidence
- H-NNN/E-NNN · S-NNN · counted / not counted (reason).
  Generalized observation, source type, limitations, and result of applying the measure, if any.

## Decisions and corrections
- Where applicable: date, rationale and limits of the decision, link within the skill, and follow-up verification.
```
