# Astra Team

A Codex skill for splitting development work across agents and checking that the combined changes meet your requirements.

## What it does

- **Astra** works with you on product decisions, architecture, and final acceptance.
- **Sol** leads the work, defines how to check each requirement, and assigns tasks.
- **Luna** handles routine tasks. **Terra** takes on complex, risky, or ambiguous work.

Before implementation, an independent reviewer challenges the plan. After implementation, a fresh agent tries to find a case where the feature fails through the actual user interface. Sol sends defects back to the author for a fix and arranges a fresh check.

See the [full workflow](SKILL.md) and [independent review guide](references/independent-workflow.md).

## Install

Clone the repository into your skills directory.

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/j2h4u/skill-astra-team.git ~/.agents/skills/astra-team
```

If the destination already exists, inspect it first to avoid overwriting it. Use an agent host that supports skills and agent delegation, and reload the skill according to the host's instructions.

## Update

```sh
git -C ~/.agents/skills/astra-team pull --ff-only
```

## Use

Try this in a project with a searchable list of orders.

```text
$astra-team Add CSV export to the orders page. Export every matching order
across all pages. Have a fresh agent verify that the CSV includes matches
from page two and excludes orders hidden by the filter. Stop before deployment.
```

## License

The `references` directory includes an [MIT license](references/LICENSE).
