# Agent team

I will build Mona's Project Pulse dashboard with GitHub Copilot CLI in a Codespace, using the following custom agent team:

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Breaks the dashboard work into phases, delegates to the specialist agents, manages file ownership and dependencies, and verifies the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies implementation steps and edge cases, and produces a practical plan with clear file assignments and validation expectations.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs a polished, responsive, accessible Project Pulse interface with clear project cards, status badges, priority treatment, and consistent visual hierarchy.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and required launch configuration using clear, deterministic, testable behavior, then validates the changes.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)
