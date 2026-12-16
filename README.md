# agent-skills

Skills for Claude Code, kept in git so they can be versioned, reviewed and shared.

## Install

A plugin updates itself. Symlinks give you editable, live files. Choose one per machine: if you install
both, every skill shows up twice.

<details open>
<summary><strong>Claude Code plugin</strong> (to use the skills)</summary>

```sh
/plugin install chris-skills --marketplace cbuchert/agent-skills
```

On Claude Code older than 2.1.275, add the marketplace first:

```sh
/plugin marketplace add cbuchert/agent-skills
/plugin install chris-skills@chris
```

**Updates:** Claude Code fetches a new release when the `version` in
[`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) changes, not on every commit. Marketplaces
you add yourself do not auto-update by default. Turn it on for `chris` under `/plugin` → Marketplaces,
or run `/plugin marketplace update chris` by hand.

Plugin skills are namespaced, so the command is `/chris-skills:fresh-agent-handoff`.

</details>

<details>
<summary><strong>Symlinks</strong> (to edit the skills, with changes live straight away)</summary>

On a Machine set up by the environment_setup installer, it clones this repo to
`~/Development/agent-skills` and links each skill folder straight into `~/.claude/skills`. By hand,
from the repo:

```sh
ln -s "$PWD/fresh-agent-handoff" ~/.claude/skills/fresh-agent-handoff
```

The older two-hop install through `~/.agents/skills` is retired on these Machines: one hop leaves one
link to keep right.

**Verify the link resolves to the repo:**

```sh
readlink -f ~/.claude/skills/fresh-agent-handoff   # → …/agent-skills/fresh-agent-handoff
```

Editing here updates the installed skill with no re-copy. **No restart is needed** — a newly linked skill
is picked up by the running session.

</details>

⚠️ `fresh-agent-handoff` sets `disable-model-invocation: true`, so it is **user-invoked only**: type
`/fresh-agent-handoff` (or `/chris-skills:fresh-agent-handoff` from the plugin). An agent cannot fire it on its own, which is deliberate — writing a handoff is
expensive and explicit. `find-skills` is model-invoked: Claude uses it when you ask for a capability a skill might provide.

## Skills

| Skill | What it does |
|---|---|
| [`fresh-agent-handoff`](./fresh-agent-handoff) | Writes an operational handoff so a fresh agent can pick up long-running, multi-session work without losing measured state. Produces a handoff document committed to the repo and a warmup prompt on the clipboard. |
| [`find-skills`](./find-skills) | Helps discover and install agent skills when you ask "how do I do X" or "is there a skill for X". Vendored from vercel-labs/skills. |

### `fresh-agent-handoff`

Written after six sessions of a multi-agent orchestration where each session inherited the previous
one's work through a handoff document, and where **each handoff was found to contain a specific wrong
claim by the session that inherited it** — a moved commit, a dead terminal session, a blocker that had
been fixed before it was read.

The skill encodes what stopped that happening: re-measure every figure before writing it, say what you
could not verify, lead with what needs the human, give discovery commands rather than values, and never
pin the document to an identifier it invalidates by existing.

It also encodes the operating model that made the chain work: **the incoming agent orchestrates and
does not code.** Its context is the scarce resource, so it spends it briefing sub-agents and reviewing
what they produce — parallelising hard, **splitting on file contention rather than subject matter**, and
treating every green report as a claim to be verified rather than a fact.

⚠️ It is deliberately **not** a conversation summariser. A summary compacts what was said; a handoff
carries what is true, and most of that was established by tool calls rather than discussion.

### `find-skills`

Vendored, unchanged, from [vercel-labs/skills](https://github.com/vercel-labs/skills)
(`skills/find-skills/SKILL.md` at commit `773fb2c7bbf16781670a3520affc4abd0c6151ae`, 2026-07-10). It was
installed through `~/.agents` until the two-hop store was retired; keeping it here means it arrives
with every other skill. It is MIT-licensed, © 2026 Vercel, Inc.; the notice is in
[`find-skills/LICENSE`](./find-skills/LICENSE). To take an upstream update, copy the new `SKILL.md` over
it, keep the provenance comment under the frontmatter current, and release.

## Releasing

1. Add the skill's folder to the `skills` array in [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json).
   A skill that is not listed there is not shipped.
2. Bump `version` in `plugin.json` (semver). Without a bump, installed users never receive the change.
3. Run `claude plugin validate . --strict`, then merge to `main`.

Why the repo ships as a plugin: [docs/adr/0001-ship-as-a-claude-code-plugin.md](./docs/adr/0001-ship-as-a-claude-code-plugin.md).
