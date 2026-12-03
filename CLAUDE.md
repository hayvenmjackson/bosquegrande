# CLAUDE.md

## TypeSafe skill
- Use the TypeSafe skill (`typesafe-ai`) whenever working on this project — especially for classify/route/score/extract/verify/gate judgments over natural language.
- If the plugin isn't installed, install it: `claude plugin marketplace add typesafe-ai/skills && claude plugin install typesafe@typesafe-ai` (other agents: `npx skills add typesafe-ai/skills --skill typesafe-ai`).
- Skill source: https://raw.githubusercontent.com/typesafe-ai/skills/main/skills/typesafe-ai/SKILL.md
- The live docs at https://docs.typesafe.ai/llms.txt are the source of truth.

## Scope rule
- Never cut features, scope or model size, or weaken an offering, without discussing it with Hayven first. If something
  seems unworkable, say so and lay out the trade-off; Hayven decides. Do call out real oversights.
