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
2. **Identify the case.** One completed task in its original session has one `S` across all cards, participants, iterations, later sessions and corrections. Reuse its recorded ID. For a new case search only evidence lines for `S` IDs and take the next after the highest, starting at `S-001`. Record the mapping in the task materials or notify their holder. Check collisions before merging copies. If provenance or a prior ID is unresolved, defer or append an uncounted clarification to an established case.
3. **Filter each proposed instruction**, even within a compound sentence. What problem or unrealized opportunity does it address? What decision might differ from current guidance? Would dropping this clause change that decision? Omit redundant or unrelated prescriptions, not promising alternatives merely because they are untested or lack consensus. Preserve necessary limits and counterevidence. Route independently adoptable changes or different solutions to separate hypotheses; cross-reference as useful. Never transfer counts automatically.
4. **Preserve the independent position with each new `E`.** Record what happened separately from the action, limitation or objection proposed before registry exposure. A short paraphrase or reference to an identical, preserved earlier position suffices. Do not point only to a mutable summary, require a novel variant, or reconstruct missing proposals from the card. Leave legacy records intact.
5. **Use stable IDs.** Allocate the next `H` after the highest in the index and the next `E` within its card. Never reuse IDs. Skip duplicate observations. Append clarifications or corrections by `E` ID with their reasons; never overwrite the initial assessment. Preserve IDs, decisions and links when merging or superseding. Add one index line per new card; update it only for changes to its title, meaning or search terms.

## Revising a hypothesis

Keep one working synthesis per card. With each new entry, compare the problem, action, rationale, scope, expected benefit and limits against all evidence and positions. Revise when warranted, not on every addition. If a material alternative or objection does not change the synthesis, briefly explain why.

Before adoption, derive the narrowest supported measure from the cases, then compare it with the working synthesis. Weigh directness, counterexamples, transferability and cost. Agreement on a problem does not establish agreement on a solution, its exceptions or its force. Account for material dissent. Apply the same instruction filter used at registration.

For a substantive revision of the same measure, record the old and new meaning and why they differ. Reassess every `E` against the revision, record counting changes by ID and recompute O, C and their sum. Return a pending measure below threshold to **collecting evidence**. Revising a card never changes an adopted rule.

## Counting and decisions

**One threshold: O + C ≥ 3 triggers review, not adoption.** Any mix of three qualifying cases suffices, including three independent discoveries without an observed failure. Two discoveries alone do not suffice. Keep the two counts visible: equal weight for triggering review does not imply equal evidence of practical value.

- **O — observational confirmation.** The independent proposal is supported by an observation from the actual task showing the need for this specific measure. An observed need is not proof that the remedy works.
- **C — counterfactual discovery.** Working backward from an exceptional outcome for the actual task independently led to this specific measure. Record the imagined outcome and how the different decision might achieve it. No observed defect or real trial is required. A speculative remark alone is not a discovery.

Count each hypothesis at most once per `S`, across all participants, iterations and corrections. Each additional count requires a **different task in a different original session**. Match the proposed action and its purpose, not identical wording or a shared goal alone. For either type, the proposal must precede exposure to the registry, summaries of its hypotheses or the same measure supplied by someone else. Exclude duplicates, later agreement, indirect signals and unclear provenance. If independence or coverage is partial, identify which parts qualify and why. Record nonqualifying ideas without credit and explain why.

If both types qualify for one case, count **O only** and preserve the modeled alternative. If O qualifies later for that same case, append a correction replacing C with O, not another vote. Classify each case, not the card's origin. Treat prior untyped counts as O after recorded corrections; do not infer C from old uncounted entries.

Distinguish firsthand observations, direct feedback, reviewed material and secondhand reports. Unavailable primary material is neither refutation nor firsthand verification. Preserve contrary, negative and null results. Neither counter establishes verified benefit. Record later trial results separately; testing a known idea is not an independent proposal.

When a collecting card reaches the threshold, mark it **threshold met — review required**. Other statuses: **collecting evidence**, **being tested**, **accepted**, **rejected**, **superseded**. Retain closed cards. During review, distinguish observed needs from modeled opportunities and weigh limitations and counterevidence. If benefit is untested, propose a bounded trial; running one is not required for review or adoption.

Adoption requires the threshold, completed analysis and a **separate explicit user request**. Record the date, supporting cases and their basis, rationale, limits, relative link to the changed rule and any follow-up results, including failures.

## Editing and pruning

**Cleanup candidates.** During authorized recording, preserve a material question about an existing passage even when no harm or remedy is established. Use one line in the [cleanup queue](cleanup-candidates.md): a stable `C-NNN` identifier, a relative link and the passage's function, the concern and any limits on the observation. Reuse an existing entry for the same concern. A candidate is a question, not a vote. Neither a case count nor a proposed change is required. The queue is not a prerequisite for registering hypotheses.

**Review.** On an explicit request, examine relevant candidates or a selected part of the active text, including passages with no prior entries. Check the available primary records for opportunities, actual use, protective effects and overlap. State the limits of coverage: silence in earlier reports does not establish non-use. Consider retaining, investigating, condensing, merging, clarifying, relocating, narrowing, replacing or removing the passage. Check for exceptions worth preserving. Review alone does not authorize edits.

**Disposition.** Apply the rules below according to the effect of the change, not its size. Making required guidance optional can change behavior. When a hypothesis covers the proposed remedy, refer to its card rather than keeping a second evidence history. Never convert earlier observations into votes automatically. When authorized to close a candidate, preserve its identifier and disposition in the relevant card or change history and remove it from the pending list. Do not reuse retired identifiers.

**Editorial cleanup** needs explicit user authorization and an equivalence check, not three cases. For each cut, merge or rewrite, locate the surviving meaning and look for a situation where the actor, action, conditions, exceptions or degree of obligation would differ. Check neighboring rules. If equivalence is uncertain, do not apply the edit as cleanup.

**Behavioral changes** follow the hypothesis process. To weaken or remove an adopted rule, open a separate hypothesis linked to that rule and its original card, if any. Preserve the earlier decision. Apply the same O + C threshold and authorization as for additions. Count only independent support for the specific change. Non-use, missed applications or uncertain benefit alone qualify for neither counter; nothing expires automatically.

## Applying an accepted change

Before appending an accepted instruction, examine existing guidance addressing the same decisions or failure modes. Prefer integrating the change into that guidance when its meaning, scope, exceptions and force can be preserved without duplication.

Check both directions: the edit must implement every material part of the accepted measure, and every changed instruction must be justified by it. Preserve its scope, exceptions and force. Revert unsupported additions, omissions and side effects before finalizing.

## Minimum format and checks

**Index:** `[H-NNN](hypotheses/H-NNN.md) — problem or opportunity → distinguishing action; search terms.` Keep counts, status and history in the card only.

```markdown
# H-NNN. Short name of the measure
- Status: collecting evidence.
- Origin (optional): failure / successful practice / unrealized opportunity / counterfactual exploration.
- Change type (optional): add / modify / weaken / remove / merge.
- Working proposal and rationale:
- Expected benefit and limitations:
- Observational confirmations (O): **0** · Counterfactual discoveries (C): **0** · Review (O + C): **0 / 3**.
- Verified benefit of the change to the skill: not tested.

## Evidence
- H-NNN/E-NNN · S-NNN · counted (observational) / counted (counterfactual) / not counted (reason).
  Actual context or observation: source type, finding, limits and any observed effect.
  Modeled alternative (if applicable): imagined outcome and how the proposed decision could achieve it.
  Independent position: proposed action or objection, stable reference, or none recorded.

## Decisions and corrections
- Date, rationale, affected IDs, links and follow-up results as applicable.
```

Verify one index link per card, an unlinked `S` for every `E`, consistent case IDs and anonymization of all changes. After corrections, verify that O and C count disjoint sets of qualifying cases, their sum matches the displayed total (even above three), and pending status reflects the threshold. Report changes, exclusions, open questions and whether the rule in force changed.
