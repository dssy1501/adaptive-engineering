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
- **Adaptive collaboration:** shift between learning, collaboration, and bounded execution.
- **Evidence-driven debugging:** observe, form hypotheses, design minimal experiments, fix, and regression-test.
- **Human maintainability:** keep code maps, glossaries, clear naming, and practical modification guidance.
- **Project handover:** record verified state, unresolved questions, test evidence, and next steps.

## Quick start

1. Use a client that supports agent Skills or project instructions.
2. Install this repository's `SKILL.md` and its `references/` directory according to that client's instructions.
3. Start with a natural request, for example:
   - "Use Adaptive Engineering to take over this project."
   - "I want this robot to explore a room by itself."
   - "The serial command gets no response; help me debug it."
   - "Show me where I can change the movement speed myself."

See [installation notes](#installation-notes) and [examples](examples/README.md).

## Installation notes

Skill discovery and directory conventions differ between clients and may change. Follow the current documentation for your agent. Keep `SKILL.md` and the referenced `references/` files together. For clients without Skills support, adapt the content into project-level instructions; do not assume every client automatically loads this folder.

## Design principles

1. Low input cost: users can speak naturally.
2. Context before questions: inspect what is available.
3. Ask only decision-changing questions.
4. State assumptions; never present guesses as facts.
5. Simple tasks stay simple; complex tasks get a structured workflow.
6. Tests and evidence determine completion.
7. Help users understand and maintain the result.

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

Version 0.2.0. The workflow and test cases are defined, but broad cross-agent effectiveness has not yet been benchmarked. Contributions that include reproducible evaluations are especially valuable.
