# Grace and Sohvi research team

Our shared home for user research: study plans, notes, synthesis, and the insights that come out of them. Everything lives in one place, with history, so anyone on the team can see what we learned, how we know it, and what happens next.

> **About the example study:** "First Steps" is a fictional study we use to show how we work. Its participant (P1), observations, quotes, and findings are made up. No real participant data is stored in this repository.

## How we work

| Where | What we use it for |
|---|---|
| [Studies](studies/) | One folder per study: plan, discussion guide, notes, and synthesis |
| [Issues](https://github.com/gracevor/grace-sohvi-research-team-demo/issues) | One Issue per study, tasks along the way, and one Issue per published insight |
| [Project board](https://github.com/users/gracevor/projects/1) | What's in progress across every study, at a glance |
| [Discussions](https://github.com/gracevor/grace-sohvi-research-team-demo/discussions) | Questions, debate, and feedback on findings before and after we share them |
| Pull requests | Proposed changes to shared documents, reviewed before they become the team version |
| [docs/](docs/) | Our [research workflow](docs/research-workflow.md) and [participant-data safety](docs/participant-data-safety.md) guide |

## From question to insight

Follow our example study, **First Steps**, which asks whether a first-time user can find their next step in a new workspace.

1. **Plan it.** The [study Issue](https://github.com/gracevor/grace-sohvi-research-team-demo/issues/1) links the [plan](studies/first-steps/plan.md) and [discussion guide](studies/first-steps/discussion-guide.md).
2. **Capture it.** [Session notes](studies/first-steps/notes/p1.md) keep observations and exact quotes separate from interpretation.
3. **Make sense of it.** The [synthesis](studies/first-steps/synthesis.md) ties every claim back to evidence IDs in the notes, and states its limits.
4. **Share it.** The [insight Issue](https://github.com/gracevor/grace-sohvi-research-team-demo/issues/3) is the published finding, and the [writeup Discussion](https://github.com/gracevor/grace-sohvi-research-team-demo/discussions/4) is where people question it.
5. **Act on it.** Follow-ups become [task Issues](https://github.com/gracevor/grace-sohvi-research-team-demo/issues/2) on the board.

New study? Open an Issue with the **Research study** template. Ready to share a finding? Use the **Research insight** template.

## Working with AI

We keep shared context for AI assistants in the repository, so everyone's assistant follows the same rules.

- [AGENTS.md](AGENTS.md) sets our ground rules: stay faithful to the evidence, keep observations separate from interpretation, never invent quotes, and never upload real participant data.
- [research-summary](.github/skills/research-summary/SKILL.md) drafts an evidence-linked summary from study notes for a human to review.
- [interview-highlights](.github/skills/interview-highlights/) turns interview recordings and transcripts into highlight reels, notes, and summaries. It's an unmodified copy of Grace's open-source [interview-highlight-reel skill](https://github.com/gracevor/uxr-skills/tree/main/interview-highlight-reel), MIT licensed, Copyright (c) 2026 @gracevor ([license](.github/skills/interview-highlights/LICENSE), [attribution](.github/skills/interview-highlights/ATTRIBUTION.md)).

## Protecting participants

This repository is private, but private isn't the same as approved for research data. We never commit names, contact details, recordings, transcripts, or other identifiable or sensitive participant information. Those stay in the tools our research policy approves. See the [participant-data safety guide](docs/participant-data-safety.md).
