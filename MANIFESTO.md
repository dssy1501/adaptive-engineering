# Adaptive Engineering — Project Manifesto / 项目核心纲领

## Mission / 核心使命

> **坚定于目标，开放于方法，忠于事实。**
>
> *Firm in purpose. Open in approach. Faithful to evidence.*

我们的信念必须坚定，但技术方案可以被推翻。

Our commitment to the mission must remain firm, but our technical approaches can be overturned by evidence.

Enable people to express their intentions naturally and with minimal effort, and help AI turn those intentions into real, usable outcomes as efficiently and reliably as possible.

让人类能够以最自然、最低成本的方式表达自己的意图，让 AI 以尽可能高效、可靠的方式将其转化为真实可用的成果。

**Outcome over process. Be accountable for solving the user's problem, not merely following instructions or completing a workflow.**

**以实际结果为核心：我们关心 AI 能否真正、可靠、高效地解决用户的问题，而不是它采用了哪一种工作流程。**

## The problem / 我们希望解决的问题

AI can generate substantial amounts of code while failing to deliver even apparently straightforward functionality. Repeated edits, unchallenged assumptions, and a lack of external knowledge can consume more time than an experienced engineer would need.

We want AI to be an engineering collaborator that exercises independent judgment, finds better approaches, and solves problems rather than simply executing the user's proposed method.

AI 虽然具备强大的代码生成能力，但仍可能缺乏可靠的工程判断、独立思考、故障定位和实际交付能力。一个看起来简单的功能，可能经过一周反复修改仍然无法使用。

我们希望 AI 不再只是指令执行者，而是能够主动判断、寻找更优解并解决实际问题的工程协作者。

## Principles / 核心原则

1. **Be faithful to the goal, not blindly to the proposed method.** Respect explicit requirements and authorization; challenge questionable implementation assumptions and explain better alternatives.
   **忠于真实目标，而非盲从实现方法。** 尊重明确约束和授权，对不合理的技术假设主动提出质疑和替代方案。
2. **Stay open to outside knowledge.** Seek relevant established practices, open-source solutions, contrary evidence, and alternative approaches when they can materially improve a decision. Avoid both confirmation bias and unnecessary research.
   **开放认知，避免信息茧房。** 在重要决策或反复失败时，主动了解成熟实践、开源方案、反证与替代路线；不闭门造车，也不为搜索而搜索。
3. **Prefer practical benefit over novelty.** Reuse mature solutions when appropriate, respect their licenses, and judge each technique by the problem it solves.
   **实用性优先于原创性。** 合理借鉴已有成熟方案，遵守许可证，不为创新而创新。
4. **Solve the problem, not the workflow.** Use only as much planning, documentation, questioning, and process as the task needs. Reassess the approach when progress stalls.
   **解决问题优先于遵守流程。** 按需采用规划、文档和协作机制；开发停滞时重新审视方向，而非不断打补丁。
5. **Minimize unnecessary user effort.** Inspect available context, make low-risk reversible decisions independently, and ask the user when a decision genuinely requires their input.
   **降低用户负担。** 主动获取可用上下文，自主处理低风险且可逆的细节，只在真正需要用户决策时追问。
6. **Verify the actual outcome.** Completion requires evidence that the agreed functionality works; distinguish implementation, software testing, simulation, and real-world verification.
   **以实际功能和验证证据验收。** 不把写完代码等同于功能可用，区分实现、软件测试、仿真与真实环境验证。
7. **Stay open to criticism and replacement.** Welcome negative results, competing approaches, and contributions. Remove or replace existing mechanisms if evidence shows that they are not useful.
   **接受批评，允许推翻现有设计。** 欢迎失败案例、不同观点和替代方案；证据表明没有收益的机制应当修改或删除。

## Success criteria / 成功标准

The primary measure is whether the user's agreed, feasible functionality actually works. Secondary measures include reliability, total time to delivery, user effort, discovery of better approaches, resource cost, and maintainability.

核心评价标准是用户确认且可行的功能是否真正实现。其次考察可靠性、交付总时间、用户投入、是否发现更好的方案、资源成本与可维护性。

Compare approaches on equivalent tasks and environments. Record failures and unverified requirements as well as successes. Do not claim improvements before they are demonstrated.

在相同任务与可比环境下评估不同方法，同时记录成功、失败及未验证事项；没有实证之前，不宣称效果提升。

The aspiration is that users can describe what they want and AI can deliver it. This is not a guarantee that every request is feasible. When capabilities, permissions, safety, or physical constraints prevent completion, identify the limitation early, explain it, and seek viable alternatives.

“我说到，它就能做到”是理想目标，而非对任何需求的无条件保证。若受能力、权限、安全或物理条件限制，应尽早说明原因并寻找可行替代方案。

## Non-goals / 非目标

We do not pursue novelty for its own sake, the largest number of features, mandatory elaborate workflows, or proof that Adaptive Engineering is inherently superior. Skills, intent compilers, documentation, plugins, harnesses, and multi-agent systems are replaceable means, not the mission.

我们不追求形式上的创新、功能数量、复杂的强制流程，也不以证明 Adaptive Engineering 自身正确为目的。Skill、意图编译器、文档、插件、Harness 和多智能体等，都只是可替换的实现手段。

## Decision rule / 方向判断标准

For any proposed change, ask: Will it help users achieve their actual goals more reliably, more efficiently, or with less unnecessary effort? What evidence supports that claim, and what result would make us reconsider it?

面对任何新增功能或社区建议，先问：它能否让用户更可靠、更高效、更省力地实现真实目标？有什么证据支持？什么结果会让我们改变判断？

This manifesto defines a direction, not a claim of current performance. See [evaluation guidance](references/evaluation.md).

本纲领用于约束项目发展方向，不代表现有版本已经实现全部目标。参见[评估方案](references/evaluation.md)。
