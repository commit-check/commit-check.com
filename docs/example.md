# Command-line recipes

Ways to invoke the checks directly. For wiring them into a workflow, see
[Where to run it](guides/integrations.md) instead — that covers the setup this page
assumes you already have.

Every option, and the environment variable and TOML key that set it, is listed
in [Configuration](configuration.md).

## Checking a commit message

The message can come from the repository, a file, standard input, or a named
revision.

=== "From the repository"

    Validates `HEAD`'s message.

    ```console
    $ commit-check -m
    ```

=== "From a file"

    This is what the `check-message` pre-commit hook runs, with the message
    file git hands it.

    ```console
    $ commit-check -m commit_message.txt
    ```

=== "From stdin"

    Useful in scripts and for trying a message before committing it.

    ```console
    $ echo "feat(auth): add OAuth2 login" | commit-check -m
    ```

=== "From a revision"

    `--rev` names the commit under test — anything `git rev-parse`
    understands. A revision that does not resolve is a one-line error before
    any check runs.

    ```console
    $ commit-check -m --rev HEAD~1
    $ commit-check -m --rev 1a2b3c4
    ```

    A range checks [every commit in it](#checking-a-range-of-commits).

    A revision and a message file would name two different subjects for the
    same checks, so passing both is rejected; stdin is likewise not consulted
    while `--rev` is set.

### Trying a message before you write it

```console
$ echo "updated the parser" | commit-check -m
✖ Commit rejected by Commit Check · 1 check failed

✖ CC001 message failed: updated the parser
  The commit message should follow Conventional Commits. See https://www.conventionalcommits.org
  Suggest: Use <type>(<scope>): <description>, where <type> is one of: feat, fix, docs, style, refactor, test, chore, perf, build, ci, revert
  Docs:    https://commit-check.com/rules/#cc001
```

Fix it and it goes quiet:

```console
$ echo "fix(parser): handle empty input" | commit-check -m
```

### Multi-line messages

A body and trailers survive a heredoc, so you can test the whole thing:

```console
$ cat > /tmp/msg.txt << 'EOF'
fix(auth): resolve login timeout

Users were timing out during login. Raises the session timeout and
reports the failure instead of hanging.

Fixes #123
EOF
$ commit-check -m /tmp/msg.txt
```

### Fixing a message in place

`--fix` corrects the message instead of only rejecting it. When every check
the message failed has a mechanical fix, the corrections that
[`--format json` reports in `fix`](#reading-the-json), it rewrites the message
file and the check passes:

```console
$ printf 'Fix: add streaming support\n' > msg.txt
$ commit-check -m --fix msg.txt
✎ fixed the commit message: CC001 message
$ cat msg.txt
fix: add streaming support
```

A failure that takes a judgment, such as `updated the parser`, which has no
type at all, leaves the file as it was and fails as before. `--fix` needs a
message file to rewrite, so with stdin or `--rev` it is a usage error, and
`--dry-run` rewrites nothing. In the `commit-msg` hook it is one argument:
see [Fixing the message instead of rejecting it](guides/pre-commit.md#fixing-the-message-instead-of-rejecting-it).

### Checking a pull request title

With squash merges the pull request title becomes the commit, so check it the
same way. `--pr-title` reads the title from stdin and runs the message rules a
one-line title can meet: every `--message` rule except a body
([CC011](rules.md#cc011)), a sign-off ([CC012](rules.md#cc012)) and an AI
author ([CC017](rules.md#cc017)).

```console
$ gh pr view 42 --json title -q .title | commit-check --pr-title --compact
[FAIL] CC001 message: Add GitLab support
```

The [GitHub Action](guides/github-actions.md#inputs) does this with
`pr-title: true`; on GitLab and Bitbucket see
[Merge request title and description](guides/other-ci.md#merge-request-title-and-description).

## Checking the branch

```console
$ commit-check --branch
```

Runs [CC201](rules.md#cc201), and [CC202](rules.md#cc202) if
`require_rebase_target` is set. `main`, `master`, `develop`, `HEAD`, `PR-*`,
`gh-readonly-queue/*` (GitHub merge queue branches) and release bots' branches
such as `release-please--branches--main` are always accepted; everything else needs a `<type>/<description>` shape:

```text
fix/empty-config-crash
feature/role-caching
release/v1.2.0
```

On a detached HEAD, which is how most CI systems check out a commit, git has
no branch to report, so the name comes from the CI's own variables: GitHub
Actions, GitLab CI, Bitbucket Pipelines, Azure Pipelines, and Jenkins
multibranch inside a Jenkins build. A merge or pull request's source branch is
read first. With none of these set, the name is `HEAD`. The variables other
than GitHub's are read from 2.18.3 on.

## Checking the author { #checking-the-committer }

```console
$ commit-check --author-name --author-email
```

Either flag works alone. [CC101](rules.md#cc101) and
[CC102](rules.md#cc102) describe what the built-in patterns accept and how to
tighten them.

Without `--rev`, these validate the *local git config* — whoever is about to
commit — falling back to `HEAD`'s author only when no identity is configured.
The identity is read in git's order: `GIT_AUTHOR_NAME` and
`GIT_AUTHOR_EMAIL` when set, then `author.name` and `author.email`, then
`user.name` and `user.email`. From 2.20.5 on that identity is checked on a
repository's first commit too; earlier versions skipped both checks until a
commit existed.
That is the right subject for a hook and the wrong one for CI: an existing
commit's identity is a fact about the commit, not about the operator running
the check. Add `--rev` and both checks read that commit's recorded author, and
the config is never consulted:

```console
$ commit-check --author-name --author-email --rev HEAD
```

## Blocking force pushes

```console
$ commit-check --no-force-push
```

Compares the current branch against its upstream and fails if pushing would
require a force. Better as a `pre-push` hook, which sees the actual refs being
pushed:

```yaml title=".pre-commit-config.yaml"
repos:
  - repo: https://github.com/commit-check/commit-check
    rev: v2.31.0
    hooks:
      - id: check-no-force-push
        stages: [pre-push]
```

!!! warning "Piping `git push` into it does not prevent anything"

    `git push | commit-check --no-force-push` reads too late — the push has
    already started — and `git push` output does not carry the ref lines Git
    hands to a `pre-push` hook. Install the hook instead.

## Pointing at a different config

```console
$ commit-check -m --config /path/to/cchk.toml
```

Useful for testing a policy change before committing it, or for a monorepo
where one directory follows different rules. See
[Configuration](configuration.md) for where the file is looked up by default
and how CLI, environment and file settings override each other.

## Output for scripts and CI

=== "JSON"

    Machine-readable, one object per check, including `rule_id` and `docs_url`.

    ```console
    $ commit-check -m --format json
    ```

=== "Compact"

    One line per failure. Implies `--no-banner`.

    ```console
    $ commit-check -m --compact
    [FAIL] CC003 subject-imperative: docs: revamped the profile
    ```

=== "No banner"

    Plain text without the one-line header that counts the failed checks.

    ```console
    $ commit-check -m --no-banner
    ```

=== "Dry run"

    Reports problems but always exits `0`. For adopting the policy on a
    repository whose history is not clean yet.

    ```console
    $ commit-check -m --dry-run
    ```

### Color and links

Output adapts to where it is going. A terminal gets ANSI color, and on
terminals that render OSC 8 hyperlinks the rule ID is itself a link to its
documentation. Piped or redirected output — a CI log, a file — gets plain
text with a `Docs:` line instead, so nothing is lost and no escape codes
leak into places that read them as noise.

To override the detection:

| Variable | Effect |
| --- | --- |
| `NO_COLOR=1` | no color, wherever it runs ([no-color.org](https://no-color.org)) |
| `FORCE_COLOR=1` / `FORCE_COLOR=0` | color on or off, outranking everything else |
| `FORCE_HYPERLINK=1` / `FORCE_HYPERLINK=0` | linked rule IDs on or off |

Whatever the destination, the commit text in a failure is printed inert.
Control characters other than newline and tab appear as `\xNN`, and a line
that starts with `::` is printed as `\::`, so a commit message cannot send
control sequences to the terminal, or workflow commands to a GitHub Actions
runner.
`--format json` is not affected; JSON escapes those characters already.

### Checking a range of commits

Give `--rev` a range to check every commit a branch adds:

```console
$ commit-check -m -b --rev origin/main..HEAD
✖ Commit rejected by Commit Check · 1 check failed

d9a0007 updated the parser
✖ CC001 message failed: updated the parser
  The commit message should follow Conventional Commits. See https://www.conventionalcommits.org
  Suggest: Use <type>(<scope>): <description>, where <type> is one of: feat, fix, docs, style, refactor, test, chore, perf, build, ci, revert
  Docs:    https://commit-check.com/rules/#cc001
```

The message, author and file checks run on each commit, and the author checks
read the author it records, not the local git config. The branch is checked
once. `HEAD~10..HEAD` checks the last ten commits on a branch without merges.

With `--format json`, `commits` lists each commit's `sha`, `subject`, `status`
and `checks`:

```console
$ commit-check -m --rev origin/main..HEAD --format json | jq -c '.commits[] | {subject, status}'
{"subject":"feat: add the parser","status":"pass"}
{"subject":"updated the parser","status":"fail"}
```

A range that cannot be read in full exits `2`: a revision that is missing or
unknown, or a shallow clone that stops inside the range. An empty range exits
`0` and says that nothing was checked.

On a `pull_request` checkout in GitHub Actions, `HEAD` is a merge commit GitHub
makes: its first parent is the base branch and its second the pull request.
This range is exactly the commits the pull request adds, without that merge:

```console
$ commit-check -m --rev HEAD^1..HEAD^2
```

Ranges need Commit Check 2.29.0. Before that, run `--rev` once per commit.

### When a check is skipped

A check that had nothing to judge reports a **skip**, not a pass. The common
case is a merge subject: `Merge branch 'x'` is git's writing, so
[CC002](rules.md#cc002), [CC003](rules.md#cc003), [CC004](rules.md#cc004) and
[CC005](rules.md#cc005) decline it rather than grade prose the author never
wrote. Only subjects that merge tools write qualify: git's `Merge branch
'…'`, `Merge tag '…'` and their relatives, GitLab's `Merge branch 'x' into
'y'`, and GitHub's and Bitbucket's `Merge pull request #…` (plus `fixup! ` for
CC003). A subject someone typed that starts with `Merge ` is judged like any
other.

Text mode names every skipped check in one line on stderr, leaving stdout and
the exit code untouched — a skip is still not a failure:

```console
$ echo "Merge branch 'main' into topic" | commit-check -m --no-banner
⊘ skipped (not validated): subject-max-length, subject-min-length
```

In JSON each skipped check carries `"status": "skip"`, distinct from `"pass"`.
When a check is skipped because the author or a co-author is on an
`ignore_authors` list, `reason` says so. Here `HEAD` is a Dependabot commit
and `cchk.toml` lists `dependabot[bot]` under `[commit] ignore_authors`:

```console
$ commit-check -m --rev HEAD --format json | jq -c '.checks[] | {rule_id, status, reason}'
{"rule_id":"CC001","status":"skip","reason":"author dependabot[bot] is in [commit].ignore_authors"}
{"rule_id":"CC004","status":"skip","reason":"author dependabot[bot] is in [commit].ignore_authors"}
{"rule_id":"CC005","status":"skip","reason":"author dependabot[bot] is in [commit].ignore_authors"}
```

For any other skip, such as a merge subject, `reason` is empty.

!!! warning "A green run can still have validated nothing"

    On a `pull_request` checkout, `HEAD` is the synthetic merge commit — so a
    bare `commit-check -m` exits `0` with every subject rule skipped. The
    notice makes that visible; the fix is to check what you actually mean:
    the PR title piped into `commit-check --pr-title`, or each branch commit
    via `--rev` as above.

### Reading the JSON

```console
$ commit-check -m --format json | jq -r '.checks[] | select(.status == "fail") | .rule_id'
CC001
```

Each failed check carries the rule ID, the offending value, the suggestion and
a link to its documentation — the same information the text output prints, in a
form other tools can consume.

When the correction is mechanical — a type written `Fix` where `fix` is
allowed, a letter out of place, a missing colon, a `WIP:` marker, a missing
`Signed-off-by` trailer, a branch typed `Feature/x` — the check also carries
the corrected value in `fix`, and `suggest` names it:

```console
$ echo "Fix: add streaming support" | commit-check -m --format json | jq '.checks[0]'
```

```json
{
  "rule_id": "CC001",
  "check": "message",
  "status": "fail",
  "value": "Fix: add streaming support",
  "error": "The commit message should follow Conventional Commits. See https://www.conventionalcommits.org",
  "suggest": "Use \"fix: add streaming support\"",
  "fix": "fix: add streaming support",
  "docs_url": "https://commit-check.com/rules/#cc001",
  "reason": ""
}
```

`fix` is empty whenever the correction takes a judgment — a subject with no
type at all, one over the length limit, a verb that is not imperative — and
`suggest` then keeps the rule's general advice. A tool can apply a non-empty
`fix` as it stands, and [`--fix`](#fixing-a-message-in-place) does that to a
message file; a person only ever needs `suggest`.

Each `fix` answers its own rule only. A message that breaks two rules has no
`fix` that can be committed as it stands, so from 2.30.0 the report also
carries `fixed_message`, the whole message with every correction applied:

```console
$ printf 'Fix: close the file\n\nCo-authored-by: Claude <noreply@anthropic.com>\n' |
    CCHK_AI_ATTRIBUTION=forbid commit-check -m --format json | jq '{status, fixed_message}'
{
  "status": "fail",
  "fixed_message": "fix: close the file"
}
```

It is the text `--fix` would write. It is empty when nothing failed, and when
a failure is left that takes a judgment. With a range, each commit has its
own.

A rule listed under [`warn`](configuration.md#report-a-rule-without-enforcing-it)
reports with `"status": "warn"` instead of `"fail"`. The top-level `status` is
`fail` only when an enforced rule failed, and a top-level `warnings` counts
the warned checks, so a tool that tests `status == "fail"` is unaffected and
one that wants the warnings knows where to look:

```console
$ commit-check -m -b --format json | jq '{status, warnings}'
{
  "status": "pass",
  "warnings": 1
}
```

When a message is checked, the JSON also carries `ai_tools`: the AI tools
recognised by their known marks in the message and, for a commit, by its
author. It is filled under every `ai_attribution` policy, the default
`ignore` included, so a script can act on the attribution without failing
the commit:

```console
$ commit-check -m --rev HEAD --format json | jq -c '.ai_tools'
["Claude Code"]
```

It reports attribution, not authorship: a sentence that merely mentions a
tool adds nothing, an empty list does not mean no AI was used, and a listed
tool may only have assisted.

A setting that is not in force, such as a misspelt key, an `inherit_from`
that could not be loaded, a `[files]` value that cannot be used or an unknown
`CCHK_*` variable, is printed on stderr and also listed in `notices`, which is
empty when none was found. A script can fail on it, though Commit Check
does not:

```console
$ commit-check -m --format json | jq '.notices'
[
  {
    "setting": "[commit] subject_max_lenght",
    "message": "unknown setting [commit] subject_max_lenght is ignored; did you mean subject_max_length?"
  }
]
```

From Python, [`commit_check.api`](guides/python-api.md) returns the same
result as a `dict`, without a subprocess.
