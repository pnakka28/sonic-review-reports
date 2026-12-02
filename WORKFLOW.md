# Fork-only report workflow

## Scope and ownership

This checkout publishes to **pnakka28/sonic-review-reports**. Both the base and head of a report PR
belong to that fork, with base `main`. Never push to or open a report PR against
`yxieca/sonic-review-reports` or a target `sonic-net` repository.

Inherited reports, drafts and documentation retain their original attribution and history.
Their report links, Pages links, monitoring arrangements and authorizations do not become this
fork's links, infrastructure or permissions. In particular, no inherited permission to merge a
report or act through another person's account applies here.

Report publication is separate from target feedback. Neither a favorable report nor a report PR
authorizes target comments, formal reviews, approvals, merges, device changes or recurring model usage.
The operator submits any target approval manually under the target repository's rules.

## Layout

- `reports/<repository>/<target-number>.md`: explanatory report for one target PR.
- `templates/REVIEW_REPORT.md`: source-review template; fill with actual evidence, never invented roles.
- `.github/PULL_REQUEST_TEMPLATE.md`: report discussion and lifecycle checklist.
- `action-drafts/` and `docs/`: inherited content; not an enabled fork-specific action service.
- `tools/bind_report_pr.py`: legacy upstream-pilot-only helper, not a publisher for this fork.

Raw prompts, independent reviewer transcripts, complete source patches, private work items,
credentials, private inventories, internal hosts, absolute workstation paths and nonpublic
build/runtime evidence remain outside public commits. Inspect every report separately before
publication; a clean keyword scan alone does not establish that content is public.

## Creating and revising a report PR

1. Verify the target URL is public and the report belongs to the intended repository/PR.
   Record reviewed head/base, review date, actual participants, executed validation and limits.
   Current target metadata is a separate observation, not a substitute for missing historical pins.
2. Verify a clean checkout, authenticated fork access, and the exact push URL. Do not change the
   globally active account in a shared environment. Use the existing authorized account without
   printing or storing its token.
3. Check all existing report PRs for the target before creating anything. Reuse an existing report
   branch for later revisions; do not replace discussion with duplicate report PRs.
4. Create an independent feature branch from fork `main`, not another report branch.
   Convention: `reviews/<repository>-pr-<number>`. Historical migration branches add `-import`.
5. Add only the intended report. Preserve stable finding IDs and dated dispositions. Keep source
   recommendations, CI/deployment gates and actual submitted feedback distinct.
6. Screen the content for public suitability and validate the staged scope and Markdown links.
   Run `git diff --cached --check`; do not stage unrelated work.
7. Obtain user authorization for the commit and fork push. Use a signed-off commit such as
   `[reports/sonic-mgmt]: Add review for PR 12345`, plus the required co-author trailer.
   Never commit on `main`, amend existing commits or force-push without explicit authorization.
8. Reverify the push destination immediately before pushing. Use explicit `gh --repo`, `--base`
   and `--head`; do not rely on GitHub CLI's upstream inference.
9. Verify the created PR's repository, base, head, commit, file scope and labels through GitHub.
   Include a rendered-report link in the PR body. Use ordinary commits for corrections and retain
   historical findings, withdrawals, disagreements and actual author responses.

Example for an already reviewed and authorized report branch (Windows cmd.exe):

```cmd
git remote get-url --push origin
git push -u origin reviews/sonic-mgmt-pr-12345
gh pr create --repo pnakka28/sonic-review-reports --base main --head reviews/sonic-mgmt-pr-12345 --title "Focused Review: sonic-mgmt PR 12345" --body-file report-pr-body.md
```

Only push when `origin` resolves exclusively to
`https://github.com/pnakka28/sonic-review-reports.git`. Never accept a similarly named upstream
remote as a publication destination.

## Target references (no backlinks)

GitHub adds a "mentioned this pull request" event to a target PR whenever a report PR body,
report PR comment or pushed commit message references it. Reports must not create those events.

- Identify the target in plain text only, for example `sonic-net/sonic-mgmt` PR `12345`.
  Keep the repository and number in code spans or separated by the word "PR".
- Never write a target PR, Files-changed, review-thread or comment URL
  (`https://github.com/<owner>/<repo>/pull/<n>...`) in report PR titles, bodies, comments,
  commit messages or report files.
- Never write `<owner>/<repo>#<n>`, `#<n>` or `GH-<n>` for target PRs or issues. In this fork a
  bare `#<n>` refers to a fork PR, so use it only for genuine report-PR references.
- Refer to existing target discussion by file, line, author and comment ID in plain text, for
  example "thread on `scripts/portstat:187` (comment `r4699198285`)".
- Immutable source links to a pinned commit are allowed and required for grounding, such as
  `https://github.com/sonic-net/sonic-utilities/blob/<full-sha>/<path>#L10-L20`. These
  reference files, not the PR, so they do not create a PR mention.
- Before pushing or editing a PR body, search the staged report, PR body and commit message for
  `/pull/[0-9]`, `/issues/[0-9]` and `[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+#[0-9]`. Any match that
  points at a target repository must be rewritten before publication.

Existing reports published before this rule are left unchanged unless separately requested.
Rewriting their history or PR bodies would not remove events that GitHub already recorded.

## Labels

Apply exactly one origin category and exactly one workflow-state label from the taxonomy in
[README.md](README.md#report-labels). Preserve unrelated labels when changing state.
The versioned catalog is [.github/labels.json](.github/labels.json); add or reconcile definitions
in this fork only. Do not delete unrelated repository labels or mutate target labels.

- `Focused Review`: directly requested review.
- `Community Service`: proactive review, only when that is the actual origin.
- `repo:<repository>`: source repository, not the report repository.
- `Historical Import`: an explanatory copy of a previously saved review, not a new review.
- `Coverage Incomplete`: required current review coverage is missing or not established.

Historical imports for open targets start at `Needs Report Update`, even if an old snapshot says
LGTM or CI green. Terminal targets start at `Ready to Archive`, not `Archived`: publication does
not complete human review, archival merge or cleanup.

Do not apply `Blocking Findings` merely because a stale snapshot once reported blockers. Apply
`Target Approved`, `Target Changes Requested` or `Target Commented` only after verifying actual
feedback submitted by this fork's operator; a saved recommendation or another person's review is
not a submission receipt.

For each new report or substantive update:

1. Select the workflow state separately from findings and CI. `Waiting Author Response` requires
   submitted feedback and an actual outstanding response; `Waiting CI` requires cleared source
   review with CI as the remaining gate.
2. Apply `Blocking Findings` or `No Blocking Findings` only for actually reviewed, current scope,
   never both. Add `Non-blocking Findings` if optional comments also exist. Keep
   `Coverage Incomplete` when required review coverage is missing, even if no blockers were found.
3. Use exactly one of `CI Green`, `CI Pending`, `CI Failed` or `CI Not Verified` after triage.
   Record target SHA, check scope, observation time and any read error in the PR body.
   A failure takes precedence over pending checks; missing/unknown checks cannot produce green.
4. On target-head advancement, use `Needs Report Update`, clear unsupported current findings
   labels, and replace the old CI label with `CI Not Verified` until rechecked. Retain the old
   evidence and issue history in the report rather than silently deleting it.
5. Apply feedback labels only with operator-specific receipts. Keep at most one of
   `Target Approved` and `Target Changes Requested`, reflecting the latest effective formal
   review; remove a dismissed state when no effective review remains. `Target Commented` may
   coexist with either. `Feedback Not Submitted` requires verified absence for this review cycle
   and is removed when feedback is submitted. Unknown submission status stays unlabeled.

Example: a report with blockers and nits, passing target checks and submitted questions can have
`Focused Review`, `Waiting Author Response`, `Blocking Findings`, `Non-blocking Findings`,
`CI Green`, `Target Commented` and its `repo:` label simultaneously. No approval is implied.

Existing historical imports are not automatically reclassified when definitions are added.
There is no scheduled label updater; each change requires evidence-based manual/assisted triage.

## Historical migration

The initial batch preserves 28 saved snapshots covering 24 public target PRs in 24 independent
report PRs. Multiple snapshots for the same target remain together, with original filenames,
SHA-256 provenance, revision metadata and snapshot-scoped finding IDs.

The observed target states were seven open, fifteen merged and two closed. These are metadata
observations at migration, not continuously monitored state. A private-source report was kept
local and not published. Public copies disclose removed private context and omitted raw material.

No fresh source panel, CI execution, device qualification or current finding adjudication was
performed by copying these reports. A target merging does not prove that historical findings
were fixed. Missing source anchors or incomplete panels remain explicit.

## Reader actions and lifecycle

Use the report PR to question findings and preserve evidence-based corrections. Before current
target feedback, reconcile the head/base, source anchors, current discussion, coverage and CI.
Historical target links are navigation only, not actionable drafts.

This fork has not deployed its own Pages site or live reader-action pages. Do not substitute its
owner into inherited site links or claim publication without verifying it. No token collection,
automatic feedback, one-click verdict or merge action is provided.

After target merge/closure, record terminal state and known issue outcomes. Human review and a
separately authorized fork report merge may archive the report. Do not merge a target PR, delete
branches, remove pages or claim cleanup completed merely because the target became terminal.

## Automation status

**Deferred: no recurring review job, hosted workflow or monitoring service is enabled by this change.**
The upstream assistant/backlog watcher is not configured for this fork.

Before enabling automation, agree on the runner, cadence, allowed repositories, authenticated
review-request identity (including team requests), model/usage budget and failure notification.
Discovery must use the explicit repository allowlist and actual review requests, not every open
PR. Deduplicate by target and reviewed head; distinguish changed heads from report-only edits.

Any later implementation must keep public metadata reads separate from untrusted PR content
and executable code, avoid exposing publishing credentials to source-controlled commands,
publish only to this fork, retain visible partial-failure state, and leave target feedback and
approvals under human control. Those are design constraints, not claims that a scheduler exists.
