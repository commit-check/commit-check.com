---
seo_title: "Enforce an AI contribution policy or DCO in CI · Commit Check"
description: "Turn your project's AI policy into a check: forbid or disclose AI attribution, keep AI out of co-author and sign-off lines, with tested cchk.toml recipes."
---

# Policy guides

Two rules are off by default because they encode a decision only your project
can make: whether contributors must certify the origin of their work, and
whether AI assistance is welcome, disclosed, or refused.

Commit Check does not take a side on either. It gives you a way to enforce the
position you have already taken, so it stops being relitigated in every review.

## Require signoff (DCO)

Projects that use the [Developer Certificate of Origin](https://developercertificate.org/)
require every commit to carry a `Signed-off-by` trailer. The Linux kernel and
much of the CNCF work this way.

A DCO bot rejecting a pull request after the fact is a poor experience: the
contributor has to rewrite history for every commit in the branch. A local check
catches a missing sign-off at commit time, before there is anything to rewrite.

### Turn it on

```toml title="cchk.toml"
[commit]
require_signed_off_by = true
```

This enables [CC012](../rules.md#cc012), which is off by default.

### Signing off

```console
$ git commit --signoff -m "fix: handle an empty config file"
```

The trailer is appended automatically from your `user.name` and `user.email`:

```text
fix: handle an empty config file

Signed-off-by: Your Name <you@example.com>
```

Forgot it? Fix the last commit in place:

```console
$ git commit --amend --signoff --no-edit
```

Fix a whole branch:

```console
$ git rebase --signoff main
```

!!! tip "Make it automatic"

    Signing off is easy to forget. Combine this rule with the
    [pre-commit hook](pre-commit.md) so a missing trailer
    is caught at commit time, not at review time.

### Identity matters

The DCO is a statement about who wrote the code, so it only means something if
the identity is real. [CC101](../rules.md#cc101) and
[CC102](../rules.md#cc102) check the author name and email, and are enabled
by default when their check runs:

```console
$ commit-check --author-name --author-email
```

To require a company address:

```toml title="cchk.toml"
[commit]
author_email_pattern = "^.+@example\\.com$"
```

To refuse GitHub's no-reply addresses, which cannot receive mail and can lose
their link to the author's account after a username change:

```toml title="cchk.toml"
[commit]
author_email_pattern = '(?i)^(?!.*@users\.noreply\.github\.com$).+@.+$'
```

### Bots

Automation cannot meaningfully sign the DCO, and forcing it to produces
meaningless trailers. Exempt bots instead:

```toml title="cchk.toml"
[commit]
require_signed_off_by = true
ignore_authors = ["dependabot[bot]", "renovate[bot]"]
```

`ignore_authors` matches the commit author and any `Co-authored-by:` trailers.
The [AI rules](#ai-attribution) skip only on the author, so a co-author line
does not turn them off.

## AI attribution

AI coding tools stamp their own trailers on the commits they help with.
Whether that is welcome, required or unacceptable is a decision each project
makes for itself, and the industry has landed in three places — which are the
three values `ai_attribution` takes:

| `ai_attribution` | The project's position | Rules |
|---|---|---|
| `"ignore"` (default) | no stated position | — |
| `"forbid"` | no AI attribution in the history | [CC013](../rules.md#cc013) |
| `"disclose"` | AI is welcome, said out loud, and not credited as a person | [CC014](../rules.md#cc014)–[CC016](../rules.md#cc016) |

Whichever you pick, the check reads what the message says. It cannot see
assistance that left no trace — see the note below.

### The default: no opinion

```toml
[commit]
ai_attribution = "ignore"   # the default
```

[CC013](../rules.md#cc013) is off. Commits carrying AI trailers pass, and so do
commits without them.

### Forbidding AI-attributed commits

```toml title="cchk.toml"
[commit]
ai_attribution = "forbid"
```

Commits carrying a recognised AI signature now fail:

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC013 ai-attribution failed: Claude Code
  AI attribution is forbidden in this project — detected: Claude Code
  Suggest: This project does not accept AI attribution in commit messages. Remove the AI trailer lines and re-commit.
  Docs:    https://commit-check.com/rules/#cc013
```

Recognised signatures are co-author and sign-off lines naming Claude Code,
GitHub Copilot, Codex, Gemini, Cursor, Devin, Aider, Windsurf, Tabby, Amp,
OpenHands, Factory Droid, Jules, Continue, Mistral Vibe, Qwen Code, Warp and
Crush, credit trailers such as `Reviewed-by:` or `Suggested-by:` naming one of
those tools, the disclosure trailers `Assisted-by:` and
`Generated-by:`, vendor marks such as `🤖 Generated with Claude Code`, Amp's
`Amp-Thread-ID:`, the Copilot coding agent's `Agent-Logs-Url:` and Cursor's
`Made-with: Cursor`, agent run links on their own line, and generic AI model
names; [CC013](../rules.md#cc013) has the full list. This is the
position [Kubernetes](https://www.kubernetes.dev/docs/guide/pull-requests/)
takes — no AI trailers in the history, disclosure in the pull request
instead.

These rules read only the message. Jules and OpenHands can commit under their
own bot identity instead of adding a co-author line, and such a commit passes
when its message contains no recognized AI signature. The Copilot coding agent
also commits as its own account, but every commit it makes carries an
`Agent-Logs-Url:` trailer, so its commits are caught.

!!! warning "This checks disclosure, not authorship"

    These rules read commit metadata. They detect a commit that *says* it
    was AI-assisted; they cannot detect one that was AI-assisted and did
    not say so.

    Set against a policy of "no AI contributions", it is an honesty check on
    contributors who are already following the rules — not an enforcement
    mechanism against those who aren't. Be clear with yourself about which of
    those you are buying.

### Checking AI attribution and nothing else

`ai_attribution` sits alongside the message rules that are on by default, so
`--message` still applies Conventional Commits and the subject length limits
(80 characters at most, 5 at least). A project that has its own commit style
and only wants the AI check turns those off:

```toml title="cchk.toml"
[commit]
ai_attribution = "forbid"
conventional_commits = false
subject_max_length = 0   # 0 turns the length rule off
subject_min_length = 0
```

Or, in the GitHub Action, without a config file:

```yaml
- uses: commit-check/commit-check-action@v2
  env:
    CCHK_AI_ATTRIBUTION: forbid
    CCHK_CONVENTIONAL_COMMITS: false
    CCHK_SUBJECT_MAX_LENGTH: 0
    CCHK_SUBJECT_MIN_LENGTH: 0
  with:
    message: true
    branch: false
```

Leave the length limits on and a long subject fails the job too. Dependency
bots write long ones: Renovate's `Update dependency
com.googlecode.owasp-java-html-sanitizer:owasp-java-html-sanitizer to
v20261103` is 95 characters.

### Checking a pull request description

Agents leave their mark in the pull request description as often as in the
commits: `🤖 Generated with Claude Code`, `Link to Devin run: https://app.devin.ai/sessions/...`,
a Codex task or Cursor agent link. `--ai-attribution-only` holds any text to the AI rules
alone, so the description is not judged as a Conventional Commit:

```console
$ set -o pipefail   # a failed `gh` must not pass as an empty description
$ gh pr view 42 --json body -q .body | commit-check --ai-attribution-only
```

Under `ai_attribution = "forbid"` a description with an agent's mark fails
[CC013](../rules.md#cc013); under `"disclose"` it has to disclose the tool,
like a commit. Under the default `"ignore"` no rule runs, so the status is
`skip`, unless [`ai_declaration_checkboxes`](#requiring-the-templates-ai-declaration)
is set; `--format json` still lists what it found in `ai_tools`, which is
enough to label the pull request:

```console
$ gh pr view 42 --json body -q .body | commit-check --ai-attribution-only --format json | jq -c '.ai_tools'
["Devin"]
```

`--pr-body` reads the description the same way and runs every rule a
description can meet: the AI rules, and the
[AI declaration](#requiring-the-templates-ai-declaration),
[issue reference and length](#requiring-an-issue-and-a-real-description)
when `[pull_request]` turns them on.

### Requiring the template's AI declaration

Many pull request templates ask the author to tick one of two boxes, such as
"No AI tools were used" or "If AI tools were used, I have disclosed which
ones". Django, statsmodels and Frigate each run their own script in CI to make
sure one of them is ticked. List the boxes' texts and
[CC501](../rules.md#cc501) does that check:

```toml title="cchk.toml"
[pull_request]
ai_declaration_checkboxes = ["No AI tools were used", "If AI tools were used"]
```

```console
$ gh pr view 42 --json body -q .body | commit-check --ai-attribution-only
✖ Rejected by Commit Check · 1 check failed

✖ CC501 ai-declaration failed: - [ ] **No AI tools were used** in preparing this PR. (+1 more line)
  No AI declaration box is ticked
  Suggest: Tick the box that applies: "No AI tools were used" or "If AI tools were used"
  Docs:    https://commit-check.com/rules/#cc501
```

Each option is the start of a box's text, so `**If AI tools were used**, I
have disclosed which ones.` matches `If AI tools were used`. The rule fails
when no box is ticked, when both are, and when the description has no boxes
at all. Boxes inside an HTML comment are ignored, so instructions in the
template do not count as an answer.

It works on its own: `ai_attribution` can stay at `"ignore"`. In the
[Action](github-actions.md), turn on `pr-body-ai-attribution: true`; in the
[GitHub App](github-app.md), set `body_ai_attribution = true` under
`[pull_request]`. The App checks the description again whenever it is
edited; the Action does too once its workflow lists `edited` under
`pull_request` `types`.

### Requiring an issue and a real description

Two more checks catch a pull request nobody prepared: no issue behind it, or
the template sent back untouched. Both are off until you set them:

```toml title="cchk.toml"
[pull_request]
require_issue_reference = true   # CC502
description_min_length = 50      # CC503
```

```console
$ gh pr view 42 --json body -q .body | commit-check --pr-body
✖ Rejected by Commit Check · 2 checks failed

✖ CC502 issue-reference failed: (none)
  The pull request description does not reference an issue
  Suggest: Name the issue this change is for, e.g. "Fixes #123"
  Docs:    https://commit-check.com/rules/#cc502

✖ CC503 description-min-length failed: (none)
  The pull request description is too short: 0 of at least 50 characters
  Suggest: Say what the change does and why
  Docs:    https://commit-check.com/rules/#cc503
```

[CC502](../rules.md#cc502) accepts `#123`, `GH-123`, `owner/repo#123` and
links to GitHub, GitLab, Bitbucket Cloud and Jira issues; set
`issue_reference_pattern` for anything else. [CC503](../rules.md#cc503)
counts only the author's own words, so comments, headings and checkboxes from
the template do not add up to a description. References and words inside HTML
comments do not count for either. List bots in `commit.ignore_authors`, since
a Dependabot pull request names no issue.

The [Action](github-actions.md) (since v2.27.0) and `commit-check-ci` on
[GitLab and Bitbucket](other-ci.md#merge-request-title-and-description) run
both as soon as they are set.

### Asking for disclosure instead

Most projects that allow AI assistance ask to be told about it.
[Fedora](https://docs.fedoraproject.org/en-US/council/policy/ai-policy/) and
FluxCD want an `Assisted-by:` trailer, as the
[Linux kernel](https://docs.kernel.org/process/coding-assistants.html) did
until its maintainers decided in October 2026 to drop the tag; the
[Apache Software Foundation](https://www.apache.org/legal/generative-tooling.html)
recommends `Generated-by:`. The kernel still says an AI agent must
never add a `Signed-off-by:` line, because only a person can certify the
[DCO](https://developercertificate.org/).

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
```

That turns on three rules, each about one of those conditions:

| Rule | Asks that |
|---|---|
| [CC014](../rules.md#cc014) | the assistance is disclosed with an accepted trailer |
| [CC015](../rules.md#cc015) | the tool is not credited as a co-author |
| [CC016](../rules.md#cc016) | the tool did not sign off the commit |

A commit that a vendor stamped and nobody disclosed fails the first two, and
the failure carries the disclosure already written:

```text
✖ Commit rejected by Commit Check · 2 checks failed

✖ CC014 ai-disclosure failed: Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
  AI assistance is not disclosed with Assisted-by or Generated-by — detected: Claude Code
  Suggest: Disclose the tool with "Assisted-by: Claude Opus 5"
  Docs:    https://commit-check.com/rules/#cc014

✖ CC015 ai-co-author failed: Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
  An AI tool is credited as a co-author: Claude Code
  Suggest: Use "Assisted-by: Claude Opus 5" in place of the co-author line
  Docs:    https://commit-check.com/rules/#cc015
```

Both carry the same correction in `--format json`: the co-author line rewritten
as the project's disclosure trailer, keeping the name the tool gave itself.

```json
"fix": "feat: add caching layer\n\nAssisted-by: Claude Opus 5"
```

Once the tool is disclosed, CC015 asks only for the co-author line to go, and
a commit in the kernel's `Assisted-by:` format passes all three:

```bash
printf 'feat: add caching layer\n\nAssisted-by: LLM coccinelle sparse\nSigned-off-by: Jane Dev <jane@example.com>' | commit-check -m
```

### Asking every commit to answer

`"disclose"` only asks commits that show AI assistance. A project that wants a
yes or no on every commit, for a report or an audit, sets `"require"`:

```toml title="cchk.toml"
[commit]
ai_attribution = "require"
ignore_authors = ["dependabot[bot]", "renovate[bot]"]
```

Every commit then carries `Assisted-by: <tool>`, or `Assisted-by: none` when
no AI tool helped; merge, revert and fixup commits are not asked. It runs the
same three rules as `"disclose"`, and [CC014](../rules.md#cc014) also fails a
commit that says nothing:

```text
✖ CC014 ai-disclosure failed: fix: handle empty input
  No AI disclosure: every commit must say whether an AI tool helped, with Assisted-by or Generated-by
  Suggest: Add "Assisted-by: <tool>", or "Assisted-by: none" when no AI tool helped (set by ai_attribution = "require" in the [commit] config)
  Docs:    https://commit-check.com/rules/#cc014
```

`Assisted-by: none` on a commit that does show an AI tool fails too. Bots
write no disclosure, so list them in `ignore_authors`.

### Letting a tool commit as itself

Every policy but `"ignore"` rejects a commit an AI tool authors
([CC017](../rules.md#cc017)). GitHub Copilot's cloud agent commits under its own
name. A project that uses it names the tool, and every other rule still checks
its commits:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
allow_ai_authors = ["Copilot"]
```

This needs Commit Check 2.29.0. An earlier version ignores the setting and
still rejects the commit.

### Keeping out links to AI sessions

Some tools add a link to their session, such as Claude Code's
`Claude-Session:` trailer or Copilot's `Agent-Logs-Url:`. It usually opens
only for the person who ran the session. A project can keep these links out
and still ask for a disclosure:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
allow_ai_session_links = false
```

[CC019](../rules.md#cc019) then rejects the link in commits, pull request
titles and descriptions, under every `ai_attribution` policy. This needs
Commit Check 2.30.0.

### Choosing the format

`ai_disclosure_trailers` is the list of trailers that count as a disclosure,
and the first one is what a correction is written with:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
ai_disclosure_trailers = ["Assisted-by"]   # Assisted-by, and nothing else
```

Listing `Co-authored-by` says the project accepts the tool as a co-author —
[pytest](https://github.com/pytest-dev/pytest/blob/main/CONTRIBUTING.rst) and
IREE do — and CC015 then passes. `Signed-off-by` is refused whatever else you
list, so CC016 cannot be configured away.

`ai_disclosure_pattern` asks for a particular shape, such as FluxCD's
`agent/model`:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
ai_disclosure_pattern = '^\S+/\S+$'
```

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC014 ai-disclosure failed: Assisted-by: Claude Code
  The Assisted-by value does not match the required pattern: ^\S+/\S+$
  Suggest: Write the Assisted-by value so that it matches ^\S+/\S+$ (set by ai_disclosure_pattern in the [commit] config)
  Docs:    https://commit-check.com/rules/#cc014
```

That failure carries no correction, because the tool should not guess which
model or format you meant.

### Refusing the tool as a co-author, without asking for disclosure

[pip](https://github.com/pypa/pip/blob/main/AI_POLICY.md) and
[attrs](https://github.com/python-attrs/attrs/blob/main/.github/AI_POLICY.md)
close any pull request that lists an LLM as a co-author, but they don't ask
contributors to disclose AI use. Put CC014 in the top-level `warn` list and
the other two keep enforcing:

```toml title="cchk.toml"
warn = ["ai_disclosure"]

[commit]
ai_attribution = "disclose"
```

```text
▲ CC014 ai-disclosure warning: 🤖 Generated with [Claude
  AI assistance is not disclosed with Assisted-by or Generated-by — detected: Claude Code
  Suggest: Disclose the tool with "Assisted-by: Claude Code"
  Docs:    https://commit-check.com/rules/#cc014
  This rule is set to warn in the config; it does not fail the run.
```

The run still passes. The warning still suggests a disclosure that pip and
attrs don't ask for: commit-check has no switch that turns off a single rule,
so reporting CC014 is as quiet as it gets. See
[Report a rule without enforcing it](../configuration.md#report-a-rule-without-enforcing-it).

[CPython](https://devguide.python.org/getting-started/ai-tools/) sets no rule
for commits at all: disclosing AI use is appreciated but not required, and
triagers judge each contribution by whether its author can explain it in their
own words. A policy like that leaves nothing for commit-check to enforce, so
keep `ai_attribution` at its default, `"ignore"`.

### Recipes from real projects

Many projects enforce their AI policy with a hand-written grep step in CI.
Each policy below fits in a few lines of `cchk.toml`. Add
`conventional_commits = false` if your project does not use Conventional
Commits (see [Checking AI attribution and nothing else](#checking-ai-attribution-and-nothing-else)).

| Project | Its rule for commits | `cchk.toml` |
|---|---|---|
| [Kubernetes](https://www.kubernetes.dev/docs/guide/pull-requests/) | No AI co-author, no AI sign-off, no `Assisted-by` | `ai_attribution = "forbid"` |
| [Linux kernel](https://docs.kernel.org/process/coding-assistants.html) | Every commit signed off by a person; an AI never signs off | `ai_attribution = "disclose"`, `require_signed_off_by = true`, top-level `warn = ["ai_disclosure"]` |
| Nextcloud | `Assisted-by: AGENT_NAME:MODEL_VERSION` on AI-assisted commits; an AI never signs off | `ai_attribution = "disclose"`, `ai_disclosure_pattern = '^[^:\s]+:\S+'` |
| [pip](https://github.com/pypa/pip/blob/main/AI_POLICY.md), [attrs](https://github.com/python-attrs/attrs/blob/main/.github/AI_POLICY.md) | No AI co-author; disclosure not required | `ai_attribution = "disclose"`, top-level `warn = ["ai_disclosure"]` |
| [Go](https://go.dev/blog/llm-era) | No AI co-author; disclosure not required; a `package: summary` subject | `ai_attribution = "disclose"`, top-level `warn = ["ai_disclosure"]`, `message_pattern` ([in full](#go)) |
| Fedora, FluxCD | Disclose with `Assisted-by:` | `ai_attribution = "disclose"`, `ai_disclosure_trailers = ["Assisted-by"]` |

The Nextcloud recipe, in full:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
ai_disclosure_pattern = '^[^:\s]+:\S+'   # AGENT_NAME:MODEL_VERSION
```

`Assisted-by: ClaudeCode:claude-sonnet-4-6` passes. `Assisted-by: Claude Code`
fails CC014 because it names no model, and `Signed-off-by: Claude
<noreply@anthropic.com>` fails CC016.

Some projects ask every commit to say whether AI was used, with
`Assisted-by: none` when it was not. `disclose` only asks when a commit shows
signs of AI, so pair it with a `message_pattern` that requires the trailer:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
message_pattern = '(?ms).*^Assisted-by:[ \t]*\S'
```

`message_pattern` replaces the Conventional Commits check, so this recipe
cannot be combined with `conventional_commits = true`. A commit with no
`Assisted-by:` line fails CC001; `Assisted-by: none` passes.

### Following Go's AI policy { #go }

In December 2026 the Go team published
[its rules for contributions made with AI tools](https://go.dev/blog/llm-era).
Go itself reviews changes in Gerrit. A project on GitHub that adopts the same
rules can check the parts that show up in commits and pull requests:

| Go's policy | What checks it |
|---|---|
| AI tools must not be listed as co-authors: only people can be accountable, and only people sign the CLA | [CC015](../rules.md#cc015) fails an AI `Co-authored-by:` line, [CC016](../rules.md#cc016) an AI sign-off, [CC017](../rules.md#cc017) an AI tool as the commit author |
| Contributors do not have to disclose AI use | [CC014](../rules.md#cc014) set to warn: an undisclosed tool is reported but does not fail the run |
| A concise summary at the top, in Go's `package: summary` form | [CC001](../rules.md#cc001) with `message_pattern`, and [CC004](../rules.md#cc004)'s 80-character limit |
| New contributors confirm they follow the policy (Go is still considering this) | [CC501](../rules.md#cc501) on a box in the pull request template |

```toml title="cchk.toml"
# Go does not ask contributors to disclose AI use.
warn = ["ai_disclosure"]

[commit]
# No AI co-author, sign-off or author.
ai_attribution = "disclose"
# The package, then a short summary: "net/http: reject empty Host headers".
# Subjects git writes itself (merge, revert, fixup) pass as they are.
message_pattern = '^(\[[^]]+\] )?[\w./{}*-]+(, [\w./{}*-]+)*: \S|^(Merge |Revert "|Reapply "|(fixup|squash|amend)! )'
# Dependency bots write "Bump ...", with no package.
ignore_authors = ["dependabot[bot]", "renovate[bot]"]

[pull_request]
ai_declaration_checkboxes = ["I have reviewed every line of this change"]
```

```markdown title=".github/pull_request_template.md"
- [ ] I have reviewed every line of this change and can explain it.
```

`net/http, net/url: reject empty hosts` and a backport's
`[release-branch.go1.25] net/http: reject empty hosts` pass the pattern;
`Fix the bug in http` fails CC001. A commit that lists the tool as a co-author
fails CC015:

```text
✖ Commit rejected by Commit Check · 1 check failed

▲ CC014 ai-disclosure warning: Co-authored-by: Claude <noreply@anthropic.com>
  AI assistance is not disclosed with Assisted-by or Generated-by — detected: Claude Code
  Suggest: Disclose the tool with "Assisted-by: Claude"
  Docs:    https://commit-check.com/rules/#cc014
  This rule is set to warn in the config; it does not fail the run.

✖ CC015 ai-co-author failed: Co-authored-by: Claude <noreply@anthropic.com>
  An AI tool is credited as a co-author: Claude Code
  Suggest: Use "Assisted-by: Claude" in place of the co-author line
  Docs:    https://commit-check.com/rules/#cc015

⚠ warnings (not enforced): ai-disclosure
```

In the [Action](github-actions.md), turn on the description check for the
box, and turn off the branch check, since Go has no branch naming rule:

```yaml title=".github/workflows/commit-check.yml"
name: Commit Check

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

jobs:
  commit-check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0
      - uses: commit-check/commit-check-action@v2
        with:
          message: true
          branch: false
          pr-body-ai-attribution: true
```

The rest of the policy is for reviewers to judge: self-review, being able to
explain every changed line, saying why a bug fix matters, and marking rough
drafts as such.

### An AI policy for Google Summer of Code { #gsoc }

Organizations applying to Google Summer of Code 2027
[must link to their AI policy](https://groups.google.com/g/google-summer-of-code-announce/c/h__Bop_koG0)
in the application, which is open from January 18 to February 2, 2027, 18:00
UTC. The program asks for the policy, not for a check. The check is for later,
when new contributors start opening pull requests and somebody has to read them
all.

If you have no policy yet, the Scientific Python guide has
[three `AI_POLICY.md` templates](https://learn.scientific-python.org/development/guides/ai/)
to start from. **All in** welcomes AI-assisted work, and **Minimal** turns away
unsolicited AI-generated pull requests. All three ask for disclosure, say that
only people can be co-authors and that AI never signs off a commit, and write
the trailer as `Assisted-by: <harness>:<model>`. They differ in the rest:

| Template | The `Assisted-by:` trailer | Also asks for |
|---|---|---|
| All in | can be used | the name of the tool |
| Moderate | should be used | the name of the tool, and an issue or discussion where a maintainer agreed to the change |
| Minimal | must be used | an issue before the pull request |

For **All in**, a co-author or sign-off line naming an AI tool fails, and so
does a commit the tool made [under its own name](#letting-a-tool-commit-as-itself).
A missing trailer is only reported:

```toml title="cchk.toml"
warn = ["ai_disclosure"]       # report a missing trailer, do not fail

[commit]
ai_attribution = "disclose"
conventional_commits = false   # keep your own commit style
subject_max_length = 0
subject_min_length = 0
ignore_authors = ["dependabot[bot]", "renovate[bot]"]
```

For **Moderate**, require an issue as well. The rule cannot tell an
AI-assisted pull request from any other, so it asks every one of them for an
issue, except those from the bots you list. A discussion counts when it is
written as `#123`, but a link to one does not:

```toml title="cchk.toml"
warn = ["ai_disclosure"]

[commit]
ai_attribution = "disclose"
conventional_commits = false
subject_max_length = 0
subject_min_length = 0
ignore_authors = ["dependabot[bot]", "renovate[bot]"]

[pull_request]
require_issue_reference = true
```

For **Minimal**, the trailer is required once a commit shows an AI tool, and
it has to name the harness and the model:

```toml title="cchk.toml"
[commit]
ai_attribution = "disclose"
ai_disclosure_trailers = ["Assisted-by"]
ai_disclosure_pattern = '^[^:\s]+:\S+$'
conventional_commits = false
subject_max_length = 0
subject_min_length = 0
ignore_authors = ["dependabot[bot]", "renovate[bot]"]

[pull_request]
require_issue_reference = true
```

`Assisted-by: claude-code:claude-opus-5` passes all three. Under Minimal,
`Assisted-by: Claude` fails because it names no model:

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC014 ai-disclosure failed: Assisted-by: Claude
  The Assisted-by value does not match the required pattern: ^[^:\s]+:\S+$
  Suggest: Write the Assisted-by value so that it matches ^[^:\s]+:\S+$ (set by ai_disclosure_pattern in the [commit] config)
  Docs:    https://commit-check.com/rules/#cc014
```

A commit that shows no sign of AI passes all three, whether or not a tool
helped. To put the question to every contributor, add two boxes to the pull
request template and [require one of them](#requiring-the-templates-ai-declaration).
Moderate and Minimal already have a `[pull_request]` table, so add just the
`ai_declaration_checkboxes` line to it:

```toml title="cchk.toml"
[pull_request]
ai_declaration_checkboxes = ["No AI tools were used", "I used AI tools"]
```

```markdown title=".github/pull_request_template.md"
- [ ] No AI tools were used in this pull request.
- [ ] I used AI tools, named them in this description, and can explain every change.
```

Run it with the [workflow from the Go recipe](#go), which reads the commits
and the description. The rest of these templates is for a mentor to judge:
whether the contributor understands the change, answers review themselves, and
did not hand the work to an unattended agent.

### Exempting automation

Bots that legitimately carry AI trailers can be excluded:

```toml title="cchk.toml"
[commit]
ai_attribution = "forbid"
ignore_authors = ["dependabot[bot]", "renovate[bot]"]
```

### Documenting the decision

Whichever way you go, the config file is not where contributors look. State the
policy where they will see it — `CONTRIBUTING.md`, the pull request template —
and let Commit Check be the mechanism rather than the announcement.

Enforcing an undocumented policy produces a confusing failure for somebody
acting in good faith.
