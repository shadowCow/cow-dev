# Presenting a gate

End your response with the gate, then wait for the user's reply (it may add details). Don't use AskUserQuestion.

Write per `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md`. Don't restate what the git diff shows. Before the choices, list only what the diff doesn't show, as short bullets. Omit empty sections.

- **Significant findings**: one line each — the finding and what you did about it.
- **Declined findings**: every finding you didn't act on (any severity, or downgraded from significant), each with a one-line reason.
- **Decisions & assumptions**: significant assumptions you made or paths you chose without asking.

Then the choices, e.g. `approve | revise | redo | discuss`.
