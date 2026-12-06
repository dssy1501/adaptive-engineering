# Examples

These are illustrative workflows, not benchmark results.

## 1. Vague idea
User: "I want my robot to explore a room by itself."

Expected Skill behavior:
- Identify the goal without assuming a specific navigation stack.
- Inspect available project and hardware context before asking for details.
- Separate user constraints from suggested implementation choices.
- Ask only the architecture-changing question(s).
- Define observable safety and exploration tests before implementation.

## 2. Small explicit change
User: "Change the start button label to Begin."

Expected behavior: locate the real UI string, make the smallest change, run the relevant test, and report the exact file and result. Do not produce a lengthy requirements questionnaire.

## 3. Debugging
User: "The servo read command gets no response."

Expected behavior: inspect available code and logs, distinguish facts from hypotheses, propose a low-risk experiment, and avoid rewriting unrelated drivers before identifying the fault.
