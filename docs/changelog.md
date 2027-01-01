# Changelog

Notable changes to the commit-check CLI, one line each, newest first. Every
change, including maintenance, is in the
[GitHub releases](https://github.com/commit-check/commit-check/releases).

## Highlights

The releases worth knowing about. Each links to its entry below and to the
page that documents it.

| Version | What changed | Documented in |
|---|---|---|
| [2.31.0](#v2310) | A commit with no author email fails the email check; `#` lines that git keeps are checked in the `commit-msg` hook; the GitHub App's cap on an author's open pull requests is a known setting | [CC102](rules.md#cc102) · [Open pull requests per author](guides/github-app.md#open-pull-requests-per-author) |
| [2.30.0](#v2300) | Links to AI sessions can be kept out of commits and pull requests (opt-in); placeholder author emails such as `you@example.com` rejected by default; the JSON carries the whole corrected message; Bitbucket and Azure DevOps merge subjects pass | [CC019](rules.md#cc019) · [CC102](rules.md#cc102) · [Reading the JSON](example.md#reading-the-json) · [CC001](rules.md#cc001) |
| [2.29.0](#v2290) | One `--rev` range checks every commit of a branch; `--print-config` prints the rules in force; AI tools you name may author commits (opt-in) | [Checking a range of commits](example.md#checking-a-range-of-commits) · [Printing the config in force](configuration.md#printing-the-config-in-force) · [CC017](rules.md#cc017) |
| [2.28.0](#v2280) | A pull request may change at most so many lines, lock files left out, with a smaller cap for AI-assisted ones (opt-in); release bots' branches pass the branch check | [CC505](rules.md#cc505) · [CC201](rules.md#cc201) |
| [2.27.0](#v2270) | A pull request may change at most so many files, with a smaller cap for AI-assisted ones (opt-in); a merge with a reworded message is still a merge | [CC504](rules.md#cc504) · [CC006](rules.md#cc006) |
| [2.26.0](#v2260) | A pull request description must name an issue or say enough (opt-in); `ai_attribution = "require"` asks every commit to declare AI use | [CC502](rules.md#cc502) · [CC503](rules.md#cc503) · [Asking every commit to answer](guides/policies.md#asking-every-commit-to-answer) |
| [2.25.0](#v2250) | Risky settings in committed coding agent config files reported: MCP servers approved without asking, another API endpoint, full access, workflows anyone can start (opt-in) | [Agent config rules](rules.md#agent-config-rules) · [`[agent]`](configuration.md#agent) |
| [2.24.2](#v2242) | A Bitbucket Pipelines pipe runs `commit-check-ci` in a step with no install | [Bitbucket Pipelines](guides/other-ci.md#bitbucket-pipelines) |
| [2.24.0](#v2240) | `body_max_line_length` limits the length of a body line (opt-in); the JSON lists settings that are not in force in `notices` | [CC018](rules.md#cc018) · [Reading the JSON](example.md#reading-the-json) |
| [2.23.1](#v2231) | git's `Revert "..."` and `Reapply "..."` commits pass; `revert` is a default type again; several failures quote the message once | [CC001](rules.md#cc001) · [CC004](rules.md#cc004) · [CC007](rules.md#cc007) |
| [2.23.0](#v2230) | `commit-check-ci` checks a whole merge or pull request in one GitLab CI job or Bitbucket Pipelines step | [GitLab CI, Bitbucket and Azure Pipelines](guides/other-ci.md) |
| [2.22.0](#v2220) | `--pr-title` checks a pull or merge request title on any CI; the rebase check works in Bitbucket pull request steps and GitLab merged results pipelines | [GitLab CI, Bitbucket and Azure Pipelines](guides/other-ci.md#merge-request-title-and-description) · [CC202](rules.md#cc202) |
| [2.21.1](#v2211) | Subject length rules leave out a squash merge's ` (#123)` and skip Dependabot and Renovate commits | [CC004](rules.md#cc004) · [CC005](rules.md#cc005) |
| [2.21.0](#v2210) | A pull request description must tick one of its template's AI declaration checkboxes (opt-in) | [CC501](rules.md#cc501) · [Requiring the template's AI declaration](guides/policies.md#requiring-the-templates-ai-declaration) |
| [2.20.5](#v2205) | The author checks cover a repository's first commit; a run takes about half the time to start; releases on PyPI carry provenance | [Checking the committer](example.md#checking-the-committer) · [CC017](rules.md#cc017) |
| [2.20.3](#v2203) | Failures print a one-line header and an indented block per check, in place of the ASCII banner; an agent skill for coding agents | [Getting started](getting-started.md#2-watch-it-reject-something) · [With AI coding agents](guides/ai-agents.md#tell-the-agent) |
| [2.20.1](#v2201) | `--ai-attribution-only` checks a pull request description against your AI policy; JSON lists the AI tools found; more AI marks recognised | [Checking a pull request description](guides/policies.md#checking-a-pull-request-description) · [CC013](rules.md#cc013) |
| [2.20.0](#v2200) | Commits authored by an AI tool rejected; subject length `0` turns the rule off; Python 3.11+ required | [CC017](rules.md#cc017) · [CC013](rules.md#cc013) · [CC004](rules.md#cc004) |
| [2.19.5](#v2195) | GitHub merge queue branches accepted by default; aider's default co-author trailer recognised; exit 2 when git cannot read the repository | [CC201](rules.md#cc201) · [CC013](rules.md#cc013) · [Exit codes](troubleshoot.md#exit-codes) |
| [2.19.4](#v2194) | `agents/` branches accepted by default; Cursor's `Made-with: Cursor` trailer recognised | [CC201](rules.md#cc201) · [CC013](rules.md#cc013) |
| [2.19.3](#v2193) | A quoted `"false"` for a true/false setting refused instead of read as true | [Every option](configuration.md#every-option) |
| [2.19.2](#v2192) | Copilot coding agent recognised; config values of the wrong type refused; commit text printed safely | [CC013](rules.md#cc013) · [Every option](configuration.md#every-option) · [Color and links](example.md#color-and-links) |
| [2.19.1](#v2191) | `develop` accepted by default; stricter merge-subject, fixup, WIP and sign-off checks | [CC201](rules.md#cc201) · [CC001](rules.md#cc001) · [CC009](rules.md#cc009) |
| [2.19.0](#v2190) | Branch descriptions held to the Conventional Branch grammar; Amp, OpenHands, Factory Droid and Jules recognised | [CC201](rules.md#cc201) · [CC013](rules.md#cc013) |
| [2.18.3](#v2183) | `--fix` corrects a message in place; `--branch` reads GitLab, Bitbucket, Azure and Jenkins variables | [Fixing a message in place](example.md#fixing-a-message-in-place) · [Other CI](guides/other-ci.md) |
| [2.18.0](#v2180) | AI disclosure policy: three rules, and the correction written for you | [Policy guides](guides/policies.md#asking-for-disclosure-instead) · [CC014](rules.md#cc014) |
| [2.17.0](#v2170) | Concrete corrections for mechanical slips; a `warn` level per rule | [Reading the JSON](example.md#reading-the-json) · [Report without enforcing](configuration.md#report-a-rule-without-enforcing-it) |
| [2.16.0](#v2160) | Tag name validation, and file size, path and pattern policies | [CC401](rules.md#cc401) · [CC302–CC304](rules.md#push-rules) |
| [2.15.1](#v2151) | Color and rule-ID links appear only where they render; `NO_COLOR` honoured | [Color and links](example.md#color-and-links) |
| [2.15.0](#v2150) | `--rev` names the commit under test; skipped checks are named on stderr | [Command-line recipes](example.md#checking-a-range-of-commits) |
| [2.14.0](#v2140) | CC003 judges imperative mood by a word's form, not by a list of verbs | [CC003](rules.md#cc003) |
| [2.13.1](#v2131) | JSON output reports the checked value for passing checks | [Output for scripts and CI](example.md#output-for-scripts-and-ci) |
| [2.13.0](#v2130) | Stable rule IDs in terminal output and JSON | [Rules reference](rules.md) |
| [2.12.0](#v2120) | Author name and email patterns became configurable | [CC101](rules.md#cc101) · [CC102](rules.md#cc102) |
| [2.11.0](#v2110) | AI attribution policy | [Policy guides](guides/policies.md#ai-attribution) |
| [2.10.0](#v2100) | `dependabot/` and `renovate/` branches accepted by default | [CC201](rules.md#cc201) |
| [2.9.0](#v290) | AI agent branch prefixes accepted by default | [CC201](rules.md#cc201) |
| [2.8.0](#v280) | Custom `message_pattern`; Python 3.9 dropped | [CC001](rules.md#cc001) |
| [2.7.0](#v270) | Force push blocking | [CC301](rules.md#cc301) |
| [2.6.0](#v260) | `--format json` and the Python API; `--compact`, `--no-banner` | [Command-line recipes](example.md#output-for-scripts-and-ci) |
| [2.5.0](#v250) | Organization-wide config with `inherit_from` | [Across an organization](guides/organization.md) |
| [2.0.0](#v200) | Configuration moved from YAML to TOML — breaking | [Migrating from v1](migration.md) |

## v2.31.0 (2027-01-01) { #v2310 }

### Added

* `[pull_request] max_open_per_author` and `max_open_exempt_after_merged`, which the GitHub App reads to cap an author's open pull requests, are no longer reported as unknown settings. ([Open pull requests per author](guides/github-app.md#open-pull-requests-per-author), [#814](https://github.com/commit-check/commit-check/pull/814))

### Fixed

* A commit with an empty author email fails CC102, and one with an empty author name CC101, instead of passing whatever the pattern said. ([CC102](rules.md#cc102), [#807](https://github.com/commit-check/commit-check/pull/807))
* In the `commit-msg` hook, lines that start with `#` are checked when git keeps them, as it does for `git commit -m`, `-F` and `--amend --no-edit`. ([#808](https://github.com/commit-check/commit-check/pull/808))
* In a SHA-256 repository, a push of a new branch or tag passes the force-push check without asking git about a commit that does not exist. ([CC301](rules.md#cc301), [#809](https://github.com/commit-check/commit-check/pull/809))

## v2.30.0 (2026-12-30) { #v2300 }

### Added

* `allow_ai_session_links = false` rejects links to an AI tool's session, such as the `Claude-Session:` trailer, in commits, pull request titles and descriptions. ([CC019](rules.md#cc019), [#792](https://github.com/commit-check/commit-check/pull/792))
* The JSON output carries `fixed_message`, the whole message with every mechanical correction applied. ([Reading the JSON](example.md#reading-the-json), [#796](https://github.com/commit-check/commit-check/pull/796), [#802](https://github.com/commit-check/commit-check/pull/802))

### Changed

* The author email check rejects placeholder addresses by default: `example.com`, `example.net`, `example.org`, `.example`, `.invalid`, `.test` and `localhost`. `author_email_pattern = "^.+@.+$"` brings the old behaviour back. ([CC102](rules.md#cc102), [#793](https://github.com/commit-check/commit-check/pull/793))
* CC101 and CC102 errors say author, not committer. ([#803](https://github.com/commit-check/commit-check/pull/803))

### Fixed

* The subjects Bitbucket and Azure DevOps write for a merged pull request pass, and so does the merge Bitbucket Cloud makes to sync a branch. ([CC001](rules.md#cc001), [#798](https://github.com/commit-check/commit-check/pull/798), [#799](https://github.com/commit-check/commit-check/pull/799))
* A signed commit is read correctly when `log.showSignature` is on. ([#797](https://github.com/commit-check/commit-check/pull/797))
* A message with non-ASCII text is read correctly when git's output is not UTF-8, and a commit whose text is not valid UTF-8 is checked instead of stopping the run. ([#800](https://github.com/commit-check/commit-check/pull/800), [#801](https://github.com/commit-check/commit-check/pull/801))

## v2.29.0 (2026-12-22) { #v2290 }

### Added

* `--rev` takes a range, such as `origin/main..HEAD`, and checks every commit in it. ([Checking a range of commits](example.md#checking-a-range-of-commits), [#787](https://github.com/commit-check/commit-check/pull/787))
* `--print-config` prints the settings and rules in force as JSON, and what set each one. ([Printing the config in force](configuration.md#printing-the-config-in-force), [#788](https://github.com/commit-check/commit-check/pull/788))
* `allow_ai_authors` names the AI tools that may author commits under `disclose` and `require`; the message Copilot opens a pull request with, `Initial plan`, is no longer held to CC001 and CC011. ([CC017](rules.md#cc017), [#786](https://github.com/commit-check/commit-check/pull/786))

### Fixed

* A `Co-authored-by:` line naming someone in `ignore_authors` no longer turns off the AI rules. ([Every option](configuration.md#every-option), [#785](https://github.com/commit-check/commit-check/pull/785))

## v2.28.0 (2026-12-15) { #v2280 }

### Added

* `max_changed_lines` and `ai_max_changed_lines` cap the lines a pull request changes, not counting lock files; `--pr-files` checks them. ([CC505](rules.md#cc505), [#770](https://github.com/commit-check/commit-check/pull/770))

### Fixed

* Branches opened by release-please, Changesets, pre-commit.ci and create-pull-request pass CC201 without `allow_branch_names`. ([CC201](rules.md#cc201), [#772](https://github.com/commit-check/commit-check/pull/772))
* CC013 on an `Assisted-by:` line says where to disclose AI use, not only to remove the line. ([CC013](rules.md#cc013), [#773](https://github.com/commit-check/commit-check/pull/773))
* `Assisted-by: none` no longer puts a pull request under the AI caps of CC504 and CC505. ([CC504](rules.md#cc504), [#774](https://github.com/commit-check/commit-check/pull/774))

## v2.27.0 (2026-12-10) { #v2270 }

### Added

* `max_changed_files` and `ai_max_changed_files` cap the files a pull request changes, with a separate cap for pull requests an AI tool helped write; `--pr-files` checks them, and `commit-check-ci` runs it once a cap is set. ([CC504](rules.md#cc504), [#763](https://github.com/commit-check/commit-check/pull/763))

### Fixed

* CC006 tells a merge by its parents, so a merge with a reworded message no longer passes `allow_merge_commits = false`. ([CC006](rules.md#cc006), [#765](https://github.com/commit-check/commit-check/pull/765))

## v2.26.2 (2026-12-07) { #v2262 }

### Fixed

* A commit message file that is not there exits `2`, instead of checking `HEAD`'s message in its place. ([Exit codes](troubleshoot.md#exit-codes), [#759](https://github.com/commit-check/commit-check/pull/759))
* CC006, CC007 and CC009 reject only the subjects git writes, so "Merge the parser tables" or "Revert the parser change" passes. ([CC006](rules.md#cc006), [CC007](rules.md#cc007), [#759](https://github.com/commit-check/commit-check/pull/759))
* A broken regex in `allow_commit_types`, `allow_branch_types` or `allow_branch_names` names its setting and exits `2`. ([Exit codes](troubleshoot.md#exit-codes), [#759](https://github.com/commit-check/commit-check/pull/759))
* `ignore_authors` finds a co-author in `Co-Authored-By:` as well as `Co-authored-by:`. ([`[commit]`](configuration.md#commit), [#759](https://github.com/commit-check/commit-check/pull/759))
* A `CCHK_*` value that cannot be read exits `2`, and a misspelt `CCHK_*` name gets the unknown-setting notice. ([Environment variables](configuration.md#environment-variables), [#759](https://github.com/commit-check/commit-check/pull/759))

## v2.26.1 (2026-12-04) { #v2261 }

### Fixed

* `--ai-attribution ignore` leaves the AI declaration out of a description check with the other AI rules, so `commit-check-ci` without `pr-body-ai-attribution` no longer fails a description for want of declaration boxes. ([CC501](rules.md#cc501), [#755](https://github.com/commit-check/commit-check/pull/755))

## v2.26.0 (2026-12-04) { #v2260 }

### Added

* `--pr-body` checks a pull request description against every rule a description can meet. ([Checking a pull request description](guides/policies.md#checking-a-pull-request-description), [#750](https://github.com/commit-check/commit-check/pull/750))
* `require_issue_reference` fails a pull request description that names no issue. ([CC502](rules.md#cc502), [#750](https://github.com/commit-check/commit-check/pull/750))
* `description_min_length` fails a pull request description with too few of the author's own words. ([CC503](rules.md#cc503), [#751](https://github.com/commit-check/commit-check/pull/751))
* `ai_attribution = "require"` asks every commit, except merges, reverts and fixups, for `Assisted-by: <tool>` or `Assisted-by: none`; list Dependabot and Renovate in `ignore_authors`. ([CC014](rules.md#cc014), [#749](https://github.com/commit-check/commit-check/pull/749))

## v2.25.0 (2026-11-27) { #v2250 }

### Added

* With `[agent] enabled = true`, `--files` reads the coding agent config files a commit touches (Claude Code, Codex, Gemini CLI, Cursor CLI, GitHub Copilot in VS Code and the Claude Code GitHub Action) and reports MCP servers approved without asking (CC601), API requests sent to another endpoint (CC602), an agent that runs without asking or without a sandbox (CC603), and an agent workflow anyone can start (CC604); `allow_mcp_servers` and `allow_api_endpoints` let named servers and endpoints through. ([Agent config rules](rules.md#agent-config-rules), [#744](https://github.com/commit-check/commit-check/pull/744))

## v2.24.2 (2026-11-24) { #v2242 }

### Added

* The Commit Check pipe for Bitbucket Pipelines: `- pipe: commit-check/commit-check:2.24.2` checks a pull request with no `image` and no install, and every release publishes a pipe of the same version. ([Bitbucket Pipelines](guides/other-ci.md#bitbucket-pipelines), [#736](https://github.com/commit-check/commit-check/pull/736))

## v2.24.1 (2026-11-23) { #v2241 }

### Fixed

* CC002 to CC005 skip the `fixup!`, `squash!` and `amend!` subjects `git commit --fixup` and `--squash` write, so a fixup of a subject that fit the limit passes; CC009 still decides whether they are allowed. ([CC004](rules.md#cc004), [#734](https://github.com/commit-check/commit-check/pull/734))

## v2.24.0 (2026-11-22) { #v2240 }

### Added

* `[commit] body_max_line_length` fails a body line longer than the limit; it is off by default, and lines with a URL, a single word such as a path or a hash, and trailers are not counted, while Chinese, Japanese and Korean lines are. ([CC018](rules.md#cc018), [#730](https://github.com/commit-check/commit-check/pull/730))
* The JSON result and the Python API list settings that are not in force, such as a misspelt key or an `inherit_from` that could not be loaded, in `notices`. ([Reading the JSON](example.md#reading-the-json), [#728](https://github.com/commit-check/commit-check/pull/728))
* Unknown keys in `[pull_request]` are reported, with the closest real name. ([Settings nothing reads](configuration.md#settings-nothing-reads), [#728](https://github.com/commit-check/commit-check/pull/728))

### Changed

* A run with no checks at all reports `skip` instead of `pass`; the exit code stays `0`. ([Python API](guides/python-api.md#the-result), [#728](https://github.com/commit-check/commit-check/pull/728))

## v2.23.1 (2026-11-20) { #v2231 }

### Changed

* When more than one message rule fails, the message is quoted once above the failures, with the lines they point at marked, and each failure names only its rule. One failure, `--compact` and the JSON output are unchanged. ([#719](https://github.com/commit-check/commit-check/pull/719))
* `commit-check` run without a check prints a short intro: the commands to start with, the config file and the docs. ([#718](https://github.com/commit-check/commit-check/pull/718))

### Fixed

* CC001 accepts the `Reapply "..."` subject git writes when a revert is reverted, as it accepts `Revert "..."`; CC004 and CC005 do not measure either, and CC007 covers both. ([CC001](rules.md#cc001), [#724](https://github.com/commit-check/commit-check/pull/724))
* `revert` is a default commit type again, as it was in v1, for a revert written as `revert: ...`. ([Every option](configuration.md#every-option), [#724](https://github.com/commit-check/commit-check/pull/724))

## v2.23.0 (2026-11-19) { #v2230 }

### Added

* `commit-check-ci` checks the merge or pull request a GitLab CI job or Bitbucket Pipelines step runs for: the source branch and every commit the request adds, and with an option each the title, the description, the commits' authors and their files. ([GitLab CI, Bitbucket and Azure Pipelines](guides/other-ci.md), [#714](https://github.com/commit-check/commit-check/pull/714))

### Fixed

* A pull request title or description that fails is headed `Rejected by Commit Check`, not `Commit rejected`: neither is a commit. ([Requiring the template's AI declaration](guides/policies.md#requiring-the-templates-ai-declaration), [#713](https://github.com/commit-check/commit-check/pull/713))

## v2.22.0 (2026-11-18) { #v2220 }

### Added

* `--pr-title` checks a pull or merge request title piped on stdin with the message rules a one-line title can meet: every `--message` rule except a body (CC011), a sign-off (CC012) and an AI author (CC017). ([Merge request title and description](guides/other-ci.md#merge-request-title-and-description), [#709](https://github.com/commit-check/commit-check/pull/709))

### Fixed

* CC202 judges the merge or pull request's own last commit in a Bitbucket pull request step and a GitLab merged results pipeline. Both check out a merge with the target branch, so the rule used to pass there even when the branch was not rebased. ([Bitbucket Pipelines](guides/other-ci.md#bitbucket-pipelines), [#710](https://github.com/commit-check/commit-check/pull/710))

## v2.21.1 (2026-11-18) { #v2211 }

### Fixed

* CC004 and CC005 do not count the ` (#123)` a GitHub squash merge adds to the subject, so a pull request that passed no longer fails on the push that lands it. ([CC004](rules.md#cc004), [#704](https://github.com/commit-check/commit-check/pull/704))
* CC004 and CC005 skip commits by `dependabot[bot]` and `renovate[bot]`, whose subjects are built from package names and versions. ([CC004](rules.md#cc004), [#705](https://github.com/commit-check/commit-check/pull/705))
* A forced push over commits the clone never fetched has every pushed commit checked by the push and file rules, not only its tip. ([Push and file rules](rules.md#push-rules), [#703](https://github.com/commit-check/commit-check/pull/703))

## v2.21.0 (2026-11-16) { #v2210 }

### Added

* CC501 checks that a pull request description ticks exactly one of the AI declaration checkboxes listed in `[pull_request] ai_declaration_checkboxes`. ([CC501](rules.md#cc501), [#699](https://github.com/commit-check/commit-check/pull/699))

### Fixed

* CC014's advice names the trailer to add when the message has no blank line before the AI mark. ([CC014](rules.md#cc014), [#696](https://github.com/commit-check/commit-check/pull/696))

## v2.20.5 (2026-11-11) { #v2205 }

### Changed

* A run takes about half the time to start: the AI signature patterns are compiled when first used. ([#693](https://github.com/commit-check/commit-check/pull/693))
* Releases on PyPI carry provenance attestations. ([#691](https://github.com/commit-check/commit-check/pull/691))

### Fixed

* `--author-name` and `--author-email` check a repository's first commit, instead of being skipped until a commit exists. ([Checking the committer](example.md#checking-the-committer), [#692](https://github.com/commit-check/commit-check/pull/692))
* CC017's advice for a message not yet committed names `author.name` and `author.email` among the settings to unset. ([CC017](rules.md#cc017), [#692](https://github.com/commit-check/commit-check/pull/692))

## v2.20.4 (2026-11-10) { #v2204 }

### Fixed

* `require_body` no longer takes trailers alone, such as the `Signed-off-by:` line from `git commit -s`, for a body. ([CC011](rules.md#cc011), [#689](https://github.com/commit-check/commit-check/pull/689))
* `ignore_authors` written as one string is split on commas, instead of skipping any author whose name is part of it. ([Every option](configuration.md#every-option), [#689](https://github.com/commit-check/commit-check/pull/689))
* `--author-name` and `--author-email` honour `git commit --author` and the `author.name` and `author.email` settings. ([Checking the committer](example.md#checking-the-committer), [#689](https://github.com/commit-check/commit-check/pull/689))

## v2.20.3 (2026-11-10) { #v2203 }

### Added

* An agent skill teaches coding agents to check a message before they commit. ([With AI coding agents](guides/ai-agents.md#tell-the-agent), [#679](https://github.com/commit-check/commit-check/pull/679), [#686](https://github.com/commit-check/commit-check/pull/686))

### Changed

* A failure prints a one-line header and an indented block per check, in place of the ASCII banner. ([Getting started](getting-started.md#2-watch-it-reject-something), [#682](https://github.com/commit-check/commit-check/pull/682))

### Fixed

* CC017 on a message that is not committed yet suggests setting your own `user.name` and `user.email`, not amending. ([CC017](rules.md#cc017), [#685](https://github.com/commit-check/commit-check/pull/685))
* `--ai-attribution-only` with no text piped in passes, instead of judging `HEAD`. ([Guide](guides/policies.md#checking-a-pull-request-description), [#684](https://github.com/commit-check/commit-check/pull/684))

## v2.20.2 (2026-11-08) { #v2202 }

### Changed

* `--ai-only` is renamed `--ai-attribution-only`; the old name still works. ([Guide](guides/policies.md#checking-a-pull-request-description), [#677](https://github.com/commit-check/commit-check/pull/677))

## v2.20.1 (2026-11-08) { #v2201 }

### Added

* `--ai-only` checks a pull request description against your AI policy, without the commit message rules. ([Guide](guides/policies.md#checking-a-pull-request-description), [#673](https://github.com/commit-check/commit-check/pull/673))
* `--format json` lists the AI tools it found in `ai_tools`, even under `ignore`. ([Reading the JSON](example.md#reading-the-json), [#673](https://github.com/commit-check/commit-check/pull/673))
* More AI marks are recognised: Warp, Crush, the Claude Code notice without the emoji, `Reviewed-by:` and similar trailers naming a tool, and Codex, Devin, Jules and Cursor run links. ([CC013](rules.md#cc013), [#672](https://github.com/commit-check/commit-check/pull/672), [#673](https://github.com/commit-check/commit-check/pull/673))

## v2.20.0 (2026-11-08) { #v2200 }

### Breaking

* Python 3.11 or newer is required. On `ubuntu-22.04`, add `actions/setup-python` before the Action. ([GitHub Action](guides/github-actions.md), [#662](https://github.com/commit-check/commit-check/pull/662))

### Added

* A commit authored by an AI tool, such as `claude[bot]`, fails under `forbid` and `disclose`. ([CC017](rules.md#cc017), [#661](https://github.com/commit-check/commit-check/pull/661))
* Continue, Mistral Vibe and Qwen Code are recognised. ([CC013](rules.md#cc013), [#657](https://github.com/commit-check/commit-check/pull/657), [#659](https://github.com/commit-check/commit-check/pull/659))

### Changed

* `subject_max_length = 0` or `subject_min_length = 0` turns that check off. ([CC004](rules.md#cc004), [#660](https://github.com/commit-check/commit-check/pull/660))

### Fixed

* `[commit] require_verified`, read by the GitHub App, no longer warns as an unknown setting. ([#656](https://github.com/commit-check/commit-check/pull/656))

## v2.19.5 (2026-11-04) { #v2195 }

### Fixed

* GitHub merge queue branches (`gh-readonly-queue/…`) pass the branch check by default. ([CC201](rules.md#cc201), [#653](https://github.com/commit-check/commit-check/pull/653))
* aider's default co-author trailer is recognised. ([CC013](rules.md#cc013), [#652](https://github.com/commit-check/commit-check/pull/652))
* When git cannot read the repository, for example "dubious ownership", the run exits 2 instead of passing without checking. ([Exit codes](troubleshoot.md#exit-codes), [#654](https://github.com/commit-check/commit-check/pull/654))

## v2.19.4 (2026-10-29) { #v2194 }

### Changed

* `agents/` branches, made by VS Code's Agents window, pass by default. ([CC201](rules.md#cc201), [#645](https://github.com/commit-check/commit-check/pull/645))

### Fixed

* Cursor's `Made-with: Cursor` trailer is recognised. ([CC013](rules.md#cc013), [#643](https://github.com/commit-check/commit-check/pull/643))

## v2.19.3 (2026-10-21) { #v2193 }

### Fixed

* A quoted true/false value such as `"false"` is a config error (exit 2) instead of being read as true. ([Every option](configuration.md#every-option), [#636](https://github.com/commit-check/commit-check/pull/636))

## v2.19.2 (2026-10-18) { #v2192 }

### Changed

* A setting of the wrong type, such as `subject_max_length = "50"`, is a config error (exit 2) instead of being misread. Check your config when you upgrade. ([Every option](configuration.md#every-option), [#624](https://github.com/commit-check/commit-check/pull/624))
* The rebase check reports a skip, not a pass, when its target branch does not exist. ([CC202](rules.md#cc202), [#617](https://github.com/commit-check/commit-check/pull/617))
* The tag check in a pre-push hook checks the tag name the remote receives. ([CC401](rules.md#cc401), [#615](https://github.com/commit-check/commit-check/pull/615))

### Fixed

* The Copilot coding agent is recognised. ([CC013](rules.md#cc013), [#632](https://github.com/commit-check/commit-check/pull/632))
* Commit text is printed safely: control characters are escaped, and a line starting with `::` can no longer act as a GitHub Actions command. ([Color and links](example.md#color-and-links), [#620](https://github.com/commit-check/commit-check/pull/620))
* Three slow patterns now run in linear time. ([#626](https://github.com/commit-check/commit-check/pull/626))

## v2.19.1 (2026-10-16) { #v2191 }

### Changed

* `develop` passes the branch check by default. ([CC201](rules.md#cc201), [#612](https://github.com/commit-check/commit-check/pull/612))
* Only merge subjects written by git or a forge skip the message rules; `Merge the parser rewrite` is now checked. ([CC001](rules.md#cc001), [#619](https://github.com/commit-check/commit-check/pull/619))
* The `commit-msg` hook drops git's comment lines and the `git commit -v` diff before checking. ([#618](https://github.com/commit-check/commit-check/pull/618))

### Fixed

* `squash!` and `amend!` commits are rejected like `fixup!` when fixup commits are not allowed. ([CC009](rules.md#cc009), [#613](https://github.com/commit-check/commit-check/pull/613))
* Every WIP form is caught, such as `WIP` followed by a tab or a dash. ([CC010](rules.md#cc010), [#616](https://github.com/commit-check/commit-check/pull/616))
* The sign-off check needs a real `Signed-off-by:` trailer with a name and an address. ([CC012](rules.md#cc012), [#621](https://github.com/commit-check/commit-check/pull/621))
* A `word:` prefix skips the case and mood checks only when it is an allowed commit type. ([CC002](rules.md#cc002), [#622](https://github.com/commit-check/commit-check/pull/622))
* Two more AI co-author forms are recognised, including Cursor Agent's. ([CC013](rules.md#cc013), [#623](https://github.com/commit-check/commit-check/pull/623))
* The config file is found when you run from a subdirectory. ([Where the config file lives](configuration.md#where-the-config-file-lives), [#625](https://github.com/commit-check/commit-check/pull/625))
* A parent config from `inherit_from` larger than 1 MiB is skipped. ([Across an organization](guides/organization.md), [#614](https://github.com/commit-check/commit-check/pull/614))

## v2.19.0 (2026-10-14) { #v2190 }

### Added

* `require_description_grammar` also checks the part after `<type>/`, so `feature/Add_Login` fails. ([CC201](rules.md#cc201), [#581](https://github.com/commit-check/commit-check/pull/581))
* Amp, OpenHands, Factory Droid and Jules are recognised. ([CC013](rules.md#cc013), [#606](https://github.com/commit-check/commit-check/pull/606))
* `--format json` says why a check was skipped. ([When a check is skipped](example.md#when-a-check-is-skipped), [#605](https://github.com/commit-check/commit-check/pull/605))

### Fixed

* The `check-tag` hook checks the tags the push sends, not the tags on `HEAD`. ([#603](https://github.com/commit-check/commit-check/pull/603))
* A tag build on GitHub Actions no longer fails the branch check on the tag name. ([#603](https://github.com/commit-check/commit-check/pull/603))

## v2.18.3 (2026-10-07) { #v2183 }

### Added

* `--fix` corrects mechanical slips in the message file, such as `Fix:` to `fix:`. ([Fixing a message in place](example.md#fixing-a-message-in-place), [#594](https://github.com/commit-check/commit-check/pull/594))
* `--branch` reads the branch name on GitLab, Bitbucket, Azure and Jenkins. ([Other CI](guides/other-ci.md), [#600](https://github.com/commit-check/commit-check/pull/600))
* A misspelt setting is reported with the closest real name. ([Settings nothing reads](configuration.md#settings-nothing-reads), [#593](https://github.com/commit-check/commit-check/pull/593))

## v2.18.2 (2026-09-28) { #v2182 }

### Fixed

* With `--message --branch`, piped input is read only as the message. ([#579](https://github.com/commit-check/commit-check/pull/579))
* The force-push check reports a skip, not a pass, when it has nothing to compare. ([CC301](rules.md#cc301), [#591](https://github.com/commit-check/commit-check/pull/591))

## v2.18.1 (2026-09-24) { #v2181 }

### Changed

* Python 3.15 is supported. Thanks [@itzzdev09](https://github.com/itzzdev09). ([#583](https://github.com/commit-check/commit-check/pull/583))

## v2.18.0 (2026-09-13) { #v2180 }

### Added

* `ai_attribution = "disclose"` accepts AI help disclosed with `Assisted-by:` and writes the fix for you. ([Asking for disclosure instead](guides/policies.md#asking-for-disclosure-instead), [#575](https://github.com/commit-check/commit-check/pull/575))
* A failed check names the rejected value, such as "Subject is 96 characters; it must be at most 80". ([#571](https://github.com/commit-check/commit-check/pull/571))
* Spec names in errors are links in terminals that support them. ([#568](https://github.com/commit-check/commit-check/pull/568))

### Changed

* `forbid` also rejects `Assisted-by:` and `Generated-by:` trailers. ([CC013](rules.md#cc013), [#575](https://github.com/commit-check/commit-check/pull/575))

### Fixed

* `main`, `master` and `develop` must match exactly, so `main-backup` fails. ([CC201](rules.md#cc201), [#569](https://github.com/commit-check/commit-check/pull/569))
* Only subjects git writes itself, such as `Merge ` and `fixup! `, skip the message format check. ([CC001](rules.md#cc001), [#569](https://github.com/commit-check/commit-check/pull/569))
* A regex setting that does not compile names the setting and exits 2. ([Exit codes](troubleshoot.md#exit-codes), [#574](https://github.com/commit-check/commit-check/pull/574))
* A config error exits 2 and names the file; `--dry-run` now runs the checks. ([#570](https://github.com/commit-check/commit-check/pull/570))
* An `inherit_from` that cannot be loaded is reported on stderr. ([#569](https://github.com/commit-check/commit-check/pull/569))

## v2.17.0 (2026-09-06) { #v2170 }

### Added

* A failed check gives the exact fix when there is only one, such as `Use "fix: add x"`, also as `fix` in JSON. ([Reading the JSON](example.md#reading-the-json), [#564](https://github.com/commit-check/commit-check/pull/564))
* `warn = [...]` reports a rule without failing the run. ([Report a rule without enforcing it](configuration.md#report-a-rule-without-enforcing-it), [#565](https://github.com/commit-check/commit-check/pull/565))

### Fixed

* The case check no longer reads the first word of a plain subject as a type. ([CC002](rules.md#cc002), [#564](https://github.com/commit-check/commit-check/pull/564))

## v2.16.0 (2026-08-31) { #v2160 }

### Added

* `--tag` checks tag names, SemVer by default. ([CC401](rules.md#cc401), [#559](https://github.com/commit-check/commit-check/pull/559))
* `--files` checks committed file size, forbidden paths and path length. ([CC302–CC304](rules.md#push-rules), [#560](https://github.com/commit-check/commit-check/pull/560))

## v2.15.1 (2026-08-16) { #v2151 }

### Fixed

* Color is printed only to a terminal, and `NO_COLOR` and `FORCE_COLOR` are honoured. Thanks [@larsch](https://github.com/larsch). ([Color and links](example.md#color-and-links), [#551](https://github.com/commit-check/commit-check/pull/551), [#552](https://github.com/commit-check/commit-check/pull/552))

## v2.15.0 (2026-08-13) { #v2150 }

### Added

* `--rev` checks a given commit, with its recorded author. ([Checking a range of commits](example.md#checking-a-range-of-commits), [#544](https://github.com/commit-check/commit-check/pull/544))

### Changed

* Skipped checks are named on stderr instead of passing in silence. ([When a check is skipped](example.md#when-a-check-is-skipped), [#544](https://github.com/commit-check/commit-check/pull/544))
* Only git's own `Merge ` and `fixup! ` prefixes skip the subject rules.

### Fixed

* The CLI no longer hangs in CI when stdin is open but empty. ([#544](https://github.com/commit-check/commit-check/pull/544))

## v2.14.0 (2026-08-12) { #v2140 }

### Changed

* The imperative check rejects only `fixed`, `adding` or `fixes` forms, so any imperative verb passes. ([CC003](rules.md#cc003), [#540](https://github.com/commit-check/commit-check/pull/540))

## v2.13.1 (2026-08-05) { #v2131 }

### Added

* `--format json` shows the checked value for passing checks too. ([#522](https://github.com/commit-check/commit-check/pull/522))

## v2.13.0 (2026-08-04) { #v2130 }

### Added

* Every rule has a stable ID such as `CC003`, shown in the output and the JSON with a docs link. ([Rules reference](rules.md), [#512](https://github.com/commit-check/commit-check/pull/512))
* `docs/`, `ci/`, `test/`, `refactor/`, `build/`, `perf/` and `style/` branches pass by default. ([#505](https://github.com/commit-check/commit-check/pull/505))

### Changed

* Rule IDs are clickable where the terminal supports links. ([#520](https://github.com/commit-check/commit-check/pull/520))
* The docs moved to commit-check.com; `docs.commit-check.com` links redirect. ([#514](https://github.com/commit-check/commit-check/pull/514))

## v2.12.2 (2026-08-01) { #v2122 }

### Fixed

* AI model names with spaces in co-author trailers are recognised. ([#506](https://github.com/commit-check/commit-check/pull/506))
* More imperative verbs are recognised. ([#496](https://github.com/commit-check/commit-check/pull/496))

## v2.12.1 (2026-07-31) { #v2121 }

### Fixed

* No crash when the package version cannot be read. ([#483](https://github.com/commit-check/commit-check/pull/483))

## v2.12.0 (2026-07-24) { #v2120 }

### Added

* `author_name_pattern` and `author_email_pattern` take your own regex. ([CC101](rules.md#cc101), [#459](https://github.com/commit-check/commit-check/pull/459))

### Fixed

* No crash on Chinese Windows. ([#475](https://github.com/commit-check/commit-check/pull/475))
* The author checks read `git config` first, the identity your next commit will use. ([#461](https://github.com/commit-check/commit-check/pull/461))

## v2.11.1 (2026-07-09) { #v2111 }

### Fixed

* `require_signed_off_by` accepts any name and skips authors in `ignore_authors`. ([#462](https://github.com/commit-check/commit-check/pull/462), [#464](https://github.com/commit-check/commit-check/pull/464))

## v2.11.0 (2026-07-06) { #v2110 }

### Added

* `ai_attribution = "forbid"` rejects commits with known AI tool signatures. ([Policy guides](guides/policies.md#ai-attribution), [#456](https://github.com/commit-check/commit-check/pull/456))

### Fixed

* The rebase check no longer takes `main-staging` for `main`. ([#451](https://github.com/commit-check/commit-check/pull/451))

## v2.10.1 (2026-06-30) { #v2101 }

### Fixed

* WIP is detected in any case. ([#448](https://github.com/commit-check/commit-check/pull/448))
* Brackets and other special characters are allowed in a commit description. ([#447](https://github.com/commit-check/commit-check/pull/447))

## v2.10.0 (2026-06-26) { #v2100 }

### Added

* `dependabot/` and `renovate/` branches pass by default. ([#442](https://github.com/commit-check/commit-check/pull/442))

## v2.9.0 (2026-06-22) { #v290 }

### Added

* AI agent branches `ai/`, `claude/`, `codex/`, `copilot/` and `cursor/` pass by default. ([#438](https://github.com/commit-check/commit-check/pull/438))

## v2.8.1 (2026-06-22) { #v281 }

### Added

* Editors autocomplete `cchk.toml` through SchemaStore. ([#433](https://github.com/commit-check/commit-check/pull/433))

## v2.8.0 (2026-06-13) { #v280 }

### Breaking

* Python 3.10 or newer is required. ([#424](https://github.com/commit-check/commit-check/pull/424))

### Added

* `message_pattern` replaces the Conventional Commits check with your own regex. ([CC001](rules.md#cc001), [#427](https://github.com/commit-check/commit-check/pull/427))

## v2.7.1 (2026-06-08) { #v271 }

### Fixed

* `auto` is accepted as an imperative verb. ([#417](https://github.com/commit-check/commit-check/pull/417))

## v2.7.0 (2026-05-16) { #v270 }

### Added

* `--no-force-push` and the `check-no-force-push` hook block force pushes. ([CC301](rules.md#cc301), [#412](https://github.com/commit-check/commit-check/pull/412))
* `validate_push()` runs the same check from Python. ([#412](https://github.com/commit-check/commit-check/pull/412))
* 156 more imperative verbs are recognised. ([#414](https://github.com/commit-check/commit-check/pull/414))

## v2.6.0 (2026-04-20) { #v260 }

### Added

* `--format json` and the Python API, for scripts and AI agents. ([Output for scripts and CI](example.md#output-for-scripts-and-ci), [#396](https://github.com/commit-check/commit-check/pull/396))
* `--compact` prints one line per failure, and `--no-banner` hides the banner. ([#402](https://github.com/commit-check/commit-check/pull/402))

## v2.5.0 (2026-04-03) { #v250 }

### Added

* `inherit_from` loads a shared config from GitHub, a file or an HTTPS URL. ([Across an organization](guides/organization.md))
* `ignore_authors` also skips a commit whose co-author is listed.
* The author checks read `git config` before the last commit.

## v2.0.0 (2025-10-01) { #v200 }

!!! warning

    Breaking release. Read [Migrating from v1](migration.md) before you upgrade.

### Breaking

* The config moved from `.commit-check.yml` to `cchk.toml` or `commit-check.toml`. ([Migrating from v1](migration.md))
* The hooks `check-commit-signoff`, `check-merge-base` and `check-imperative` and the flags `--signoff`, `--merge-base` and `--imperative` are removed. Use the matching `cchk.toml` settings.
* The modules `author.py`, `branch.py`, `commit.py` and `error.py` are removed. ([#280](https://github.com/commit-check/commit-check/pull/280))

## v0.10.2 (2025-08-26) { #v0102 }

Last release before the big v2.0 changes.

## v0.1.0 (2022-11-02) { #v010 }

Initial release of commit-check.
