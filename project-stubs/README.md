# Project stubs

Master copies of the files that a project repository (INET, OMNeT++) carries so
that its contributors' agents use the plugin. Each folder holds three files:

| File | Install as | Purpose |
|---|---|---|
| `SKILL.md` | `.claude/skills/<project>/SKILL.md` | Entry-point skill: which skills apply to which task, the project's always-on basics. It tells the user how to install the plugin when it is missing. |
| `settings.json` | `.claude/settings.json` (merge the two keys into an existing file) | Claude Code: registers the `omnetpp` marketplace and enables the `omnetpp` plugin. |
| `AGENTS.md` | one line in the project's `AGENTS.md` | For other agents: which plugin to install. |

With `settings.json` committed, Claude Code registers the marketplace once a teammate trusts
the folder. Each teammate still installs the plugin once,
`claude plugin install omnetpp@omnetpp`; until then, `/plugin` shows it as not installed.

Edit the masters here and copy them into the project repositories; keep the project copies
identical to the masters.
