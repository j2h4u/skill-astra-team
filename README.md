# Astra Team

A small slice of the **Dark Factory** idea for software development. You get a crew that works in your repo. You and Astra decide what to build. Sol runs the day-to-day work.

**Built exclusively for OpenAI Codex and its ChatGPT models.** The skill uses Codex model names and relies on nested delegation. Astra calls Sol, and Sol can call Luna and Terra as subagents.

## What it does

- **Astra** focuses on product decisions, designs the architecture, and checks the result against your goal.
- **Sol** defines how to check each requirement, assigns tasks, and coordinates reviews and fixes.
- **Luna** handles routine tasks. **Terra** takes on complex, risky, or ambiguous work.

Before implementation, an independent reviewer challenges the plan. After implementation, a fresh agent tries to find a case where the feature fails through the actual user interface. Sol sends defects back to the author for a fix and arranges a fresh check.

See the [full workflow](SKILL.md) and [independent review guide](references/independent-workflow.md).

## Install

Clone the repository into your skills directory.

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/j2h4u/skill-astra-team.git ~/.agents/skills/astra-team
```

If the destination already exists, inspect it first to avoid overwriting it. Start a new Codex session with Astra.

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

[PolyForm Noncommercial 1.0.0](LICENSE.md) permits use under its stated terms.
For commercial use, request written permission from the copyright holder.
