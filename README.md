# claude-code-branch-pr: PR / MR descriptions for your branch with Claude Code

[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-7c4dff)](https://github.com/rewin0087/claude-code-branch-pr#install)
[![Version](https://img.shields.io/github/v/tag/rewin0087/claude-code-branch-pr?sort=semver&label=version)](https://github.com/rewin0087/claude-code-branch-pr/tags)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/docs-website-blue)](https://rewin0087.github.io/claude-code-branch-pr/)

**`/branch-pr` is a skill and plugin for [Claude Code](https://claude.com/claude-code)** that writes the pull request (GitHub, Bitbucket, Azure DevOps) or merge request (GitLab) description for the **current git branch**. Type `/branch-pr`, optionally paste the ticket on the next lines, and you get a brief, copy-paste-ready Markdown description:

- **Overview**: the problem and what this change does about it, with the ticket reference.
- **Changes**: what changed, grouped by behaviour, not a file dump.
- **Caveats**: migrations, new env vars and feature flags, new dependencies, breaking changes, deploy order, TODOs left in, and requirements that are **not done**.
- **QA test scenarios**: a short checklist covering the success path, validation, failures, edge cases and one regression check.

Plus a [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) title with the type and the affected area: `feat(refunds): support partial refunds with amount validation`, `fix(auth)!: reject expired tokens on refresh`. The description is saved to `.branch-pr/PR_DESCRIPTION.md`, **copied to your clipboard**, and shown raw in the chat.

![A pull request description written by /branch-pr: a Conventional Commits title, then Overview, Changes, Caveats and QA test scenarios](docs/images/pr-rendered.png)

## Features

- **Branch-aware.** Diffs the branch against its base (auto-detected: origin's HEAD, main, master, develop), including uncommitted and untracked work, and reads every commit message for the intent.
- **Checked against the requirements.** Paste the ticket after the command, or pass a file, URL or ticket id. Each requirement is mapped to the change; anything not done becomes a caveat.
- **Conventional Commits title.** `type(scope): description`, with the type and scope suggested from your commits and changed files, and `!` for breaking changes.
- **Caveats that matter.** Migrations, env vars, feature flags, new dependencies, routes, removed public code, deleted tests, TODOs and debug output are flagged by the scripts, then checked against the code by Claude.
- **Short QA test scenarios.** A checklist covering the success path, validation, failures, edge cases and one regression check.
- **Your template, filled.** Uses the repo's own GitHub PR or GitLab MR template when it has one.
- **Copy and paste.** Raw Markdown in the chat, saved to `.branch-pr/PR_DESCRIPTION.md` and copied to your clipboard, plus the `gh pr create` / `glab mr create` command.
- **Checked before you paste.** Sections, title format, the platform's size limit, secret-looking values, placeholders and local paths.
- **GitHub, GitLab, Bitbucket and Azure DevOps.** Detected from `origin`: "pull request" or "merge request", and the right size limit.

## Install

### As a Claude Code plugin (recommended)

In Claude Code:

```text
/plugin marketplace add rewin0087/claude-code-branch-pr
/plugin install branch-pr@rewin0087-branch-pr
```

From a shell: `claude plugin marketplace add rewin0087/claude-code-branch-pr && claude plugin install branch-pr@rewin0087-branch-pr`.

Claude Code namespaces plugin commands, so the plugin runs as **`/branch-pr:branch-pr`**. Update it with `claude plugin update branch-pr@rewin0087-branch-pr`.

### As a standalone skill (plain `/branch-pr`)

If you'd rather type `/branch-pr`, clone it as a skill. For every project:

```bash
git clone https://github.com/rewin0087/claude-code-branch-pr.git ~/.claude/skills/branch-pr
```

Or for one project only (available when you start `claude` in that project):

```bash
git clone https://github.com/rewin0087/claude-code-branch-pr.git <repo>/.claude/skills/branch-pr
```

Update with `git -C ~/.claude/skills/branch-pr pull`.

> Claude Code looks for project skills from the folder where you start it up to that repo's root, and `/branch-pr` describes the repo you start it in. If you work across several repos, install it globally so it's available in each one.

### Permissions

The skill pre-approves only what it needs to read your branch: its own two scripts (`collect.py`, `finalize.py`), read-only git commands (`git diff`, `log`, `show`, `status`, `grep`, `rev-parse`, `ls-files`), and writing inside `.branch-pr/`. Anything else, such as fetching a ticket URL, pushing a branch or running `gh pr create` with `--create`, asks you first.

**Requirements:** Claude Code, `git`, and Python 3.8+ (standard library only). Optional: `gh` (GitHub) or `glab` (GitLab) for `--create`; a clipboard tool (`pbcopy` on macOS, `wl-copy`, `xclip` or `xsel` on Linux, `clip.exe` on Windows/WSL). Tested on macOS; Linux should work, and reports are welcome.

## Usage

Plugin installs use `/branch-pr:branch-pr`; standalone installs use `/branch-pr`. Run it from the repository whose branch you want to describe.

```text
/branch-pr
/branch-pr SHOP-42
/branch-pr https://tracker.example.com/browse/SHOP-42
/branch-pr docs/tickets/shop-42.md --base develop
/branch-pr
As a support agent I can refund part of an order.
- Amount must be > 0 and <= remaining balance
- Refunds above the configured limit are rejected
```

| Option | Meaning |
|---|---|
| `--base <branch>` | Base branch (default: auto-detected main / master / develop / origin's HEAD) |
| `--committed-only` | Leave uncommitted and untracked work out |
| `--template <file>` / `--no-template` | Fill this template / ignore the repo's own |
| `--platform github\|gitlab\|bitbucket\|azure` | Override the host detected from `origin` |
| `--no-copy` | Don't copy to the clipboard |
| `--draft` | The suggested create command opens a draft |
| `--create` | Open the PR/MR with `gh` / `glab` after you confirm |
| `-- <text>` | Extra instructions ("mention the rollout plan", "shorter") |

## How it works

1. **`collect.py`** diffs the branch against its merge-base with the base branch (uncommitted and untracked work included), and writes `.branch-pr/context.json` and `diff.patch`:
   - commits, and ticket ids from the branch name and commit messages (`closes #17` is noticed);
   - each changed file's kind (source, test, migration, schema, dependency, config, infra, CI, docs, ...), +/- lines and its offset in the patch, so a big diff can be read in parts;
   - **caveat signals**: migrations, dependency changes, env vars read by new code, feature flags, routes and GraphQL fields, removed public definitions, deleted tests, TODOs, debug output and secret-looking values;
   - the repo's own PR/MR template (`.github/pull_request_template.md`, `.gitlab/merge_request_templates/*.md`, ...);
   - the hosting platform, from `origin`;
   - **title hints**: a suggested Conventional Commits type (from conventional commit messages already on the branch, or from the file kinds) and scope candidates from the changed areas.
2. **Claude reads** the requirements, the commits and the diff, and checks each signal against the code. Only the real ones become caveats. Each requirement is mapped to done / partly done / not done.
3. It writes the title and description, filling the repo's template when there is one.
4. **`finalize.py`** checks the result: a valid Conventional Commits title (known type, scope, `!` matching a breaking-change caveat), all sections present, QA scenarios listed, under the platform's size limit, no secret-looking values, no leftover placeholders or local paths. Then it copies the description to the clipboard and prints the `gh pr create` / `glab mr create` command.

Nothing in your repo changes except `.branch-pr/`, which is git-ignored automatically. Nothing is pushed or opened unless you pass `--create` and confirm. The scripts use only the Python 3 standard library.

### Files

```text
SKILL.md                          the workflow Claude follows
references/description-format.md  the title and description format, with an example
scripts/
  collect.py                      the branch -> .branch-pr/context.json + diff.patch
  finalize.py                     checks the written title + description, copies it
  prkit/                          the logic in classes, one per file (see Code layout)
docs/                             the GitHub Pages site
```

## Example output

See [references/description-format.md](references/description-format.md) for the format rules and a full example, and the [website](https://rewin0087.github.io/claude-code-branch-pr/) for the rendered and raw Markdown side by side.

## Code layout

Two CLIs, `scripts/collect.py` and `scripts/finalize.py`, built on the `scripts/prkit` package. Each class lives in its own file, grouped by what it is about:

| Package | Classes |
|---|---|
| `core/` | `Git` (git CLI queries), `JsonFile`, `Clipboard`, `PRError` |
| `branch/` | `BaseResolver` (which base, which merge-base), `ChangeSet`, `ChangedFile`, `UntrackedFile`, `DiffStatParser`, `FileKind`, `PatchWriter`, `TicketRefs` |
| `hosting/` | `HostingPlatform` (GitHub, GitLab, Bitbucket, Azure), `CreateCommand` (`gh` / `glab`), `TemplateFinder` |
| `signals/` | `CaveatSignals` (runs the rules), `FileSignals`, one `LineRule` per signal (`EnvVarRule`, `FeatureFlagRule`, `RouteRule`, `RemovedDefinitionRule`, `TodoRule`, `DebugOutputRule`, `SecretRule`), `FileHunks`, `SignalList`, `patterns` |
| `title/` | Conventional Commits `vocabulary`, `ConventionalTitle`, `TypeHint`, `ScopeHint`, `TitleHints` |
| `description/` | `DescriptionChecker` (runs `TitleCheck`, `SectionCheck`, `ContentCheck`), `MarkdownDoc`, `Findings` |
| `collect/` | `Collector`, `CollectOptions`, `CollectDigest`, `OutputDir`, `Repository` |
| `finalize/` | `Finalizer`, `FinalizeOptions`, `FinalizeDigest`, `WrittenDescription` |

## Related

- [`/branch-review`](https://github.com/rewin0087/claude-code-review): AI code review of your branch.
- [`/branch-qa`](https://github.com/rewin0087/claude-code-branch-qa): headless E2E and functional QA of your branch against its ticket.
- [`/investigate`](https://rewin0087.github.io/claude-code-investigate/): trace a flow and reproduce bugs.

## Contributing

Issues and pull requests are welcome. If `/branch-pr` saved you time, a ⭐ on GitHub helps other developers find it.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT
