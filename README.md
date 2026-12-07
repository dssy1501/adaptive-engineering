# Adaptive Engineering

**许愿式输入，工程化执行。**  
*An adaptive AI engineering workflow for everyone.*

Adaptive Engineering helps turn informal natural-language ideas into understandable, testable engineering work—without forcing users to write elaborate prompts.

It is designed for everyday AI users as well as developers working on software, embedded systems, robotics, electronics, and hardware/software projects.

## Our mission / 核心使命

> **坚定于目标，开放于方法，忠于事实。**
>
> *Firm in purpose. Open in approach. Faithful to evidence.*

**Outcome over process: help users achieve their real goals reliably, efficiently, and with minimal unnecessary effort.**

**让用户自然表达意图，让 AI 主动寻找更优方案，真正实现可用的功能。**

We value independent engineering judgment, openness to outside knowledge and criticism, mature solutions over novelty, and verified outcomes over process compliance. Every mechanism in this project is replaceable if a simpler or better approach works.

我们以实际交付效果为标准，不盲从用户提出的技术方案，不闭门造车，不为创新而创新，也不强迫用户遵循复杂流程。

Read our bilingual [Project Manifesto / 项目核心纲领](MANIFESTO.md) for the mission, decision principles, success criteria, and non-goals.

## Why

People naturally describe what they want in ordinary language. The burden should not be on every user to become a prompt engineer. An AI assistant should help clarify intent, inspect available context, surface important uncertainty, and convert a goal into a small, verifiable plan.

## What it does

- **Intent Compiler:** separates goals, motivations, constraints, preferences, and proposed implementation details.
- **Context-first workflow:** inspect accessible project files and prior decisions before asking users to repeat information.
- **Open cognition and independent judgment:** question weak implementation assumptions, consult relevant external evidence and established solutions when useful, and respect explicit user constraints.
- **Adaptive collaboration:** shift between learning, collaboration, and bounded execution.
- **Evidence-driven debugging and recovery:** observe, test hypotheses, fix and regression-test; reassess the approach when repeated attempts produce no new evidence or progress.
- **Human maintainability:** provide clear naming, modification guidance, and code maps or glossaries when they are useful, not as mandatory overhead.
- **Project handover:** record verified state, unresolved questions, test evidence, and next steps when the complexity warrants it.
- **Visible progress:** show a compact progress bar, verified milestone count, completed work, blockers, and next action in each active project reply. Progress is based on acceptance evidence, not guessed percentages; users can turn it off.

## Quick start

1. Use a client that supports agent Skills or project instructions.
2. Install this repository's `SKILL.md` and its `references/` directory according to that client's instructions.
3. Start with a natural request, for example:
   - "Use Adaptive Engineering to take over this project."
   - "I want this robot to explore a room by itself."
   - "The serial command gets no response; help me debug it."
   - "Show me where I can change the movement speed myself."

See [installation notes](#installation-notes) and [examples](examples/README.md).

### Example progress footer / 进度面板示例

```text
Progress (current scope): [#####-----] 50% (3/6 milestones accepted)
Completed this turn: obstacle avoidance test passed.
Current: exploration strategy not yet accepted.
Next: run the exploration test and check repeated movement.
```

Illustrative only. Unknown scope or evidence means progress is undetermined. A failed regression can reduce progress, and scope changes must be explained. See [progress and handover](references/handover.md). This is a text convention, not a separate UI or automatic tracker.

## Installation notes

Skill discovery and directory conventions differ between clients and may change. Follow the current documentation for your agent. Keep `SKILL.md` and the referenced `references/` files together. For clients without Skills support, adapt the content into project-level instructions; do not assume every client automatically loads this folder.

## Design principles

1. Low input cost: users can speak naturally.
2. Context before questions: inspect what is available.
3. Ask only decision-changing questions.
4. State assumptions; never present guesses as facts.
5. Simple tasks stay simple; complex tasks get a structured workflow.
6. Tests and evidence determine completion.
7. Help users understand and maintain the result when needed.
8. Prefer working outcomes and mature solutions over novelty or process compliance; seek contrary evidence when decisions matter or progress stalls.

## Limitations

This repository provides instructions and workflow guidance, not a standalone runtime. It cannot guarantee that an agent follows every instruction, access unavailable files or hardware, or persist state unless the host platform provides those capabilities. Real-world hardware behavior must be verified safely on the actual device.

## Contributing and feedback

- [Report a bug](../../issues/new?template=bug_report.yml)
- [Suggest an improvement](../../issues/new?template=feature_request.yml)
- Read [CONTRIBUTING.md](CONTRIBUTING.md)
- Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

Please include the original task, platform/model, expected and actual behavior, and reproducible evidence. Remove secrets and private data.

## License

MIT. See [LICENSE](LICENSE).

## Status

Version 0.2.2 (visible progress). This update adds evidence-based progress reporting to the outcome-first workflow, retaining independent judgment, open cognition, stall recovery, and proportionate process. See [CHANGELOG.md](CHANGELOG.md) and [evaluation guidance](references/evaluation.md). The behavior test cases are defined but have not yet been run as a controlled cross-agent benchmark. Contributions with reproducible evaluations and negative results are especially valuable.
