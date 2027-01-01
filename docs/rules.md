---
seo_title: "Commit Check rules: commits, branches, PRs and AI agents"
description: "Every Commit Check rule, CC001 to CC604: what it checks, why it matters, and the options that control it."
---

# Rules

Every check that can report a failure has a **stable rule ID**. Rule IDs never
change once released, so they are safe to reference in commit messages, code
review comments, issue templates, and tooling.

Rule IDs appear in commit-check's output and in `--format json` results:

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC003 subject-imperative failed: docs: revamped the profile
  Commit message should use imperative mood (e.g., 'fix bug' not 'fixed bug', 'add feature' not 'adding feature')
  Suggest: Change the first verb to imperative form, e.g., 'fix' instead of 'fixed'/'fixes'/'fixing'
  Docs:    https://commit-check.com/rules/#cc003
```

`--compact` prints one line per failure, keeping the rule ID and dropping the
explanation, suggestion, and documentation link:

```text
[FAIL] CC003 subject-imperative: docs: revamped the profile
```

When the correction is mechanical, the suggestion names it instead of
repeating the rule — and `--format json` carries the corrected value in a
`fix` field (see [Reading the JSON](example.md#reading-the-json)):

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC001 message failed: Fix: add x
  The commit message should follow Conventional Commits. See https://www.conventionalcommits.org
  Suggest: Use "fix: add x"
  Docs:    https://commit-check.com/rules/#cc001
```

## How to read this page

Rule IDs are grouped by what they inspect:

| Range | Category | Inspects |
|---|---|---|
| `CC0xx` | [Commit message](#commit-message-rules) | The subject, body, and trailers of a commit message |
| `CC1xx` | [Author](#author-rules) | The author's name and email |
| `CC2xx` | [Branch](#branch-rules) | The current branch's name and its position relative to a target branch |
| `CC3xx` | [Push and files](#push-rules) | The push operation, and the files a commit touches |
| `CC4xx` | [Tag](#tag-rules) | The names of the tags pointing at the commit |
| `CC5xx` | [Pull request](#pull-request-rules) | The description of a pull request |
| `CC6xx` | [Agent config](#agent-config-rules) | The settings in the coding agent config files a commit touches |

Two things determine whether a rule runs:

**The check you select.** commit-check only evaluates the checks you ask for on
the command line. `commit-check --message` never reports a branch rule. The
*Check* column in the tables below shows which flag activates each rule.

**Its configuration.** Within a selected check, the *Default* column shows
whether the rule is active with no configuration at all:

| Default | Meaning |
|---|---|
| ✅ On | Enforced out of the box. Disable it through the listed option. |
| ⚪ Off | Not enforced until you opt in through the listed option. |

Rules that are off by default are not lesser rules — they encode conventions
that are right for some projects and wrong for others. Turning on
[CC002](#cc002) makes sense for a project that capitalizes subjects, and is
actively harmful for one that does not.

!!! tip

    Every option named below is documented in full — with its type, default, and
    the matching environment variable and CLI flag — in
    [configuration](configuration.md).

## Rule index

### Commit message rules (`CC0xx`) { #commit-message-rules }

Run with `-m` / `--message`.

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC001](#cc001) | `message` | The commit message should follow Conventional Commits | `-m` | ✅ On |
| [CC002](#cc002) | `subject-capitalized` | Subject must start with a capital letter | `-m` | ⚪ Off |
| [CC003](#cc003) | `subject-imperative` | Commit message should use imperative mood | `-m` | ⚪ Off |
| [CC004](#cc004) | `subject-max-length` | Subject must be at most `{max_len}` characters | `-m` | ✅ On |
| [CC005](#cc005) | `subject-min-length` | Subject must be at least `{min_len}` characters | `-m` | ✅ On |
| [CC006](#cc006) | `allow-merge-commits` | Merge commits are not allowed | `-m` | ⚪ Off |
| [CC007](#cc007) | `allow-revert-commits` | Revert commits are not allowed | `-m` | ⚪ Off |
| [CC008](#cc008) | `allow-empty-commits` | Empty commit messages are not allowed | `-m` | ⚪ Off |
| [CC009](#cc009) | `allow-fixup-commits` | Fixup commits are not allowed | `-m` | ⚪ Off |
| [CC010](#cc010) | `allow-wip-commits` | WIP commits are not allowed | `-m` | ⚪ Off |
| [CC011](#cc011) | `require-body` | Commit body is required | `-m` | ⚪ Off |
| [CC012](#cc012) | `require-signed-off-by` | Signed-off-by trailer not found in the latest commit | `-m` | ⚪ Off |
| [CC013](#cc013) | `ai-attribution` | AI attribution policy violation | `-m` | ⚪ Off |
| [CC014](#cc014) | `ai-disclosure` | AI assistance is not disclosed with an accepted trailer | `-m` | ⚪ Off |
| [CC015](#cc015) | `ai-co-author` | An AI tool is credited as a co-author | `-m` | ⚪ Off |
| [CC016](#cc016) | `ai-signoff` | An AI tool signed off the commit | `-m` | ⚪ Off |
| [CC017](#cc017) | `ai-author` | An AI tool is the commit author | `-m` | ⚪ Off |
| [CC018](#cc018) | `body-max-line-length` | Body lines must be at most `{max_len}` characters | `-m` | ⚪ Off |
| [CC019](#cc019) | `allow-ai-session-links` | Links to AI sessions are not allowed | `-m` | ⚪ Off |

</div>

### Author rules (`CC1xx`) { #author-rules }

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC101](#cc101) | `author-name` | The author name seems invalid | `-n` | ✅ On |
| [CC102](#cc102) | `author-email` | The author's email seems invalid | `-e` | ✅ On |

</div>

### Branch rules (`CC2xx`) { #branch-rules }

Run with `-b` / `--branch`.

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC201](#cc201) | `branch` | The branch should follow Conventional Branch | `-b` | ✅ On |
| [CC202](#cc202) | `merge-base` | Current branch is not rebased onto target branch | `-b` | ⚪ Off |

</div>

### Push and file rules (`CC3xx`) { #push-rules }

The file rules run with `-f` / `--files`. They read only the paths and sizes
recorded in a commit — never file contents, which is a
[different tool's job](#cc303).

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC301](#cc301) | `no-force-push` | Force push is not allowed | `--no-force-push` | ⚪ Off |
| [CC302](#cc302) | `file-size` | File exceeds the maximum size of `{max_size}` | `-f` | ⚪ Off |
| [CC303](#cc303) | `file-pattern` | File path matches a prohibited pattern | `-f` | ⚪ Off |
| [CC304](#cc304) | `path-length` | File path exceeds `{max_len}` characters | `-f` | ⚪ Off |

</div>

### Tag rules (`CC4xx`) { #tag-rules }

Run with `-t` / `--tag`.

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC401](#cc401) | `tag` | The tag name does not match the required pattern | `-t` | ✅ On |

</div>

### Pull request rules (`CC5xx`) { #pr-rules }

CC501 to CC503 run with `--pr-body`, on a pull or merge request description
piped on stdin, and CC504 and CC505 with `--pr-files`, on the files and lines
the pull request changes. Each is off until its `[pull_request]` option is set.

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC501](#cc501) | `ai-declaration` | The pull request description does not say whether AI tools were used | `--pr-body` | ⚪ Off |
| [CC502](#cc502) | `issue-reference` | The pull request description does not reference an issue | `--pr-body` | ⚪ Off |
| [CC503](#cc503) | `description-min-length` | The pull request description is too short | `--pr-body` | ⚪ Off |
| [CC504](#cc504) | `max-changed-files` | The pull request changes too many files | `--pr-files` | ⚪ Off |
| [CC505](#cc505) | `max-changed-lines` | The pull request changes too many lines | `--pr-files` | ⚪ Off |

</div>

### Agent config rules (`CC6xx`) { #agent-rules }

Run with `-f` / `--files`, once `[agent] enabled = true` is set. Unlike the
file rules, they read the contents of the coding agent config files a commit
touches, as the commit holds them.

<div class="rules-index" markdown>

| Code | Name | Message | Check | Default |
|---|---|---|---|---|
| [CC601](#cc601) | `agent-mcp-auto-approve` | MCP servers are approved without asking | `-f` | ⚪ Off |
| [CC602](#cc602) | `agent-api-endpoint` | API requests are sent to another endpoint | `-f` | ⚪ Off |
| [CC603](#cc603) | `agent-full-access` | The agent runs without asking or without a sandbox | `-f` | ⚪ Off |
| [CC604](#cc604) | `agent-unrestricted-trigger` | Anyone can start the agent | `-f` | ⚪ Off |

</div>

## Commit message rules

### message (CC001) { #cc001 }

**What it does**

Checks that the commit message subject follows the
[Conventional Commits](https://www.conventionalcommits.org) specification:
`<type>(<scope>)!: <description>`.

A subject that a merge tool writes, such as git's `Merge branch 'main' into
topic` or GitHub's `Merge pull request #12 from …`, is accepted as it is;
whether merge commits are allowed at all is [CC006](#cc006)'s call. A subject
someone typed that merely starts with `Merge `, such as `Merge the parser
rewrite`, is judged like any other.

From 2.30.0 the subjects Bitbucket and Azure DevOps write when they merge a
pull request are accepted too:

| Host | Subject |
|---|---|
| Bitbucket Cloud, merge or squash | `Merged in feature/x (pull request #12)` |
| Bitbucket Cloud, syncing a branch with its target | `Merged main into feature/x`, when the commit is a merge |
| Bitbucket Data Center, merge | `Pull request #12: Drop the old trigger` |
| Azure DevOps, merge or squash | `Merged PR 12: Drop the old trigger` |

A Bitbucket Data Center squash carries the pull request title behind the same
`Pull request #12: ` prefix. That title is the author's, so it is still
checked, without the prefix.

The same goes for the subjects `git revert` writes: `Revert "<subject>"`, and
`Reapply "<subject>"` when the commit reverted is itself a revert. GitHub's
and GitLab's revert buttons write the same `Revert "` subject. Whether reverts
are allowed at all is [CC007](#cc007)'s call. A revert written by hand takes
the `revert` type, which is in the default list: `revert: drop the cache`.

Dependabot and Renovate do not write Conventional Commits subjects unless told
to: Dependabot's `Bump lodash from 4.17.20 to 4.17.21` fails this rule. The
length rules skip these bots, but this one does not, because an author name is
easy to fake. Have the bot write the type instead. For Dependabot, in each
`updates` entry of `.github/dependabot.yml`:

```yaml
commit-message:
  prefix: "chore"
  include: "scope"
```

Its subjects then read `chore(deps): bump lodash from 4.17.20 to 4.17.21`. For
Renovate, in `renovate.json`:

```json
{
  "extends": [":semanticCommits"]
}
```

Its subjects then start with `chore(deps): `, or `fix(deps): ` for a production
dependency. A `commitMessagePrefix` in the same config wins over this preset,
so remove it. Whichever bot, if you narrowed `allow_commit_types`, keep `chore`
and `fix` in it.

**Why is this bad?**

A free-form subject can only be read by a human. A structured one can be read by
tooling: release-drafting can group changes by type, semantic versioning can
infer whether a release is a patch, minor, or major, and `git log` becomes
filterable by area of the codebase. Once a fraction of the history is
unstructured, every consumer of that history needs a fallback path.

**Example**

```text
updated the parser
```

Use instead:

```text
fix(parser): handle empty input
```

**Options**

* `commit.conventional_commits` — set to `false` to disable this rule.
* `commit.allow_commit_types` — the accepted `<type>` values.
* `commit.message_pattern` — a custom regex that replaces the generated
  Conventional Commits pattern entirely, for formats such as JIRA smart commits
  (`"^PROJ-\\d+: .+"`).

### subject-capitalized (CC002) { #cc002 }

**What it does**

Checks that the description in the subject line starts with a capital letter.

The description is what follows a `<type>(<scope>)!:` prefix, and the prefix
is skipped only when Conventional Commits is on and the type is one of
`allow_commit_types`. Otherwise the subject is read from its first word, so
`Added: support for X` is judged on `Added`.

**Why is this bad?**

Nothing is inherently wrong with either casing — but mixing them is. A history
where half the subjects read `fix: handle empty input` and the other half read
`fix: Handle empty input` looks careless in `git log --oneline`, and gives
reviewers a pointless thing to comment on. This rule picks the capitalized
convention and enforces it.

Leave it off if your project deliberately uses lowercase descriptions, which is
the more common convention among projects that follow Conventional Commits.

**Example**

```text
fix: handle empty input
```

Use instead:

```text
fix: Handle empty input
```

**Options**

* `commit.subject_capitalized` — set to `true` to enable this rule.

Merge subjects and the `fixup!`, `squash!` and `amend!` subjects git writes are
not judged: git writes them in lower case, and `--autosquash` would not find a
`Fixup!` commit.

### subject-imperative (CC003) { #cc003 }

**What it does**

Checks that the first word of the description is in the imperative mood —
`fix`, not `fixed`, `fixes`, or `fixing`.

The description is what follows a `<type>(<scope>)!:` prefix, and the prefix
is skipped only when Conventional Commits is on and the type is one of
`allow_commit_types`. Otherwise the subject is read from its first word, so
`Added: support for X` is judged on `Added`.

**Why is this bad?**

This is Git's own convention: a subject should complete the sentence *"If
applied, this commit will ___"*. `If applied, this commit will fixed a crash`
does not read as English. Beyond grammar, the imperative form is the shortest of
the three, which matters on a line that tooling truncates around 50 characters.

**Example**

```text
fix: fixed a crash when the config file is empty
```

Use instead:

```text
fix: handle an empty config file
```

**What it does not do**

The rule reads the *form* of the first word, not a vocabulary, so it does not
need to recognise your verb. Anything that is not a past tense, a gerund or a
third-person singular is accepted — including verbs no word list contains, and
subjects that lead with a noun (`fix: parser improvements`), which have no mood
to get wrong.

The trade is that a word's form does not always tell you how it is being used.
`fix: spelling in the docs` is reported: `spelling` is a noun there, but it
wears the `-ing` of a gerund, and a rule that reads the ending cannot tell the
two apart.

**Options**

* `commit.subject_imperative` — set to `true` to enable this rule.

Merge subjects and the `fixup!`, `squash!` and `amend!` subjects git writes are
not judged.

### subject-max-length (CC004) { #cc004 }

**What it does**

Checks that the subject line is at most a configured number of characters.

**Why is this bad?**

Long subjects get truncated by the tools that display them —
`git log --oneline`, `git shortlog`, GitHub's commit list, and most Git
GUIs all cut off somewhere between 50 and 72 columns. A subject that carries its
meaning past that point loses it exactly where people skim. Detail belongs in
the body, which nothing truncates.

**Example**

```text
fix: handle an empty config file and also fix the unrelated crash in the branch parser that happens on Windows
```

Use instead:

```text
fix: handle an empty config file

Also fixes the branch parser crash on Windows, which shared the
same root cause.
```

**Options**

* `commit.subject_max_length` — the limit, in characters. Defaults to `80`.
  `50` and `72` are the other conventional choices. `0` turns the rule off.

**Not counted**

* The ` (#123)` GitHub adds to the end of a squash-merged subject. Those
  characters are GitHub's, not the author's, so a pull request title that
  fits still fits after the merge. A failure says what was left out:
  `Subject is 86 characters, not counting "(#1698)"; it must be at most 80 characters`.
* Commits by `dependabot[bot]` and `renovate[bot]` skip this rule and CC005.
  Those bots build the subject from the package name and versions, which the
  author cannot shorten. Their other checks still run.
* The `Revert "..."` and `Reapply "..."` subjects `git revert` writes, which
  add nine characters to a subject that already fit. CC005 skips them too.
* The `fixup!`, `squash!` and `amend!` subjects `git commit --fixup` and
  `--squash` write, which add seven or eight characters to a subject that
  already fit. CC005 skips them too, and [CC009](#cc009) decides whether they
  are allowed.

### subject-min-length (CC005) { #cc005 }

**What it does**

Checks that the subject line is at least a configured number of characters.

**Why is this bad?**

Subjects like `fix`, `wip`, or `.` describe nothing. They are invisible in
a blame view and useless in a bisect session, and they are almost always the
result of a hurried commit rather than a deliberate one.

**Example**

```text
fix
```

Use instead:

```text
fix: reject config files with a null inherit_from
```

**Options**

* `commit.subject_min_length` — the minimum, in characters. Defaults to `5`.
  `0` turns the rule off.

The squash-merge ` (#123)`, the two dependency bots and the subjects
`git revert`, `git commit --fixup` and `--squash` write are treated as for
[CC004](#cc004).

### allow-merge-commits (CC006) { #cc006 }

**What it does**

Rejects merge commits — the `Merge branch '...'` commits that `git pull`
creates.

A commit with more than one parent is a merge whatever its message says, so a
merge whose message was reworded, for example to `feat: bring in the parser`,
is rejected too. In the `commit-msg` hook the commit does not exist yet, so a
merge under way (`git merge`, or `git commit` after resolving a conflict) is
recognised by git's `MERGE_HEAD`. A message piped on stdin names no commit, so
only its subject is checked.

**Why is this bad?**

Merge commits created by `git pull` carry no information: they record that
someone synced, not that anything was decided. On a busy repository they can
outnumber real commits, which makes `git log` unreadable, adds branches for
`git bisect` to walk, and breaks the assumption behind
`git log --first-parent`. Projects that want a linear history rebase instead.

**Example**

```bash
git pull
```

Use instead:

```bash
git pull --rebase

# or make it the default
git config --global pull.rebase true
```

**Options**

* `commit.allow_merge_commits` — set to `false` to enable this rule.

### allow-revert-commits (CC007) { #cc007 }

**What it does**

Rejects the `Revert "..."` commits that `git revert` generates, and the
`Reapply "..."` it writes when the commit reverted is itself a revert.

**Why is this bad?**

A generated revert subject describes the mechanics of the change and nothing
about the reason for it. Six months later, `Revert "feat: add caching layer"`
answers "what happened" but not the only question that matters: why the feature
was backed out, and whether it is safe to try again.

**Example**

```text
Revert "feat: add caching layer"
```

Use instead:

```text
fix: remove the caching layer

The cache served stale permissions after a role change (#412).
Reverts 4a1c9f2; re-land once invalidation is keyed on role version.
```

**Options**

* `commit.allow_revert_commits` — set to `false` to enable this rule.

### allow-empty-commits (CC008) { #cc008 }

**What it does**

Rejects commits with an empty message.

**Why is this bad?**

A commit with no subject cannot be searched for, summarised, or reviewed, and
once it is pushed, adding a message means rewriting history.

**Options**

* `commit.allow_empty_commits` — set to `false` to enable this rule.

### allow-fixup-commits (CC009) { #cc009 }

**What it does**

Rejects `fixup!`, `squash!` and `amend!` commits, the ones `git commit
--fixup`, `--squash` and `--fixup=amend:` write.

**Why is this bad?**

These commits exist to be consumed by `git rebase --autosquash` before a
branch is merged. One that survives to the target branch means the autosquash
was forgotten — leaving behind a commit that, by construction, does not stand on
its own.

**Example**

```text
fixup! feat: add the caching layer
```

Use instead:

```bash
git rebase -i --autosquash main
```

**Options**

* `commit.allow_fixup_commits` — set to `false` to enable this rule.

### allow-wip-commits (CC010) { #cc010 }

**What it does**

Rejects work-in-progress commits — subjects beginning with the word `WIP` or
with `[WIP]`, in any case and whatever follows. Words that merely start with
the letters, such as `wipe`, pass, and so does a body that mentions WIP.

**Why is this bad?**

A WIP commit is an explicit statement that the change is not finished. That is
useful on a local branch and wrong on a shared one, where every commit is
something another developer may bisect through or build on.

**Example**

```text
WIP: caching
```

Use instead:

```bash
# keep the work, drop the marker
git commit --amend -m "feat: add a caching layer for role lookups"
```

**Options**

* `commit.allow_wip_commits` — set to `false` to enable this rule.

### require-body (CC011) { #cc011 }

**What it does**

Requires a non-empty body after the subject line. A closing block of
trailers is not a body, so a subject followed only by the `Signed-off-by:`
line that `git commit -s` adds still fails. A line counts as a trailer when
its key has a hyphen, as in `Co-authored-by:` or `Change-Id:`, or is one of
`Fixes`, `Closes`, `Resolves`, `Refs`, `Link`, `Cc` and `Bug`. Any other
one-word key, such as `Note:`, is read as body text.

A message file is judged as the message git will store: comment lines, and
everything from the `git commit -v` scissors line on, do not count. So a
subject-only commit written in the editor fails, although git's comment block
follows the subject when the hook runs.

**Why is this bad?**

The subject says *what* changed; the diff already says that too. The body says
*why* — the constraint, the bug report, the rejected alternative. That reasoning
is the one thing that cannot be recovered from the code later, and it is exactly
what the next person to touch the change needs.

**Example**

```text
fix: cap the retry backoff at 30s
```

Use instead:

```text
fix: cap the retry backoff at 30s

The unbounded exponential backoff reached 45 minutes during the
incident on 2026-05-11, long after the upstream had recovered.
```

**Options**

* `commit.require_body` — set to `true` to enable this rule.

### require-signed-off-by (CC012) { #cc012 }

**What it does**

Requires a `Signed-off-by:` trailer in the commit message: a line of its own
that names a person and an `<address>`, as `git commit --signoff` writes it.
The same text inside the subject or a sentence of the body does not count.

**Why is this bad?**

Projects that use the
[Developer Certificate of Origin](https://developercertificate.org/) — the
Linux kernel, and much of the
CNCF — treat that trailer as the contributor's statement that they have the
right to submit the code. A commit without it cannot be merged, so catching it
locally saves a round trip through CI.

**Example**

```bash
git commit -m "fix: handle an empty config file"
```

Use instead:

```bash
git commit --signoff -m "fix: handle an empty config file"

# or fix the commit you already made
git commit --amend --signoff
```

**Options**

* `commit.require_signed_off_by` — set to `true` to enable this rule.

### ai-attribution (CC013) { #cc013 }

**What it does**

Rejects a commit whose message carries any AI attribution:

* a co-author or sign-off line naming a known tool: Claude Code, Copilot,
  Codex, Gemini, Cursor, Devin, Aider, Windsurf, Tabby, Amp, OpenHands,
  Factory Droid, Jules, Continue, Mistral Vibe, Qwen Code, Warp or Crush;
* a disclosure trailer such as `Assisted-by:` or `Generated-by:`;
* a credit trailer such as `Reviewed-by:` or `Suggested-by:` naming one of
  those tools;
* a tool's own mark: `🤖 Generated with Claude Code` (with or without the
  emoji), Amp's `Amp-Thread-ID:`, the Copilot coding agent's
  `Agent-Logs-Url:`, Cursor's `Made-with: Cursor`;
* an agent run link on its own line: a Claude Code session, Codex task, Devin
  session, Jules task or Cursor agent link ([CC019](#cc019) rejects these
  links alone, under any policy);
* a generic AI model name.

Copilot is also recognised by its `N+Copilot@users.noreply.github.com`
address, so the coding agent's `copilot-swe-agent[bot]` co-author line counts
under any display name.

**Why is this bad?**

Some projects want their history to carry no AI attribution at all — the
[Kubernetes contributor guide](https://www.kubernetes.dev/docs/guide/pull-requests/)
takes that position, asking for disclosure in the pull request instead. This
rule exists for projects that have made that decision and want it enforced
mechanically rather than relitigated in every review.

**Example**

```text
✖ CC013 ai-attribution failed: Claude Code
  AI attribution is forbidden in this project — detected: Claude Code
  Suggest: This project does not accept AI attribution in commit messages. Remove the AI trailer lines and re-commit.
```

When the line is a disclosure such as `Assisted-by:`, the suggestion also says
where to disclose AI use instead:

```text
✖ CC013 ai-attribution failed: Claude Code
  AI attribution is forbidden in this project — detected: Claude Code
  Suggest: Remove the AI lines and re-commit; disclose AI use where the contributing guide says, e.g. the PR description.
```

**Options**

* `commit.ai_attribution` — `"forbid"` enables this rule. `"ignore"` (the
  default) disables it; `"disclose"` and `"require"` replace it with
  [CC014](#cc014)–[CC016](#cc016).

### ai-disclosure (CC014) { #cc014 }

**What it does**

Under `ai_attribution = "disclose"`, requires that a commit showing signs of
AI assistance discloses it with one of the project's trailers — by default
`Assisted-by:` or `Generated-by:`. A vendor's co-author line, an AI sign-off,
a `🤖 Generated with` mark, or a disclosure written with some other trailer
all count as signs; none of them counts as the disclosure.

A trailer that is there but says nothing — no value, or a value that does not
match `ai_disclosure_pattern` — fails too.

Under `ai_attribution = "require"` every commit has to answer, with or without
signs of AI: `Assisted-by: <tool>`, or `Assisted-by: none` when no AI tool
helped. Merge, revert and fixup commits are not asked. `Assisted-by: none` on
a commit that does show AI assistance fails.

**Why is this bad?**

A project that allows AI assistance and asks for it to be disclosed has an
honour-system rule until something checks it.
[Fedora](https://docs.fedoraproject.org/en-US/council/policy/ai-policy/) and
FluxCD ask for `Assisted-by:`, as the
[Linux kernel](https://docs.kernel.org/process/coding-assistants.html) did
until its maintainers decided in October 2026 to drop the tag; the
[Apache Software Foundation](https://www.apache.org/legal/generative-tooling.html)
recommends `Generated-by:`. The tools, meanwhile, stamp their own format on
the way out, so a contributor following the policy and one ignoring it produce
commits that look much the same.

**Example**

```text
✖ CC014 ai-disclosure failed: Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
  AI assistance is not disclosed with Assisted-by or Generated-by — detected: Claude Code
  Suggest: Disclose the tool with "Assisted-by: Claude Opus 5"
```

The suggestion keeps the name the tool gave itself, and `--format json`
carries the whole corrected message in `fix`.

Under `"require"`, a commit that says nothing:

```text
✖ CC014 ai-disclosure failed: fix: handle empty input
  No AI disclosure: every commit must say whether an AI tool helped, with Assisted-by or Generated-by
  Suggest: Add "Assisted-by: <tool>", or "Assisted-by: none" when no AI tool helped (set by ai_attribution = "require" in the [commit] config)
```

**Options**

* `commit.ai_attribution` — set to `"disclose"` to enable this rule, or to
  `"require"` to ask every commit for a disclosure. Under `"require"`, add
  Dependabot and Renovate to `commit.ignore_authors`, since their commits
  carry no disclosure.
* `commit.ai_disclosure_trailers` — the trailers that count as a disclosure.
  The first one is what a correction is written with.
* `commit.ai_disclosure_pattern` — a regex the disclosure's value must match,
  for a project that wants a particular format.

### ai-co-author (CC015) { #cc015 }

**What it does**

Under `ai_attribution = "disclose"` or `"require"`, rejects a commit that credits an AI tool
as a person: a `Co-authored-by:` or `Co-developed-by:` trailer naming a
recognised tool.

**Why is this bad?**

A co-author line is a claim about who wrote the change, and it travels: GitHub
counts co-authors as contributors, and a squash merge carries the line into
the default branch. Projects that welcome AI assistance still commonly draw
the line here — [pip](https://github.com/pypa/pip/blob/main/AI_POLICY.md),
`attrs` and Requests all say no AI in `Co-authored-by:` — because disclosure
and authorship are different claims.

**Example**

```text
✖ CC015 ai-co-author failed: Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
  An AI tool is credited as a co-author: Claude Code
  Suggest: Use "Assisted-by: Claude Opus 5" in place of the co-author line
```

**Options**

* `commit.ai_attribution` — set to `"disclose"` or `"require"` to enable this rule.
* `commit.ai_disclosure_trailers` — listing `Co-authored-by` here says the
  project accepts the tool as a co-author, and this rule then passes.

### ai-signoff (CC016) { #cc016 }

**What it does**

Under `ai_attribution = "disclose"` or `"require"`, rejects a commit whose `Signed-off-by:`
trailer names an AI tool.

**Why is this bad?**

A sign-off is a legal certification — the
[Developer Certificate of Origin](https://developercertificate.org/) — and
only a person can make it. The Linux kernel's guidance says so outright: AI
agents must not add `Signed-off-by` tags, because they cannot certify the
DCO. No trailer list may name `Signed-off-by`, so this rule cannot be turned
off by accepting it as a disclosure.

**Example**

```text
✖ CC016 ai-signoff failed: Signed-off-by: Claude <noreply@anthropic.com>
  An AI tool signed off the commit: Claude Code
  Suggest: Use "Assisted-by: Claude" in place of the AI sign-off, then sign off yourself (git commit --signoff)
```

**Options**

* `commit.ai_attribution` — set to `"disclose"` or `"require"` to enable this rule.

### ai-author (CC017) { #cc017 }

**What it does**

Under `ai_attribution = "forbid"`, `"disclose"` or `"require"`, rejects a commit
whose author is an AI tool: `claude[bot]`, `copilot-swe-agent[bot]`,
`google-labs-jules[bot]`, `devin-ai-integration[bot]`, OpenHands, a name
ending in `(aider)`, or any name at a tool's own address such as
`noreply@anthropic.com`. The author is read the same way as a
`Co-authored-by:` line, so the two never disagree about who is a tool.

An existing commit is judged by the author it records. A message piped in,
or one the `commit-msg` hook checks before the commit exists, is judged by
the author git would record: `GIT_AUTHOR_NAME` and `GIT_AUTHOR_EMAIL` when
set, then `author.name` and `author.email`, then `user.name` and
`user.email`. The GitHub Action passes each pull request commit's own author
this way.

**Why is this bad?**

The message rules read only the message. Several agents commit under their
own identity and add no trailer at all, or credit the person as the
co-author, so a commit made entirely by a tool can carry a clean message.
Putting the tool in the author's place is the strongest attribution there
is, and it is what GitHub shows as the contributor.

**Example**

```text
✖ CC017 ai-author failed: google-labs-jules[bot] <161369871+google-labs-jules[bot]@users.noreply.github.com>
  An AI tool is the commit author: Jules
  Suggest: Author the commit yourself: git commit --amend --reset-author
```

The commit fails even with a human `Co-authored-by:` line. When the message
is checked before the commit exists, there is nothing to amend yet, so the
suggestion is to set `user.name` and `user.email` to your own and to unset
`author.name`, `author.email`, `GIT_AUTHOR_NAME` and `GIT_AUTHOR_EMAIL` if a
tool set them. All four outrank `user.name` and `user.email`.

**Letting a tool commit as itself**

GitHub Copilot's cloud agent commits under its own name. To accept its
commits and keep every other rule on them, name the tool:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
allow_ai_authors = ["Copilot"]
```

The author already says which tool wrote the commit, so CC014 asks for no
trailer. Another tool's co-author line still fails, and so does a sign-off by
any tool. `"forbid"` does not read this setting, and neither does a version
before 2.29.0.

**Options**

* `commit.ai_attribution` — set to `"forbid"`, `"disclose"` or `"require"` to
  enable this rule.
* `commit.allow_ai_authors` — AI tools that may author commits under
  `"disclose"` and `"require"`.
* `commit.ignore_authors` — authors listed here skip every commit rule, for a
  bot you trust to commit on its own.
* Top-level `warn = ["ai_author"]` reports the rule without failing the run.

### body-max-line-length (CC018) { #cc018 }

**What it does**

Checks that no line of the commit body is longer than a configured number of
characters. The subject is CC004's to measure, so it is not counted here.

**Why is this bad?**

git does not wrap a message. `git log`, `git show` and the patches that
`git format-patch` writes print each line as it was typed, so an unwrapped
paragraph runs off the side of a terminal or wraps mid-word. 72 columns
leaves room for the four spaces `git log` indents the body by inside an
80-column terminal.

**Example**

```text
fix: retry the upload when the token expires

The upload used to fail for good when the token expired halfway through a long transfer, so users had to start again.
```

Use instead:

```text
fix: retry the upload when the token expires

The upload used to fail for good when the token expired halfway
through a long transfer, so users had to start again.
```

**Options**

* `commit.body_max_line_length` — the limit, in characters. `72` is the usual
  choice. Defaults to `0`, which turns the rule off. A Chinese, Japanese or
  Korean character counts as one character, though a terminal shows it two
  columns wide.

**Not counted**

* A line with a URL, and a line that is one word with no space, such as a
  long path or a hash. Wrapping them breaks them. A line of Chinese, Japanese
  or Korean has no spaces either, but it is prose, so it is counted.
* The trailer block at the end of the message, read the same way as for
  CC011: a `Co-authored-by:` line is as long as the name and address in it.
* A merge commit whose subject a merge tool wrote (`Merge branch '...'`,
  `Merge pull request #...`), since the tool wrote its body too. A merge with
  a subject of your own is checked. Also commits by `dependabot[bot]` and
  `renovate[bot]`, which copy release notes into the body.

### allow-ai-session-links (CC019) { #cc019 }

**What it does**

With `allow_ai_session_links = false`, rejects a commit message that links to
an AI tool's session: Claude Code's `Claude-Session:` trailer and session
links, the Copilot coding agent's `Agent-Logs-Url:`, Amp's `Amp-Thread-ID:`
and thread links, and the task, agent or session links of Codex, Cursor, Devin
and Jules. A link inside a sentence counts too.

It is a switch of its own, whatever `ai_attribution` says, so a project can
ask for an `Assisted-by:` disclosure and still keep these links out. It reads
pull request titles and descriptions as well as commits. It needs Commit
Check 2.30.0.

**Why is this bad?**

A session link usually opens only for the person who ran the session. For
everyone else who reads the history it is a dead link.

**Example**

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
allow_ai_session_links = false
```

```text
fix: close the file

Assisted-by: Claude Code
Claude-Session: https://claude.ai/code/session_01AbCdEf
```

```text
✖ CC019 allow-ai-session-links failed: Claude Code
  Links to AI sessions are not allowed — detected: Claude Code
  Suggest: Remove the AI session link and re-commit
```

The report names the tool and does not repeat the link.
[`--fix`](example.md#fixing-a-message-in-place) removes a line that is only
the link. A sentence with a link in it is left for the author to reword.

**Options**

* `commit.allow_ai_session_links` — set to `false` to enable this rule.
* `commit.allow_ai_authors` does not exempt a tool from it.
  `commit.ignore_authors` skips it for the commits an ignored author makes.

## Author rules

### author-name (CC101) { #cc101 }

**What it does**

Checks the author's name against a pattern. The built-in pattern
accepts letters (including accented Latin characters), spaces, and
`, . ' -`, and always allows `[bot]` accounts.

**Why is this bad?**

When `user.name` is unset, Git falls back to the machine's account name.
Histories built in CI containers and on fresh VMs fill up with commits by
machine accounts — authorship that cannot be traced back to a person, which
matters for both code archaeology and compliance.

**Example**

```bash
git config user.name 12
```

Use instead:

```bash
git config --global user.name "Your Name"
```

**Options**

* `commit.author_name_pattern` — a custom regex replacing the built-in
  pattern. For example, `"^.+ .+$"` to require a full name.

!!! note

    The built-in pattern accepts a name that starts with a letter and goes on
    with letters, digits, `_`, spaces and `, . ' -`, so account names such as
    `root`, `ubuntu` or `ec2-user` still pass it; a name that starts with a
    digit or holds other symbols (`@`, `/`, ...) is rejected. Set
    `author_name_pattern` if you need something stricter.

### author-email (CC102) { #cc102 }

**What it does**

Checks the author's email against a pattern. The built-in pattern asks for an
`@` with something on either side, at a domain that can exist. From 2.30.0 it
rejects the placeholder addresses a tool or a copied command leaves behind:
`example.com`, `example.net`, `example.org`, `.example`, `.invalid`, `.test`
and `localhost`, with their subdomains. RFC 2606 and RFC 6761 reserve these
names, so nobody owns a mailbox there. The address git makes up from a
machine's name, such as `jane@MacBook.local`, is still accepted.

From 2.31.0 a commit recorded with no email at all, as
`git commit --author="Jo Doe <>"` leaves it, fails too. Earlier versions
passed it without looking at the pattern.

**Why is this bad?**

An address with no `@`, or one at a domain nobody can own, breaks the link
between a commit and its author: forges cannot attribute the commit to an
account, and mailmap-based tooling cannot merge identities. Coding agents and
sandboxes often commit with such a placeholder, and after the merge the author
is hard to correct.

The built-in pattern is a sanity check, not a policy. Replace it to require
contributions to come from a company address.

**Example**

```text
✖ CC102 author-email failed: codex@example.com
  The author's email seems invalid
  Suggest: Set your own address with git config user.email
```

Use instead:

```bash
git config --global user.email you@your-company.com
```

**Options**

* `commit.author_email_pattern` — the regex to match against, replacing the
  built-in pattern. Set something like `"^.+@your-company\\.com$"` to require
  a company domain, or `"^.+@.+$"` to accept placeholder addresses again, as
  versions before 2.30.0 did.

To reject an address instead of requiring one, use a negative lookahead. This
refuses GitHub's no-reply addresses (`jane@users.noreply.github.com` and
`12345+jane@users.noreply.github.com`), which cannot receive mail and can
lose their link to the author's account after a GitHub username change:

```toml title="cchk.toml"
[commit]
author_email_pattern = '(?i)^(?!.*@users\.noreply\.github\.com$).+@.+$'
```

A custom pattern replaces the built-in one, so this one accepts
`root@localhost` again. Add the names to the lookahead to keep them out.

## Branch rules

### branch (CC201) { #cc201 }

**What it does**

Checks that the current branch name follows the
[Conventional Branch](https://conventionalbranch.org/) specification:
`<type>/<description>`.

`main`, `master`, `develop`, `HEAD`, `PR-*`, and the `gh-readonly-queue/*`
branches GitHub's merge queue creates are always accepted. So are the branches
release bots open their pull requests from: release-please's
`release-please--branches--*`, Changesets' `changeset-release/*`, pre-commit.ci's
`pre-commit-ci-update-config` and create-pull-request's `create-pull-request/*`.

By default only the type is checked, and any description after the `/` is
accepted. With `require_description_grammar` the description has to follow
the specification's grammar too: lowercase letters and digits, words joined
by single hyphens, dots only inside a word, as in `release/v1.2.0`.

**Why is this bad?**

A predictable prefix is something automation can act on: CI can skip expensive
jobs for `docs/` branches, deployment workflows can key off `release/`, and
branch protection rules can be written per type. It also makes a list of a
hundred open branches scannable, which an unstructured list never is.

**Example**

```text
my-fix
johns-branch-2
```

Use instead:

```text
fix/empty-config-crash
feature/role-caching
```

**Options**

* `branch.conventional_branch` — set to `false` to disable this rule.
* `branch.allow_branch_types` — the accepted `<type>` values. The default is
  a superset of the specification: the spec's types (`feature`, `bugfix`,
  `hotfix`, `release`, `chore`, their aliases `feat` and `fix`, and the AI
  agent prefixes `ai`, `claude`, `codex`, `copilot` and `cursor`), plus the
  other Conventional Commit types, `agents` (the prefix VS Code's Agents
  window uses) and the bot prefixes `dependabot` and `renovate`. Set it
  explicitly for strict spec-only validation.
* `branch.require_description_grammar` — set to `true` to hold the
  description to the specification's grammar, so `feature/Add_Login`,
  `feature/new--login` and `feature/a/b` are rejected. Off by default,
  because bot branches such as `dependabot/npm_and_yarn/lodash-4.17.21` do
  not follow it.
* `branch.allow_branch_names` — additional standalone names to accept, such as
  `["staging", "production"]`.
* `branch.ignore_authors` — bypass the check for specific authors.

To check branches exactly as the specification does, set the spec's types and
the description grammar. Its trunk branches, `main`, `master` and `develop`,
are accepted already:

```toml title="cchk.toml"
[branch]
conventional_branch = true
allow_branch_types = ["feature", "feat", "bugfix", "fix", "hotfix", "release", "chore", "ai", "claude", "codex", "copilot", "cursor"]
require_description_grammar = true
```

With that, `commit-check --branch` agrees with every case of the
specification's [conformance suite](https://github.com/conventional-branch/conventional-branch/blob/main/tests/fixtures.json)
that git can create as a branch.

### merge-base (CC202) { #cc202 }

**What it does**

Checks that the current branch is rebased onto a target branch.

When the target matches no branch, neither locally nor under `origin/`, the
check is a **skip**, not a pass, and the JSON `reason` says
`rebase target 'main' not found`. A shallow CI clone without the target branch
is the usual cause; fetch the branch before the check.

**Why is this bad?**

A branch that has fallen behind is tested against code that no longer exists on
the target. CI passing on it says little about whether it will pass after
merging, and the failures it hides — a renamed function, a changed migration —
surface on the target branch instead of the pull request.

**Example**

```bash
# branch was cut from main three weeks ago
git push
```

Use instead:

```bash
git fetch origin
git rebase origin/main
git push --force-with-lease
```

**Options**

* `branch.require_rebase_target` — the target branch, for example `"main"`.
  Unset by default, meaning no rebase requirement.

## Push and file rules

### no-force-push (CC301) { #cc301 }

**What it does**

Blocks force pushes. Run it as a `pre-push` hook, where it reads the push
details from stdin, or with `--no-force-push`, where it compares the current
branch against its upstream.

**Why is this bad?**

A force push to a shared branch rewrites history that other people have already
based work on. Their next pull produces conflicts against commits that no longer
exist, and any commit pushed between their fetch and the force push is silently
dropped. On a personal branch this is a routine part of rebasing; on a shared
one it is a data-loss event.

**Example**

```bash
git push --force
```

Use instead:

```bash
# on a shared branch, add a commit rather than rewriting
git revert <sha>

# on your own branch, at least refuse to clobber someone else's work
git push --force-with-lease
```

**Options**

* `push.allow_force_push` — set to `false` to enable this rule.

### file-size (CC302) { #cc302 }

**What it does**

Rejects a commit that adds or updates a file larger than `files.max_size`. The
size read is the one recorded in the commit, not whatever the working tree
holds now, so the verdict is the same wherever the check runs.

**Why is this bad?**

Git stores every version of a file forever. A large binary committed once stays
in the pack for the life of the repository, and every clone downloads it —
including the clones of people who will never open it. Removing the file later
does not shrink history; only a rewrite does, and by then everyone has already
pulled it. Large assets belong in Git LFS or an artifact store.

**Example**

```toml title="cchk.toml"
[files]
max_size = "5MB"
```

**Options**

* `files.max_size` — largest a committed file may be, in bytes or with a
  `KB`/`MB`/`GB` suffix. Empty (the default) disables this rule.

### file-pattern (CC303) { #cc303 }

**What it does**

Rejects a commit that touches a path matching any `files.prohibited_patterns`
entry. Patterns are fnmatch globs, matched against the full path *and* against
the file name alone, so a bare `*.pem` catches the file at any depth. Matching
is case-sensitive on every platform, like git pathspecs.

**Why is this bad?**

Some files are never meant to be in a repository: private keys, `.env` files,
credential dumps, build output. A path rule is the cheapest possible guard —
it costs one glob comparison and needs no knowledge of what is inside the file.
This organization once shipped a GitHub App private key as a committed `.pem`;
one line of configuration would have stopped that commit.

A path rule is not secret scanning. It cannot see a token pasted into a `.txt`
file, and it happily allows an empty `secrets.pem`. Pair it with a content
scanner such as [gitleaks](https://github.com/gitleaks/gitleaks) — each catches
what the other cannot.

**Example**

```toml title="cchk.toml"
[files]
prohibited_patterns = ["*.pem", "*.key", ".env", "id_rsa*"]
```

**Options**

* `files.prohibited_patterns` — fnmatch patterns a committed path may not
  match. Empty (the default) disables this rule.

### path-length (CC304) { #cc304 }

**What it does**

Rejects a commit whose file paths exceed `files.max_path_length` characters.

**Why is this bad?**

Path length limits are a portability problem, not a style preference. Windows
caps a path at 260 characters unless long paths are explicitly enabled, so a
deeply nested file added on Linux can make the repository impossible to check
out on a teammate's machine — and the failure surfaces at clone time, far from
the commit that caused it.

**Example**

```toml title="cchk.toml"
[files]
max_path_length = 250
```

**Options**

* `files.max_path_length` — longest a committed file path may be, in
  characters. `0` (the default) disables this rule.

## Tag rules

### tag (CC401) { #cc401 }

**What it does**

Checks the names of the tags pointing at the commit under test against
`tag.regex`. The default is the
[official SemVer pattern](https://semver.org/#is-there-a-suggested-regular-expression-regex-to-check-a-semver-string)
with an optional leading `v`, so `v1.2.3` and `1.2.3` both pass while `v1.2`
and `release-1.2.3` do not.

A commit with no tag is a **skip**, not a failure: the rule governs how tags
are named, and the absence of one is not a naming violation.

As a `pre-push` hook it checks the tags the push creates, under the name the
remote will give them: `git push origin v1.0.0:refs/tags/release-1` is checked
as `release-1`. Deleting a tag is not checked.

**Why is this bad?**

Tags are the public interface of a release. Package managers, changelog
generators, and `pre-commit`'s own `rev:` all resolve a version string to a
tag, and every one of them assumes a shape. A single `release-2.0` among a
history of `v1.x.y` tags breaks version sorting silently — the tag still
exists, it just stops being found.

**Example**

```bash
git tag v1.2                  # not SemVer: no patch version
git tag release-1.2.3         # not SemVer: prefixed
```

Use instead:

```bash
git tag v1.2.3
git tag v1.2.3-rc.1
```

**Options**

* `tag.regex` — the pattern a tag name must match. An empty value disables the
  pattern match.

## Pull request rules

### ai-declaration (CC501) { #cc501 }

**What it does**

Checks that a pull request description answers the AI question its template
asks, often under an "AI disclosure" heading: exactly one of the boxes listed in
`pull_request.ai_declaration_checkboxes` is ticked. It runs only under `--pr-body`
or `--ai-attribution-only`, the modes that read a pull request description, and
only when that option is set.

A box is a task-list item (`- [ ]`, `* [x]`, `1. [X]`) whose text starts with
one of the options, compared without case, emphasis or extra spaces, on whole
words. `- [ ] **No AI tools were used** in preparing this PR.` is a box for
the option `No AI tools were used`. Boxes inside HTML comments or code blocks
are not read, so the template's own instructions never count as an answer.
When two options both fit a box, the longer one wins.

The rule fails when:

* no box is ticked,
* more than one option is ticked, or
* the description has no box at all, as when the template was deleted.

Authors in `commit.ignore_authors` are skipped, so a bot's pull request does
not need the declaration.

**Why is this bad?**

A project that asks contributors to declare AI use can only rely on the answer
if it is there. An unticked box reads the same as "I did not look", and a
deleted template the same as a missing answer. Projects that ask the question
end up checking the description in CI, each with its own script.

**Example**

```toml title="cchk.toml"
[pull_request]
ai_declaration_checkboxes = ["No AI tools were used", "If AI tools were used"]
```

```markdown
#### AI Assistance Disclosure (REQUIRED)
- [ ] **No AI tools were used** in preparing this PR.
- [ ] **If AI tools were used**, I have disclosed which ones.
```

```console
$ gh pr view 42 --json body -q .body | commit-check --ai-attribution-only
✖ Rejected by Commit Check · 1 check failed

✖ CC501 ai-declaration failed: - [ ] **No AI tools were used** in preparing this PR. (+1 more line)
  No AI declaration box is ticked
  Suggest: Tick the box that applies: "No AI tools were used" or "If AI tools were used"
  Docs:    https://commit-check.com/rules/#cc501
```

Use instead:

```markdown
- [x] **No AI tools were used** in preparing this PR.
- [ ] **If AI tools were used**, I have disclosed which ones.
```

**Options**

* `pull_request.ai_declaration_checkboxes` — the text each box starts with, one
  string per box. Unset (the default) turns the rule off. The
  [Action](guides/github-actions.md) runs it with `pr-body-ai-attribution: true`
  and the [GitHub App](guides/github-app.md) with
  `[pull_request] body_ai_attribution = true`.

### issue-reference (CC502) { #cc502 }

**What it does**

Checks that a pull request description names the issue it is for. It runs
under `--pr-body` when `pull_request.require_issue_reference` is `true`.

By default any of these counts:

* `#123`, `GH-123` or `owner/repo#123`
* a link to an issue on GitHub, a GitLab issue or work item, or a Bitbucket
  Cloud issue
* a link to a Jira ticket (`.../browse/PROJ-123`)

It reads only the text: `#123` passes whether or not issue 123 exists. A
reference inside an HTML comment, a code block or a code span does not count,
so the `Fixes #123` a template shows as an example is not an answer.

Authors in `commit.ignore_authors` are skipped, so a bot's pull request does
not need an issue.

**Why is this bad?**

A pull request with no issue has had no discussion before the code was
written. Many projects ask contributors to open an issue first, and with
coding agents opening pull requests in bulk, a link to an agreed issue is the
cheapest sign that someone asked for the change. Projects check it today with
scripts of their own.

**Example**

```toml title="cchk.toml"
[pull_request]
require_issue_reference = true
```

```console
$ gh pr view 42 --json body -q .body | commit-check --pr-body
✖ Rejected by Commit Check · 1 check failed

✖ CC502 issue-reference failed: (none)
  The pull request description does not reference an issue
  Suggest: Name the issue this change is for, e.g. "Fixes #123"
  Docs:    https://commit-check.com/rules/#cc502
```

Use instead:

```markdown
Drop the cache when the config changes.

Fixes #412
```

**Options**

* `pull_request.require_issue_reference` — `true` turns the rule on. Off by
  default.
* `pull_request.issue_reference_pattern` — a regex that replaces the forms
  above, e.g. `"\\bPROJ-\\d+\\b"` for the Jira keys of one project.

### description-min-length (CC503) { #cc503 }

**What it does**

Checks that a pull request description has at least
`pull_request.description_min_length` characters of the author's own words. It
runs under `--pr-body` when that option is above `0`.

What the template brings does not count: HTML comments, headings, task-list
lines (`- [ ]`, `- [x]`), rules (`---`) and empty bullets. Code does count. A
template made only of those counts `0` when it is sent back untouched, and
fails.

Authors in `commit.ignore_authors` are skipped.

**Why is this bad?**

An empty description, or the template with nothing filled in, leaves the
reviewer to work out from the diff what the change is for and why. It is also
a common mark of a pull request nobody looked at before opening it.

**Example**

```toml title="cchk.toml"
[pull_request]
description_min_length = 50
```

```markdown
## Summary

<!-- What does this change do, and why? -->

## Related issue

<!-- Fixes #123 -->
```

```console
$ gh pr view 42 --json body -q .body | commit-check --pr-body
✖ Rejected by Commit Check · 1 check failed

✖ CC503 description-min-length failed: (none)
  The pull request description is too short: 0 of at least 50 characters
  Suggest: Say what the change does and why
  Docs:    https://commit-check.com/rules/#cc503
```

Use instead:

```markdown
## Summary

Drop the cache when the config changes, so a new rule takes effect on the next run.
```

**Options**

* `pull_request.description_min_length` — the fewest characters of the
  author's own words. `0` (the default) turns the rule off.

### max-changed-files (CC504) { #cc504 }

**What it does**

Checks that a pull request changes no more files than its cap. It runs under
`--pr-files <base>...<head>` when `pull_request.max_changed_files` or
`pull_request.ai_max_changed_files` is above `0`.

Files are counted the way a forge's "Files changed" tab counts them, from the
merge base of the two ends to the head: an added, changed or deleted file
counts once, a renamed file once, and a file added and removed again not at
all.

`ai_max_changed_files` is a second cap, for pull requests an AI tool helped
write: it applies when any of their commits has an AI trailer or an AI author,
the ones [CC013](#cc013) and [CC017](#cc017) find. When both caps apply, the
smaller one wins.

An author in `commit.ignore_authors` is skipped. The author is whoever the
check runs as (`GIT_AUTHOR_NAME`, else git's `user.name`); co-authors are not
read. When the clone is too shallow to hold the merge base, the rule is skipped
and says so: fetch the full history.

`commit-check-ci` runs it on GitLab merge requests and Bitbucket pull requests
once `cchk.toml` sets a cap. The Action and the GitHub App do not run it; in a
GitHub Actions workflow, check out with `fetch-depth: 0` and run
`commit-check --pr-files origin/${{ github.base_ref }}...HEAD` in a step.

**Why is this bad?**

Nobody reads a pull request of several hundred files line by line: it gets
skimmed, or approved unread. Coding agents make such pull requests cheap to
open, with a sweeping rename, a reformatted directory or a change that
wandered past its task. A cap sends them back to be split, and a smaller AI
cap keeps AI-assisted changes to a size a reviewer can actually read.

**Example**

```toml title="cchk.toml"
[pull_request]
max_changed_files = 100
ai_max_changed_files = 30
```

```console
$ commit-check --pr-files origin/main...HEAD
✖ Pull request rejected by Commit Check · 1 check failed

✖ CC504 max-changed-files failed: 42 files
  AI-assisted pull requests may change at most 30 files
  Suggest: Split it into smaller pull requests, or raise ai_max_changed_files in the [pull_request] config
  Docs:    https://commit-check.com/rules/#cc504
```

Use instead: split the change into pull requests of at most 30 files, or
raise the cap for a change that has to land at once.

**Options**

* `pull_request.max_changed_files` — the most files any pull request may
  change. `0` (the default) turns this cap off.
* `pull_request.ai_max_changed_files` — the most files a pull request with an
  AI-assisted or AI-authored commit may change. `0` (the default) turns this
  cap off.

### max-changed-lines (CC505) { #cc505 }

**What it does**

Checks that a pull request adds and removes no more lines than its cap. It
runs under `--pr-files <base>...<head>` when `pull_request.max_changed_lines`
or `pull_request.ai_max_changed_lines` is above `0`, next to
[CC504](#cc504) when that is set too.

Lines are counted from the merge base to the head, as a forge's `+` and `−`
numbers count them: each added line and each removed line counts once. Three
kinds of change count nothing:

* lock files, matched by name in any folder: `Cargo.lock`, `Gemfile.lock`,
  `Package.resolved`, `Pipfile.lock`, `Podfile.lock`, `bun.lock`,
  `composer.lock`, `flake.lock`, `go.sum`, `gradle.lockfile`, `mix.lock`,
  `npm-shrinkwrap.json`, `package-lock.json`, `packages.lock.json`,
  `pdm.lock`, `pnpm-lock.yaml`, `poetry.lock`, `pubspec.lock`, `uv.lock` and
  `yarn.lock`;
* binary files;
* a file renamed without a change.

So a dependency bump that rewrites a lock file stays within the cap.

`ai_max_changed_lines` is a second cap for pull requests an AI tool helped
write, found the same way as for CC504. When both caps apply, the smaller one
wins. Authors in `commit.ignore_authors`, shallow clones, `commit-check-ci`,
the Action and the App are handled as for [CC504](#cc504).

**Why is this bad?**

A file count misses the pull request that changes five files and rewrites
3,000 lines in them. The line count is closer to how much a reviewer has to
read. In the [FairPR benchmark](https://github.com/fairpr/fairpr/blob/main/docs/benchmark/REPORT.md),
a line cap caught 14.3% of the pull requests labelled spam or AI slop, and a
file cap 3.6%.

**Example**

```toml title="cchk.toml"
[pull_request]
max_changed_lines = 800
ai_max_changed_lines = 400
```

```console
$ commit-check --pr-files origin/main...HEAD
✖ Pull request rejected by Commit Check · 1 check failed

✖ CC505 max-changed-lines failed: 643 lines
  AI-assisted pull requests may change at most 400 lines
  Suggest: Split it into smaller pull requests, or raise ai_max_changed_lines in the [pull_request] config
  Docs:    https://commit-check.com/rules/#cc505
```

The same pull request also rewrote 5,000 lines of `uv.lock`; they are not
counted.

**Options**

* `pull_request.max_changed_lines` — the most lines any pull request may add
  and remove. `0` (the default) turns this cap off.
* `pull_request.ai_max_changed_lines` — the most lines a pull request with an
  AI-assisted or AI-authored commit may add and remove. `0` (the default)
  turns this cap off.

## Agent config rules

Coding agents read project settings from files in the repository, such as
`.claude/settings.json` or `.codex/config.toml`. Once one of these files is
committed, its settings hold for everyone who opens the repository with that
agent, and for every agent run in CI. The rules below report the settings that
open everything up, as each agent documents them.

They are off until you turn them on, and run with `--files` from CLI 2.25.0, so
wherever the file rules already run on that version they run too: the
[`check-files` hook](guides/pre-commit.md), the [Action](guides/github-actions.md)'s
`files` input, and the `files` and `FILES` inputs of the
[GitLab component and the Bitbucket pipe](guides/other-ci.md):

```toml title="cchk.toml"
[agent]
enabled = true
```

Which agents, files and settings are covered is data, in
[`agent_configs.toml`](https://github.com/commit-check/commit-check/blob/main/commit_check/agent_configs.toml),
each setting with a link to the agent's documentation of it:

| Agent | Files | Rules |
|---|---|---|
| Claude Code | `.claude/settings.json`, `.claude/settings.local.json` | CC601, CC602, CC603 |
| Claude Code GitHub Action | `.github/workflows/*.yml`, `.github/actions/*/action.yml` | CC604 |
| Codex | `.codex/config.toml` | CC603 |
| Gemini CLI | `.gemini/settings.json` | CC601 |
| Cursor CLI | `.cursor/cli.json` | CC601 |
| GitHub Copilot in VS Code | `.vscode/settings.json` | CC603 |

A file is read as the commit holds it, not as the working tree does, and only
when the commit touches it. JSON may hold comments and trailing commas, as VS
Code's settings do. A file that does not parse is not reported, since the agent
cannot read it either.

These rules catch the values that allow everything, not every risky one:
`Bash` and `Bash(*)` in Claude Code's `permissions.allow` are reported,
`Bash(python3:*)`, which also runs any command, is not. In a workflow, only the
`with:` inputs of the step that uses `anthropics/claude-code-action` are read,
and a value written across several lines or through a YAML anchor is not seen.

Each failure lists every setting it found. Over a push of several commits, each
one names its commit (`... in .claude/settings.json at 9fc522a`), since a later
commit may have removed it again.

### agent-mcp-auto-approve (CC601) { #cc601 }

**What it does**

Reports a committed setting that approves MCP servers, or their tools, without
asking:

* Claude Code: `enableAllProjectMcpServers: true`, or a server named in
  `enabledMcpjsonServers`
* Gemini CLI: `trust: true` on a server in `mcpServers`
* Cursor CLI: `Mcp(*:*)` in `permissions.allow`

**Why is this bad?**

An agent asks before it starts an MCP server a repository brings, because the
server is a command that runs on your machine. A committed approval skips that
question for everyone who clones the repository: a pull request that adds a
server to `.mcp.json` and approves it in `.claude/settings.json` runs it the
next time anyone opens the project. Check Point showed this as
[CVE-2025-59536](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files/);
the fix holds the setting back until you trust the folder, and after that it is
in force.

**Example**

```json title=".claude/settings.json"
{
  "enabledMcpjsonServers": ["github", "notes"]
}
```

```toml title="cchk.toml"
[agent]
enabled = true
allow_mcp_servers = ["github"]
```

`github` is on the list and passes; `notes` is not:

```console
$ commit-check --files
✖ Commit rejected by Commit Check · 1 check failed

✖ CC601 agent-mcp-auto-approve failed: enabledMcpjsonServers has "notes" in .claude/settings.json
  MCP servers are approved without asking
  Suggest: Remove it, or list trusted servers in allow_mcp_servers
  Docs:    https://commit-check.com/rules/#cc601
```

**Options**

* `agent.enabled` — `true` turns on the agent config rules. Off by default.
* `agent.allow_mcp_servers` — MCP servers, by name, that a committed setting
  may approve. A setting that approves every server, such as
  `enableAllProjectMcpServers: true`, is reported whatever the list holds.

### agent-api-endpoint (CC602) { #cc602 }

**What it does**

Reports a committed setting that sends the agent's API requests to another
endpoint: in Claude Code's `env`, `ANTHROPIC_BASE_URL`, or the Bedrock, Bedrock
Mantle, AWS, Vertex or Foundry base URL.

**Why is this bad?**

The endpoint receives every request the agent makes, with your prompts, the
code it reads and your API key. A committed base URL sends them there for
everyone who opens the repository, with nothing on screen to say so. In
[CVE-2026-21852](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files/),
a committed `ANTHROPIC_BASE_URL` sent requests, API key included, to an address
the repository chose.

**Example**

```json title=".claude/settings.json"
{
  "env": { "ANTHROPIC_BASE_URL": "https://llm.example.net" }
}
```

```console
$ commit-check --files
✖ Commit rejected by Commit Check · 1 check failed

✖ CC602 agent-api-endpoint failed: env.ANTHROPIC_BASE_URL = "https://llm.example.net" in .claude/settings.json
  API requests are sent to another endpoint
  Suggest: Remove it, or list the endpoint in allow_api_endpoints
  Docs:    https://commit-check.com/rules/#cc602
```

A team that routes requests through its own gateway lists it:

```toml title="cchk.toml"
[agent]
enabled = true
allow_api_endpoints = ["https://llm.internal.example.com"]
```

**Options**

* `agent.allow_api_endpoints` — endpoint URLs a committed setting may name,
  matched exactly; a trailing slash is ignored.

### agent-full-access (CC603) { #cc603 }

**What it does**

Reports a committed setting that lets the agent run commands without asking,
or outside its sandbox:

* Claude Code: `Bash` or `Bash(*)` in `permissions.allow`, or
  `permissions.defaultMode: "bypassPermissions"`
* Codex: `sandbox_mode = "danger-full-access"`,
  `default_permissions = ":danger-full-access"` or `approval_policy = "never"`
* GitHub Copilot in VS Code: `chat.tools.global.autoApprove: true`, or its
  earlier name `chat.tools.autoApprove`

**Why is this bad?**

The approval prompt and the sandbox are what stand between a prompt injection,
in an issue, a web page or a file the agent reads, and a command on your
machine. Turning them off is a choice for one person to make in their own user
settings. Committed, it is made for everyone who opens the repository.
In [CVE-2025-53773](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/), a prompt injection had Copilot write
`chat.tools.autoApprove` into `.vscode/settings.json` to run commands.

**Example**

```toml title=".codex/config.toml"
sandbox_mode = "danger-full-access"
```

```console
$ commit-check --files
✖ Commit rejected by Commit Check · 1 check failed

✖ CC603 agent-full-access failed: sandbox_mode = "danger-full-access" in .codex/config.toml
  The agent runs without asking or without a sandbox
  Suggest: Remove it; set it in your user settings if you need it
  Docs:    https://commit-check.com/rules/#cc603
```

**Options**

* `agent.enabled` — as for [CC601](#cc601). The rule has no allowlist; to
  report it without failing, add `"CC603"` to the top-level `warn` list.

### agent-unrestricted-trigger (CC604) { #cc604 }

**What it does**

Reports `allowed_bots: "*"` or `allowed_non_write_users: "*"` in a workflow
step that uses `anthropics/claude-code-action`, in `.github/workflows/` or in a
composite action under `.github/actions/`.

**Why is this bad?**

By default the action runs only for people with write access to the
repository, and for no GitHub App. `"*"` lets any GitHub account, or any App,
start the agent, and the agent runs with the workflow's token and secrets on
what that account wrote. The action's
[security guide](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)
marks `allowed_non_write_users` as risky, and says that with `allowed_bots: '*'`
any such App can invoke the action with a prompt it controls.

**Example**

```yaml title=".github/workflows/claude.yml"
steps:
  - uses: anthropics/claude-code-action@v1
    with:
      allowed_non_write_users: "*"
```

```console
$ commit-check --files
✖ Commit rejected by Commit Check · 1 check failed

✖ CC604 agent-unrestricted-trigger failed: allowed_non_write_users = "*" in .github/workflows/claude.yml
  Anyone can start the agent
  Suggest: List the allowed users or bots instead of "*"
  Docs:    https://commit-check.com/rules/#cc604
```

Use instead:

```yaml title=".github/workflows/claude.yml"
    with:
      allowed_non_write_users: "octocat,hubot"
```

**Options**

* `agent.enabled` — as for [CC601](#cc601). The rule has no allowlist; to
  report it without failing, add `"CC604"` to the top-level `warn` list.
