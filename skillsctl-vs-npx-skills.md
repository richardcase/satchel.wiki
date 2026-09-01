# How is skillsctl different to `npx skills`?

## Acknowledgement

`skillsctl` owes a debt to two existing tools. From the project's own
[Acknowledgements](https://github.com/richardcase/skillsctl/blob/main/README.md#acknowledgements):

> Some of skillsctl's functionality is inspired by the great
> [`npx skills`](https://github.com/vercel-labs/skills) from Vercel.

The other acknowledged inspiration is **Homebrew** — skillsctl describes
itself as "Homebrew for agent skills," and borrows Homebrew's core idea of a
package manager with a receipt for every install, rather than files copied
by hand. `npx skills` supplied the other half: it was the first tool to
treat "install a skill from a GitHub repo into my coding agent" as a CLI
command at all, and skillsctl's `install owner/repo` source syntax, its
one-canonical-copy-symlinked-to-every-agent model, and its interactive
picker for a repo holding several skills all follow patterns `npx skills`
established first. This page is not a case against `npx skills` — it's a
straight answer to "why does a second tool in this space exist," written for
anyone choosing between them.

## What they share

Both tools solve the same base problem — "get a skill from a git repo onto
disk where my agent(s) can read it" — and land on similar answers:

- **`owner/repo`-style sources.** Both accept a GitHub shorthand, a full git
  URL, a path to a skill nested inside a repo, and a local directory.
- **One copy, many agents, via symlinks.** Both fetch a skill once and
  symlink it into each configured agent's skills directory rather than
  copying it per agent — `npx skills`' README calls this its recommended
  "Symlink" install method ("Single source of truth, easy updates"), which
  is skillsctl's *only* install method.
- **A repo with several skills doesn't guess.** Both stop and let you pick:
  `npx skills add` and `skillsctl install` each show an interactive
  checklist when a source contains more than one skill.
- **Search across a registry.** `npx skills find` and `skillsctl search`
  both let you discover a skill by keyword instead of already knowing
  `owner/repo`.
- **List and remove what's installed.** Both have a `list`/`ls` and a
  `remove` command scoped to what each tool itself installed.
- **CLI-first, agent-agnostic.** Neither is tied to one coding agent —
  both fan skills out to whichever agents are configured on the machine.

## Where skillsctl goes further

`npx skills` is a lean, general-purpose installer — its own commands cover
`add`, `use` (try a skill without installing it, or hand it straight to an
agent, e.g. `npx skills use owner/repo@skill | claude`), `list`, `find`,
`remove`, `update`, and `init` (scaffold a `SKILL.md`). skillsctl covers
that same ground and then builds a fuller package-manager lifecycle on top
of it:

| Area | `npx skills` | skillsctl |
| --- | --- | --- |
| Provenance | A symlink into the canonical copy; no separate record inspected by the CLI | A **receipt** per install (source, ref, resolved sha, pin state, every symlink created) — `list`, `info`, `doctor` read it back |
| Dry run | Not documented as a flag | Every mutating command takes `--dry-run` and prints the exact plan it will execute — not a separate code path |
| Reviewing an update | `update [skills]` applies changes directly | `diff <name>` shows the literal unified diff an update would bring in, before you take it |
| Undoing an update | Not offered | `rollback <name>` swaps back to the pre-update revision; it's a toggle, so running it twice returns you to where you started |
| Pinning | Not offered | `install --ref v1.2.0 --pin`, plus standalone `pin`/`unpin` to freeze or release a version after the fact |
| Health check | Not offered | `doctor` reports every disagreement between the receipts and the filesystem (missing links, dangling links, orphaned store revisions) and names the fix for each, exiting non-zero for CI |
| Disk reclamation | Not offered | `gc` deletes store revisions and git mirrors no receipt references any more |
| Extra install channels | git only | git, **Claude Code plugins** (`name@marketplace`, installed via `claude plugin` and fanned out to agents that can't install plugins themselves), and **OCI artifacts** (`package`/`install oci://...`, with optional `cosign` signing/keyless verification) |
| Team-shared installs | Not offered | `bundle` writes a `skills.toml` manifest of what's installed; `sync` installs from a local file or a git-hosted team profile repo, and only ever adds |
| Authoring checks | Not offered | `lint` validates a `SKILL.md`'s frontmatter before you publish it |
| Recovering hand-installed skills | Not offered | `adopt` records skills that were symlinked into an agent by hand (or by another tool) so they become receipts skillsctl can manage |

Two areas run the other way, worth being upfront about:

- **Agent breadth.** `npx skills`' README lists support for over 75 coding
  agents out of the box. skillsctl ships a built-in table of about a dozen
  (Claude Code, Codex, Gemini, Cursor, Windsurf, Cline, Continue, Zed, Amp,
  OpenCode, GitHub Copilot, Antigravity, Kiro) — enough to add any other
  agent by hand with one `[[target]]` block in its config, but the built-in
  list is shorter.
- **Trying before installing.** `npx skills use` generates a one-off prompt
  from a skill, or launches a supported agent with it directly, without
  writing anything to disk. skillsctl has no equivalent — every skill it
  touches gets installed and receipted.

## A concrete example of why the receipt matters

`npx skills` extracts a downloaded GitHub tarball rather than a git
checkout, so the resulting directory carries no `.git` — instead it leaves
a `skills-lock.json` sidecar file naming, per skill, the GitHub repo it came
from. That's enough for `npx skills` itself to manage what it installed, but
a tool trying to adopt or reason about the same directory from the outside
has to know to look for that sidecar rather than a working copy. skillsctl
sidesteps the question entirely: the receipt *is* the source of truth for
every skill it installs, regardless of which channel fetched it, so `list`,
`info`, `diff`, `update` and `rollback` never need to infer anything from
what's sitting on disk.

## Summary

Both tools answer "how do I get an agent skill from a git repo onto my
machine," and skillsctl's source syntax, symlink model and interactive
multi-skill picker all follow `npx skills`' lead. Where skillsctl differs is
the layer built on top: a receipt for every install that makes update,
diff, rollback, pin and doctor all exact rather than inferred, plus two
extra install channels (Claude Code plugins and signed OCI artifacts) and a
team-manifest workflow (`bundle`/`sync`). If you want the lightest possible
way to try or install a skill for one agent, `npx skills` — including its
much longer built-in agent list — is the simpler tool. If you're managing a
growing set of skills across several agents and want to know exactly what's
installed, update it with confidence, and undo it if the update was bad,
that's the problem skillsctl is built to solve.
