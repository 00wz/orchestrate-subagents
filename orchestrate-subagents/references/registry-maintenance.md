# Maintaining the Improvement Registry

## Authority

Only the root agent may read or edit the registry, including the [cleanup queue](cleanup-candidates.md). After the [retrospective](maintenance.md), perform only the operation separately and explicitly requested by the user: analysis, recording findings, review, editorial cleanup or adoption. Recording covers hypotheses, evidence and cleanup candidates, not running trials or applying changes. Never delegate registry work or record a run automatically.

A direct request to change the maintenance procedure or storage structure requires neither a task retrospective nor an evidence threshold. It supplies no evidence or authorization to adopt a hypothesis.

## Separate the records

- **Outside the distributed repository**, retain the original independent assessment, precise observations, feedback, verification records, sources and the mapping from case ID `S` to the original task. Do not create a separate archive without need and permission.
- **Throughout the skill package**, including filenames, examples and history, keep only generalized problems, proposals, evidence, limitations and decisions. Omit identifying details, project requirements, code, commands, logs, quotations, names, accounts, environment IDs, local paths and links to task materials. Use relative links between skill documents. `H`, `E` and `S` are registry numbers only.

A reader unfamiliar with the task must understand why the measure is proposed and what the evidence does not prove. If generalization obscures the finding or prevents deduplication, do not count it.

## Recording hypotheses and evidence

A hypothesis may come from a failure, a successful practice, an unrealized opportunity or a thought experiment. Registration requires neither a demonstrated defect nor a verified benefit. Keep observations, conjectures and experimental results distinct.

1. **Find the measure.** Open a known `hypotheses/H-NNN.md` directly. Otherwise search the [index](improvement-hypotheses.md) by problem or opportunity, action and synonyms, including adjacent topics. If unclear, compare the remaining index lines. Read only candidate cards. Match both the intended improvement and the measure, not keywords alone.
2. **Identify the case.** One completed task in its original session has one `S` across all cards, participants, iterations, later sessions and corrections. Reuse its recorded ID. For a new case search only evidence lines for `S` IDs and take the next after the highest, starting at `S-001`. Record the mapping in the task materials or notify their holder. Check collisions before merging copies. If provenance or a prior ID is unresolved, defer or append a clarification without credit to an established case.
3. **Filter each proposed instruction**, even within a compound sentence. What problem or unrealized opportunity does it address? What decision might differ from current guidance? Would dropping this clause change that decision? Omit redundant or unrelated prescriptions, not promising alternatives merely because they are untested or lack consensus. Preserve necessary limits and counterevidence. Route independently adoptable changes or different solutions to separate hypotheses; cross-reference as useful. Never transfer counts automatically.
4. **Preserve the independent position with each new `E`.** Record what happened separately from the action, limitation or objection proposed before registry exposure. A short paraphrase or reference to an identical, preserved earlier position suffices. Do not point only to a mutable summary, require a novel variant, or reconstruct missing proposals from the card. Leave legacy records intact.
5. **Use stable IDs.** Allocate the next `H` after the highest in the index and the next `E` within its card. Never reuse IDs. Skip duplicate observations. Append clarifications or corrections by `E` ID with their reasons; never overwrite the initial assessment. Preserve IDs, decisions and links when merging or superseding. Add one index line per new card; update it only for changes to its title, meaning or search terms.

## Revising a hypothesis

Keep one working synthesis per card. With each new entry, compare the problem, action, rationale, scope, expected benefit and limits against all evidence and positions. Revise when warranted, not on every addition. If a material alternative or objection does not change the synthesis, briefly explain why.

Before adoption, derive the narrowest supported measure from the cases, then compare it with the working synthesis. Weigh directness, counterexamples, transferability and cost. Agreement on a problem does not establish agreement on a solution, its exceptions or its force. Account for material dissent. Apply the same instruction filter used at registration.

For a substantive revision of the same measure, record the old and new meaning and why they differ. Reassess every `E` for and against the revision. Record changes to case scores by `S` and affected `E` IDs with reasons, then recompute the balance. Adding an exception does not automatically erase opposition or preserve support. Revising a card never changes an adopted rule.

## Counting and decisions

**One threshold: balance ≥ 3 triggers review, not adoption.** The balance is the number of supporting cases minus the number of opposing cases. There is no separate threshold for volume, rejection or adoption. Evidence has no scoring categories or weights. A balance is not a measure of practical benefit.

**Independence.** Give each hypothesis one current score per `S` across all contributors, iterations and corrections. Each additional nonzero score requires a **different task in a different original session**. For either sign, the relevant proposal or objection must precede exposure to the registry, summaries of its hypotheses or the same measure supplied by someone else. Exclude duplicates, later agreement, indirect signals and unclear provenance. Identify which parts qualify if independence or coverage is partial. A targeted test of a known idea is not an independent proposal: keep its results for review, not as another score.

**Assess the case, not the number of reports.** Consider all relevant evidence together against the specific action, purpose, scope and exceptions, not just the problem. State the reason for one of these values:

- `+1` — an independent, substantiated reason to make this change. A successful practice or reasoning from a better achievable outcome can suffice without an observed failure. Explain the link to the proposed decision.
- `−1` — an independent, substantiated reason against this change as proposed, such as a concrete adverse effect or a conflict under applicable conditions. Lack of proof, non-use and objections to a different or stronger measure are not opposition.
- `0` — inconclusive or materially conflicting grounds without a clear direction, no bearing on the specific measure, or no qualifying independent basis. Explain the limitation. An additional ineligible report does not cancel other qualifying evidence in the same case.

Distinguish observation, reasoning and trial results in the narrative. Identify firsthand observations, direct feedback, reviewed material and secondhand reports. Unavailable primary material is neither refutation nor firsthand verification. Preserve contrary, negative and null results even when they do not affect the balance.

Keep one row per case under **Case assessments**, citing all its evidence IDs. When the evidence or assessment changes, update that row and record the reason and any prior and replacement scores in **Decisions and corrections**. Never add a second score to offset an error. Historical labels and totals remain part of the original record, not current scores. When migrating, read prior corrections and reassess previously excluded material as well; do not infer a vote from a legacy label.

Mark a collecting measure at or above the threshold **threshold met — review required**. If the balance falls below three before adoption, return a pending measure to **collecting evidence**. Never automatically accept, reject, revoke or reopen a closed decision. Retain **being tested**, **accepted**, **rejected** and **superseded** as distinct statuses. During review, weigh provenance, practical limits and contrary findings. Resolve material objections before adoption regardless of balance. If benefit is untested, propose a bounded trial; running one is not required for review or adoption.

Adoption requires the same threshold, completed analysis and a **separate explicit user request**. Record the date, case evidence for and against the decision, rationale, limits, relative link to the changed rule and any follow-up results, including failures.

## Editing and pruning

**Cleanup candidates.** During authorized recording, preserve a material question about an existing passage even when no harm or remedy is established. Use one line in the [cleanup queue](cleanup-candidates.md): a stable `C-NNN` identifier, a relative link and the passage's function, the concern and any limits on the observation. Reuse an existing entry for the same concern. A candidate is a question, not a vote. Neither a case count nor a proposed change is required. The queue is not a prerequisite for registering hypotheses.

**Review.** On an explicit request, examine relevant candidates or a selected part of the active text, including passages with no prior entries. Check the available primary records for opportunities, actual use, protective effects and overlap. State the limits of coverage: silence in earlier reports does not establish non-use. Consider retaining, investigating, condensing, merging, clarifying, relocating, narrowing, replacing or removing the passage. Check for exceptions worth preserving. Review alone does not authorize edits.

**Disposition.** Apply the rules below according to the effect of the change, not its size. Making required guidance optional can change behavior. When a hypothesis covers the proposed remedy, refer to its card rather than keeping a second evidence history. Never convert earlier observations into votes automatically. When authorized to close a candidate, preserve its identifier and disposition in the relevant card or change history and remove it from the pending list. Do not reuse retired identifiers.

**Editorial cleanup** needs explicit user authorization and an equivalence check, not three cases. For each cut, merge or rewrite, locate the surviving meaning and look for a situation where the actor, action, conditions, exceptions or degree of obligation would differ. Check neighboring rules. If equivalence is uncertain, do not apply the edit as cleanup.

**Behavioral changes** follow the hypothesis process. To weaken or remove an adopted rule, open a separate hypothesis linked to that rule and its original card, if any. Preserve the earlier decision. Apply the same balance threshold and authorization as for additions. Assess independent grounds for and against the specific change. Non-use, missed applications or uncertain benefit alone justify neither sign; nothing expires automatically.

## Applying an accepted change

Before appending an accepted instruction, examine existing guidance addressing the same decisions or failure modes. Prefer integrating the change into that guidance when its meaning, scope, exceptions and force can be preserved without duplication.

Check both directions: the edit must implement every material part of the accepted measure, and every changed instruction must be justified by it. Preserve its scope, exceptions and force. Revert unsupported additions, omissions and side effects before finalizing.

## Minimum format and checks

**Index:** `[H-NNN](hypotheses/H-NNN.md) — problem or opportunity → distinguishing action; search terms.` Keep counts, status and history in the card only.

```markdown
# H-NNN. Short name of the measure
- Status: collecting evidence.
- Change type (optional): add / modify / weaken / remove / merge.
- Working proposal and rationale:
- Expected benefit and limitations:
- Evidence: **+0 / −0** · Balance: **0 / 3**.
- Verified benefit of the change to the skill: not tested.

## Case assessments
- S-NNN · 0 · E-NNN — reason for the current case score (+1, 0 or −1).

## Evidence
- H-NNN/E-NNN · S-NNN · Context, source, observation or reasoning, relevance and limits.
  Independent position: proposed action or objection, stable reference, or none recorded.

## Decisions and corrections
- Date, rationale, affected IDs, links and follow-up results as applicable.
```

Verify one index link per card, an unlinked `S` for every `E`, consistent case IDs and anonymization of all changes. Each evidence ID must appear in exactly one assessment for its own case. Check independence, both sign totals, their difference (including negative balances and values above three), and pending status after corrections. Report changes, exclusions, open questions and whether the rule in force changed.
