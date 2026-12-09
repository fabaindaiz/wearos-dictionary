---
when_to_use: Usar cuando se pida "cierra la sesión", "cierra la sesión de código con la documentación y los commits", "documenta todo y prepara los commits", "deja todo listo para seguir desde otro agente" o "cerremos por hoy". No cuando se pida pausar, ni por un push solo.
---

In this repository the session log is `.claude/logs/agent-changelog.md` (its format is at its end),
the roadmap's process section is §*Proceso y herramientas*, the gate is `./gradlew check` read by its
exit code (the `verify` skill), and commits follow the `commit` skill: made on a branch when their piece passes,
grouped by context, each green in a `git worktree`. Where a step below names something this repository
defines differently, this repository's wins.
