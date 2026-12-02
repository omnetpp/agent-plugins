# Working on the OMNeT++ agent plugins

This repository is a plugin marketplace with one plugin, `omnetpp`, in `plugins/omnetpp/`.
Its skills are in `plugins/omnetpp/skills/<skill>/SKILL.md`. An agent installs the plugin by
copying its folder, so nothing in it may refer to a file outside that folder.

## Skill prefixes

| Prefix | Applies to |
|---|---|
| `omnetpp-model-*` | OMNeT++-based simulation models: INET, Simu5G, user models |
| `omnetpp-tooling`, `omnetpp-model-doc-*` | the OMNeT++ command-line tools |
| `dev-*` | any software project |
| `generic-*` | not tied to a simulator, used by INET work |
| `inet-*` | INET and INET-based libraries |

The Simu5G skills (`simu5g-*`) are not published here. A skill may name them only as an
example or an optional pointer, on a line that says "e.g." or "if installed": "the
project's runner (e.g. `simu5g-fingerprint-testing`)".

## Manifests and versions

The manifests and marketplace catalogs of every harness are generated from `plugins.json`.
Do not edit them by hand. After changing `plugins.json`, run:

```bash
node scripts/gen-manifests.mjs
```

Claude Code keeps an installed plugin until its version changes, so a release bumps it: `node scripts/bump-version.mjs <major|minor|patch>`. Then
tag the release commit `vX.Y.Z`.

A new skill needs no manifest change: every harness finds `plugins/omnetpp/skills/` by
itself.

## Trying out changes

Load the plugin from the checkout for one session; edits take effect on the next start:

```bash
claude --plugin-dir plugins
```

Or register the checkout as a marketplace (`claude plugin marketplace add .`) and install from
it. That install reads the plugin folder in place.

## Checks

CI (`.github/workflows/ci.yml`) runs these; run them before you commit:

```bash
node scripts/gen-manifests.mjs --check
node scripts/check-skills.mjs
claude plugin validate --strict . && claude plugin validate --strict plugins/omnetpp
node tests/hook-smoke.mjs && node tests/tools-smoke.mjs
```

`check-skills.mjs` enforces the rules below. The smoke tests run the lint hook, the
language server and the MCP server through `bin/opp-run.mjs`, against `tests/project/`.

## Rules for skills

- **Refer to other skills by name**, never by a relative path such as
  `../omnetpp-model-fingerprint-testing/SKILL.md`.
- **Generic skills have no commands.** A concrete invocation belongs in a project skill.
- **Project skills have no duplicated content.** They hold only differences, exceptions and
  local workflows. They start by pointing to the generic skill, and they win when the two
  conflict. Example: `omnetpp-model-fingerprint-testing` (concepts) plus
  `inet-fingerprint-testing` (the INET runner).
- **Every description says what the skill does and when to use it** ("Use when ..."). The
  description is all an agent sees before it decides to load the skill.
- **Nothing private.** No home directories, personal plan repos, user names or internal
  notes. Use variables (`$INET_ROOT`) or describe the location by its role.
- Commit subjects follow the `dev-commit-messages` skill.
