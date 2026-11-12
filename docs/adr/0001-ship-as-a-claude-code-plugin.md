# Ship the skills as a Claude Code plugin; keep symlinks for local editing

Until now, skills were installed by hand with two symlink hops (repo → `~/.agents/skills/` →
`~/.claude/skills/`). That works on one machine but cannot be shared, and nothing tells another
machine that a skill has changed.

## Decision

- The repo is a **single-plugin marketplace**. `.claude-plugin/marketplace.json` (marketplace `chris`)
  lists one plugin, `chris-skills`, with `source: "./"`.
- `.claude-plugin/plugin.json` names each shipped skill in an explicit `skills` array, rather than relying
  on discovery. Work in progress can then sit in the repo without shipping. This follows
  [mattpocock/skills](https://github.com/mattpocock/skills), which does the same for the same reason.
- The **symlink install stays** as the way to edit skills. The plugin install copies into a cache, so
  edits are not live until a new version is installed.

## Invariants this creates

- Every shipped skill has an entry in `plugin.json`'s `skills` array.
- Claude Code uses `plugin.json`'s `version` to decide when installed users get an update, so **every
  release bumps it**. A commit with no bump does not reach anyone.
- Plugin skills are namespaced: `/chris-skills:<skill>`.

## Deferred

- **Release automation** (changesets plus a release Action, as Matt uses). With one skill and one
  author, bumping by hand is cheaper. Revisit if releases become frequent or other people contribute.
- **A LICENSE**, which the official plugin directory requires before it accepts a submission. It does not
  block installing from this repo.
