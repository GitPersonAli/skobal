# Archived skill-manager direction

Skobal is currently maintained as a collection of standalone skills. Users can
install the skill folders directly in Claude Code or use the skills.sh CLI to
install them into compatible agents. [Current installation instructions](../../README.md)

The earlier direction proposed making Skobal a local-first skill manager. A Git
checkout would supply the skills, profiles would select skill sets for each
context, and filesystem adapters would install them in each agent. `skillctl`
would own updates and report what was installed.

The proposed next milestone was to install Design Studio into Claude Code and
Codex from one profile, persist the selected profile and install mode, validate
new revisions before activation, and report the active revision per agent. This
milestone is archived for future reference.

The [legacy `skillctl` reference](skillctl-reference.md) documents the existing
installer, profiles, adapters, and state manifest for people who already use them.
