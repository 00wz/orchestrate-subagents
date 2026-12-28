# Maintaining the Improvement Registry

## Authority

Only the root agent may read or edit the registry, including the [cleanup queue](cleanup-candidates.md). After the [retrospective](maintenance.md), perform only the operation separately and explicitly requested by the user: analysis, recording findings, review, editorial cleanup or adoption. Recording covers evidence and cleanup candidates, not applying changes. Never delegate registry work or record a run automatically.

A direct request to change the maintenance procedure or storage structure requires neither a task retrospective nor an evidence threshold. It supplies no evidence or authorization to adopt a hypothesis.

## Separate the records

- **Outside the distributed repository**, retain the original independent assessment, precise observations, feedback, verification records, sources and the mapping from case ID `S` to the original task. Do not create a separate archive without need and permission.
- **Throughout the skill package**, including filenames, examples and history, keep only generalized problems, proposals, evidence, limitations and decisions. Omit identifying details, project requirements, code, commands, logs, quotations, names, accounts, environment IDs, local paths and links to task materials. Use relative links between skill documents. `H`, `E` and `S` are registry numbers only.

A reader unfamiliar with the task must understand why the measure is proposed and what the evidence does not prove. If generalization obscures the finding or prevents deduplication, do not count it.

## Recording evidence

1. **Find the measure.** Open a known `hypotheses/H-NNN.md` directly. Otherwise search the [index](improvement-hypotheses.md) by problem, action and synonyms, including adjacent topics. If unclear, compare the remaining index lines. Read only candidate cards. Match both problem and measure, not keywords alone.
2. **Identify the case.** One completed task in its original session has one `S` across all cards, participants, iterations, later sessions and corrections. Reuse its recorded ID. For a new case search only evidence lines for `S` IDs and take the next after the highest, starting at `S-001`. Record the mapping in the task materials or notify their holder. Check collisions before merging copies. If provenance or a prior ID is unresolved, defer or append an uncounted clarification to an established case.
3. **Filter each proposed instruction**, even within a compound sentence. Which observed problem does it address? What decision would differ from current guidance? Would dropping this clause change that decision? Omit unsupported or redundant prescriptions. Preserve necessary limits and counterevidence. Route independently adoptable changes or different solutions to separate hypotheses; cross-reference as useful. Never transfer counts automatically.
4. **Preserve the independent position with each new `E`.** Record what happened separately from the action, limitation or objection proposed before registry exposure. A short paraphrase or reference to an identical, preserved earlier position suffices. Do not point only to a mutable summary, require a novel variant, or reconstruct missing proposals from the card. Leave legacy records intact.
5. **Use stable IDs.** Allocate the next `H` after the highest in the index and the next `E` within its card. Never reuse IDs. Skip duplicate observations. Append clarifications or corrections by `E` ID with their reasons; never overwrite the initial assessment. Preserve IDs, decisions and links when merging or superseding. Add one index line per new card; update it only for changes to its title, meaning or search terms.

## Revising a hypothesis

Keep one working synthesis per card. With each new entry, compare the problem, action, rationale, scope, expected benefit and limits against all evidence and positions. Revise when warranted, not on every addition. If a material alternative or objection does not change the synthesis, briefly explain why.

Before adoption, derive the narrowest supported measure from the cases, then compare it with the working synthesis. Weigh directness, counterexamples, transferability and cost. Agreement on a problem does not establish agreement on a solution, its exceptions or its force. Account for material dissent. Apply the same instruction filter used at registration.

For a substantive revision of the same measure, record the old and new meaning and why they differ. Reassess every `E` against the revision, record counting changes by ID and recompute the total. Return a pending measure below threshold to **collecting evidence**. Revising a card never changes an adopted rule.

## Counting and decisions

- Count only a **different task in a different original session**, with an independent proposal made before consulting the registry or receiving a summary and an observation supporting the need for that specific measure. Exclude duplicates, later agreement, indirect signals and unclear provenance. If independence or coverage is partial, identify which parts qualify and why.
- Distinguish firsthand observations, direct feedback, reviewed material and secondhand reports. Unavailable primary material is neither refutation nor firsthand verification. Preserve contrary, negative and null results. Record the need for a measure separately from any observed effect of applying it.
- By default, **three independent confirmations of need** trigger review, not adoption. Statuses: **collecting evidence**, **threshold met — review required**, **being tested**, **accepted**, **rejected**, **superseded**. Retain closed cards. If benefit is untested, propose a bounded trial; editorial review does not establish practical benefit.
- Adoption requires the threshold, completed analysis and a **separate explicit user request**. Record the date, supporting evidence, rationale, limits, relative link to the changed rule and any follow-up results, including failures.

## Editing and pruning

**Cleanup candidates.** During authorized recording, preserve a material question about an existing passage even when no harm or remedy is established. Use one line in the [cleanup queue](cleanup-candidates.md): a stable `C-NNN` identifier, a relative link and the passage's function, the concern and any limits on the observation. Reuse an existing entry for the same concern. A candidate is a question, not a vote. Neither a case count nor a proposed change is required. The queue is not a prerequisite for registering hypotheses.

**Review.** On an explicit request, examine relevant candidates or a selected part of the active text, including passages with no prior entries. Check the available primary records for opportunities, actual use, protective effects and overlap. State the limits of coverage: silence in earlier reports does not establish non-use. Consider retaining, investigating, condensing, merging, clarifying, relocating, narrowing, replacing or removing the passage. Check for exceptions worth preserving. Review alone does not authorize edits.

**Disposition.** Apply the rules below according to the effect of the change, not its size. Making required guidance optional can change behavior. When a hypothesis covers the proposed remedy, refer to its card rather than keeping a second evidence history. Never convert earlier observations into votes automatically. When authorized to close a candidate, preserve its identifier and disposition in the relevant card or change history and remove it from the pending list. Do not reuse retired identifiers.

**Editorial cleanup** needs explicit user authorization and an equivalence check, not three cases. For each cut, merge or rewrite, locate the surviving meaning and look for a situation where the actor, action, conditions, exceptions or degree of obligation would differ. Check neighboring rules. If equivalence is uncertain, do not apply the edit as cleanup.

**Behavioral changes** follow the hypothesis process. To weaken or remove an adopted rule, open a separate hypothesis linked to that rule and its original card, if any. Preserve the earlier decision. Count independent evidence for the specific change, not absences of use, missed applications or uncertain benefit. The same threshold and authorization apply as for additions; nothing expires automatically.

## Applying an accepted change

Before appending an accepted instruction, examine existing guidance addressing the same decisions or failure modes. Prefer integrating the change into that guidance when its meaning, scope, exceptions and force can be preserved without duplication.

Check both directions: the edit must implement every material part of the accepted measure, and every changed instruction must be justified by it. Preserve its scope, exceptions and force. Revert unsupported additions, omissions and side effects before finalizing.

## Minimum format and checks

**Index:** `[H-NNN](hypotheses/H-NNN.md) — problem → distinguishing action; search terms.` Keep counts, status and history in the card only.

```markdown
# H-NNN. Short name of the measure
- Status: collecting evidence.
- Change type (optional): add / modify / weaken / remove / merge.
- Working proposal and rationale:
- Expected benefit and limitations:
- Independent confirmations of need: 0 / 3.
- Verified benefit of the change to the skill: not tested.

## Evidence
- H-NNN/E-NNN · S-NNN · counted / not counted (reason).
  Observation: source type, finding, limits and any observed effect.
  Independent position: proposed action or objection, stable reference, or none recorded.

## Decisions and corrections
- Date, rationale, affected IDs, links and follow-up results as applicable.
```

Verify one index link per card, an unlinked `S` for every `E`, consistent case IDs, distinct qualifying cases after corrections, and anonymization of all changes. Report changes, exclusions, open questions and whether the rule in force changed.
