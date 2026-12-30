# orchestrate-subagents

A skill for completing tasks by planning them as a subtask graph and delegating work to subagents. Use it when a task can be usefully divided into subtasks, phases, or domains. Do not use it for atomic tasks where coordination costs more than doing the work directly.

The skill covers managing dependencies, revising the plan, sending work back to the same subagent for revision, and having an independent reviewer confirm readiness. See [SKILL.md](orchestrate-subagents/SKILL.md) for the full instructions.

## Installation

You need an agent system that supports skills and subagents.

Clone the repository:

```sh
git clone https://github.com/00wz/orchestrate-subagents.git
```

Follow your agent system's instructions to add the nested `orchestrate-subagents/` folder, which contains `SKILL.md` and `references/`, as a skill.

## Usage

Once the skill is installed, give the agent a task. For example:

```text
Use the orchestrate-subagents skill.
Complete this task: <task description>.
```

## Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes
└── orchestrate-subagents/
    ├── SKILL.md
    └── references/
        ├── maintenance.md
        ├── registry-maintenance.md
        ├── cleanup-candidates.md
        ├── improvement-hypotheses.md
        └── hypotheses/H-NNN.md
```

## Improving the Skill

Read the [improvement and maintenance instructions](orchestrate-subagents/references/maintenance.md) only if the user or parent agent requests it after the assigned task is complete. They describe a retrospective, not automatic registry maintenance.

Each participant reviews what happened and independently works backward from an exceptional outcome, even after success. Record both before asking participating children to do the same. Aggregate findings from the bottom up, keeping imagined alternatives separate from observations. During the retrospective, do not consult the registry, cleanup queue, their instructions or summaries.

To record results, **only the root agent reads the [registry maintenance instructions](orchestrate-subagents/references/registry-maintenance.md), and only following a separate, explicit user request after the retrospective and aggregation across the entire tree are complete**. Only then does the root agent open the registry and carry out the requested operation. Do not delegate registry entries to a subtree. A separate request to edit documentation or structure for administrative purposes is not a request to record the task results in the registry.

[Review eligibility](orchestrate-subagents/references/registry-maintenance.md#counting-and-decisions) uses one balance: supporting cases minus opposing cases. Each case contributes **+1, 0 or −1** per hypothesis. Additional nonzero scores require independent grounds from different tasks in different original sessions. A balance of **3 or more** calls for review, not automatic adoption. Neither the balance nor the amount of evidence establishes practical benefit.

The registry contains:

- The [hypothesis index](orchestrate-subagents/references/improvement-hypotheses.md) helps you find topics and their synonyms. Each hypothesis H has one row linking to its hypothesis card.
- In the [hypothesis directory](orchestrate-subagents/references/hypotheses/), each idea has its own `H-NNN.md` hypothesis card. Put the source number S directly next to the corresponding piece of evidence E. Record any necessary caveats about the origin or independence of the observation in the same place. There are no separate source cards.
- The [cleanup queue](orchestrate-subagents/references/cleanup-candidates.md) holds open questions about existing passages. Nominations are not votes.

Anonymize evidence only when recording it in the registry, not during the retrospective. Do not carry details of the original case into the registry. The presence of links does not authorize opening even the index ahead of time. The accumulation of entries does not authorize changing the skill.

## License

[MIT](LICENSE).
