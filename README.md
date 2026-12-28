![ThisDamnThing Software Production](docs/assets/banner.png)

# Software Production

A [ThisDamnThing](https://usetdt.com) stack for taking software projects from a brief to working code. It
provides skills and templates for project onboarding, planning, implementation
and handoffs, plus optional project rules, pre-commit privacy review and a
hands-on test playbook. Work
stays in your linked source repository, with questions handled in chat or [ThisDamnThing](https://usetdt.com) UI.

## Release status

Version: **0.5.0**. Canonical source: [CharlGottschalk/tdt-software-production](https://github.com/CharlGottschalk/tdt-software-production).
0.5.0 adds the `playbook` and `play` skills for testing a project by hand, or with
nested agent sessions, before launch. 0.4.0 added project graph guidance (skills query an existing
[graphify](https://github.com/Graphify-Labs/graphify) graph before broad searches;
community integration, not affiliated with or endorsed by Graphify Labs) and a
non-interactive privacy review with commit-only resume for orchestrators. It is
compatible with the 0.3.0 layout: shared identity lives in
`.tdt-project/project.json`, this stack's artifacts live under
`.tdt-project/tdt-software-production/`, and `.tdt/` is reserved for workspace
harnesses. Rerunning constitution setup upgrades an unedited loader.
The registry commands below are the planned public installation path; production
listing and installation are still awaiting release verification.

Local acceptance is on Linux x86_64 with Python 3.12 and Claude/Codex. macOS
and native Windows are unverified. The constitution setup helper currently requires POSIX.
Agent-directed work follows the linked project instructions and user authorization;
source edits, Git operations and external services are disclosed in the usage guide.

## Install

With [ThisDamnThing](https://usetdt.com) installed and a workspace initialized, ask your agent to install
`tdt-software-production` using `/tdt-install-stack` (Claude) or
`$tdt-install-stack` (Codex). The skill finds the stack in the marketplace,
shows the selected release for review and installs it from the registry.

Or use the CLI, replacing the workspace path with your own:

Run the path-based examples from a parent directory containing `workspace` and
the stack source directories. Paths are relative to that directory; adjust them
to your layout. Commands without `--workspace` run from the workspace root.

```sh
tdt stack install tdt-software-production --inspect
tdt --workspace ./workspace stack install tdt-software-production
```

Review the inspected release and any prerequisites before running the install command.
Restart Claude or Codex in your
[ThisDamnThing](https://usetdt.com) workspace to load the skills, then start with
`/tdt-software-production-add` for existing source or
`/tdt-software-production-brief` for a new project. In Codex, use `$` instead
of `/`, or select the skill from the picker.

See the [usage guide](docs/usage.md) for the full workflow and available skills.

## License

Licensed under the [Apache License 2.0](LICENSE). Copyright Charl Gottschalk.

This candidate requires ThisDamnThing 0.1.1 or newer for category-free marketplace
manifests. Existing published releases keep their original requirements.
