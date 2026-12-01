# SONiC review reports

Public, revision-pinned AI-assisted review reports for SONiC pull requests.

## This fork

Publish new reports to **pnakka28/sonic-review-reports** using one independent feature branch and
one PR per target PR. Both the report PR base and head belong to this fork; base is `main`.
Do not open report PRs against upstream. Follow [WORKFLOW.md](WORKFLOW.md) for publication,
labels, historical snapshots and human-controlled lifecycle.

The initial migration adds 28 saved snapshots for 24 public target PRs through separate report
PRs, not directly to `main`. Private-source material and raw review artifacts remain local.
Reports are historical copies, not fresh reviews. Inherited report/site links and authorizations
below remain attributable to their original owner; they do not establish this fork's services
or permissions. Recurring discovery/review automation and a fork-specific Pages site are
**not enabled**.

Reports are discussed in pull requests here before anyone decides whether to submit feedback to the target repository. A report's recommendation is not a submitted GitHub review and does not establish CI, image or hardware qualification.

This repository is being piloted. Report analysis and repository-wide documentation are reviewed in separate pull requests.

## How to use a review report

This repository hosts revision-pinned, AI-assisted reviews of SONiC pull requests. A report PR is a place to examine the analysis and improve it before deciding what feedback belongs on the target PR.

A report is evidence to evaluate, not an automatic approval, a substitute for your judgment, or proof that a device/image has been qualified.

### 1. Find the target and read the formatted report

Open the report PR and follow **Read the formatted review report** at the top of its description. GitHub renders the Markdown headings, tables and links there. Use **Files changed** when you want to leave a comment on a particular report line.

Confirm:
- The linked **target PR** is the change you intend to review.
- The report's **reviewed head/base commits** match the scope you care about.
- The report is not marked stale or coverage-incomplete.
- Its validation distinguishes executed tests, inert controls, author-reported results and unverified runtime behavior.

A branch-based reading link follows later report edits. Use a commit permalink when referring to a specific historical version.

### 2. Understand the category and recommendation

- **Focused Review:** a directly requested review.
- **Community Service:** a proactive community review.

These labels describe how the review originated, not its quality, urgency or verdict. Repository setup/documentation PRs are not target review reports.

Read the recommendation together with its evidence and scope limits. Source correctness, CI status, dependency deployment and merge readiness are separate questions. A green checker does not prove every finding is fixed; a failed unrelated job is not automatically a code defect.

Check actual coverage. A reused completed panel plus scoped updates is not a fresh panel on every current byte. Missing review roles or unavailable evaluators must remain explicit.

### 3. Discuss findings using stable IDs

Each issue has an ID unique within the report PR, such as **R1**, **N1**, **Q1** or **S1**. Use that ID in a line comment or conversation comment:

> R1: Does this cleanup path also run after a skip?

> N1: The description is already accurate at the linked revision; can we withdraw this nit?

> R2: Could this be deferred if the affected path is explicitly excluded?

Read each finding's:
- Kind and severity: blocking concern, conditional concern, nit, question or optional suggestion.
- Current disposition: open, fixed, deferred, withdrawn or unresolved.
- Immutable source anchor and relevant caller.
- Condition and additional consequence attributable to the change.
- Evidence and supported-platform assumptions.
- Existing target discussion and author reply.

Challenge the analysis when an assumption, severity or reproduction is wrong. Include a source link, counterexample, test result or supported-scope explanation where possible. A request for clarification should not be mistaken for an instruction to make an unrelated implementation change.

### 4. Review author replies and revisions

The maintainer watches target commits and author responses, as well as questions on the report PR. When new evidence changes a conclusion, the report is revised with a dated entry identifying the response, target commit and reason.

IDs remain stable. Original findings, withdrawals and accepted deferrals remain accessible through the report and commit/discussion history. A discussion being marked resolved is not, by itself, proof that code changed or that its technical concern was accepted.

If the target head advances, treat the report as stale until the changed scope has been checked. Report-only wording edits do not necessarily require another production-code review. Conversely, an old report's successful tests do not qualify a new implementation automatically.

### 5. Use the human-operated action page

The report PR description and its **Reader actions** section link to a page named for the target repository and PR. Each report has its own page and drafts.

When blockers remain, the page offers:
1. A request-changes draft.
2. A question-comment draft without a formal verdict.

When no blockers remain, it offers:
1. A comment draft without approval.
2. An approval-with-comment draft.

On the page:
1. Check the target revision, report backlink and existing discussion.
2. Read and edit the draft to reflect your own judgment.
3. Select **Copy draft and open GitHub**.
4. Paste into the target PR. For a formal review, select **Review changes** and the intended verdict.
5. Review the final text and submit using your own signed-in account and repository permissions.

The page does not log you in, request a token, post automatically, choose a verdict on your behalf or merge anything. If clipboard access is unavailable, copy the selected text manually. Opening a page is not evidence of a submitted review.

Avoid duplicate feedback. If a target thread already raises the same concern, respond there or reference it rather than present the issue as newly discovered. Keep the report backlink so readers can inspect the reasoning and evidence limits. Do not claim another person's acceptance or use an attribution that does not reflect your review.

### 6. Distinguish reviewing the report from reviewing the target

Comments and reviews on the report PR discuss the analysis. A formal review submitted to the target PR expresses your judgment about the implementation. Do not assume one is automatically copied to the other.

Authors cannot formally approve their own GitHub PRs. Other reviewers may review the report normally. The target repository determines who can submit qualifying reviews and which checks/approvals are required.

A favorable report does not override an outstanding human objection, deployment requirement or repository protection rule. Resolve the relevant agreement or evidence question before treating the target as ready to land.

### 7. After the target merges or closes

The report remains open while the target is being worked on. Once the target is merged or closed, the maintainer records its terminal outcome and the final disposition of findings, then archives the report through the report repository's normal review process.

The Markdown report, report PR discussion and commit history remain available. Its temporary action page is removed from the published site because active feedback drafts are no longer needed. Other open reports' pages remain available.

Use the archived reading link for the permanent report. Old action-page links may stop working. A closed or withdrawn target does not mean all findings were fixed; the archive should preserve that distinction.

### What to expect from this pilot

Reports and the site are evolving. Check the PR description for actual publication, coverage and monitoring status. If a link is wrong, a report appears stale or a question has not been addressed, leave a precise comment on the relevant report PR. Do not assume a scheduled monitor has run unless an observation or update is recorded.

## Report labels

Labels distinguish review origin, current workflow state, and verified feedback. A label is not an automatic target verdict or permission to merge.

The versioned [label catalog](.github/labels.json) defines the review labels and their colors.
These labels belong to this report fork, not the target repositories. Label creation does not
enable automatic classification or monitoring.

### Category
- **Focused Review:** directly requested review.
- **Community Service:** proactive community-service review.

Keep one category per report. Metadata and documentation PRs are not target reports.

### Workflow state
Keep exactly one current state on each report PR; preserve the detailed reason in its body.

| Label | Meaning |
|---|---|
| Awaiting Reviewer | Report ready for human review. |
| Needs Report Update | Target revision or new evidence needs reconciliation. |
| Waiting Author Response | Feedback submitted; waiting for explanation or correction. |
| Waiting CI | Source review cleared; remaining CI readiness gate. |
| Waiting External Review | External reviewer agreement or repository landing decision remains; the body identifies the gate. |
| Ready to Archive | Target terminal; report archival and page/branch cleanup are due. |
| Archived | Report archived and its action page/branch cleanup verified. |

### Verified target feedback
These describe feedback submitted through this fork operator's account, not merely drafted recommendations or another reviewer's approval. Record the feedback URL, target SHA and submission time in the report PR body.

- **Target Approved:** latest effective formal review by this operator is a verified APPROVED review.
- **Target Changes Requested:** latest effective formal review by this operator is a verified REQUEST_CHANGES review.
- **Target Commented:** verified comment or comment-only review submitted in this review cycle.
- **Feedback Not Submitted:** verified that this review cycle has not submitted target feedback; drafts do not count.
- **Merged Without Our Approval:** the target merged without a verified approval from the maintainer's account before landing. This does not prove the report was ignored or unused; comments and other reviewers may still have informed the decision.

Keep at most one of `Target Approved` and `Target Changes Requested`, using the latest effective
formal review, including dismissals. `Target Commented` may coexist with either. Remove
`Feedback Not Submitted` when feedback is submitted. An old receipt does not approve a new head;
retain the receipt's SHA and mark the report for update when source advances. Leave feedback
labels unset when submission status is unknown.

### Findings

| Label | Meaning |
|---|---|
| Blocking Findings | Confirmed blockers in the currently reviewed scope. |
| Non-blocking Findings | Optional nits, questions or suggestions in that scope. |
| No Blocking Findings | No blockers found in reviewed scope; not automatic approval or complete coverage. |

`Blocking Findings` and `No Blocking Findings` are mutually exclusive. `Non-blocking Findings`
can accompany either: a report can have both blockers and nits, or only nits. Unreviewed and
stale snapshots do not establish any current findings label. Preserve previous issue dispositions
in the report when removing superseded labels. `Coverage Incomplete` remains independent.

### Target CI

Keep exactly one CI label after triage, including `CI Not Verified` when evidence is unavailable.
These describe the target PR, not the report repository's checks. Record the observed target SHA,
check scope and observation time in the report PR body.

| Label | Meaning |
|---|---|
| CI Green | All expected tracked checks have acceptable conclusions at the recorded current target head. |
| CI Pending | Tracked checks are queued/running and none is known to have failed. |
| CI Failed | A tracked check failed, was cancelled, timed out or needs action; document cause and pending checks. |
| CI Not Verified | Head changed, query failed, checks were not inspected, or expected checks are missing. |

Use `CI Failed` over `CI Pending` when failures and pending checks coexist. Accept neutral/skipped
checks only where target policy permits; a skipped suite is not runtime validation. API failures
and missing checks are not green CI. On a head change, replace the previous CI label with
`CI Not Verified` until rechecked, and record any observation error visibly.

`CI Green` can coexist with `Blocking Findings` or `Waiting Author Response`. `Waiting CI` is a
workflow state only when source review has cleared and CI is the remaining gate; it is not a
synonym for `CI Pending`. Green CI never establishes source approval or hardware qualification.

### Attention
- **Coverage Incomplete:** required review coverage is missing or partial.

Stale historical findings are not automatically current blockers. Categories do not change when states change. Label updates remove superseded state labels and preserve unrelated labels; this fork has no automatic monitor.

### Historical archival

New actionable report intake normally excludes already-terminal targets. An existing historical report can be explicitly retained and merged as an archive, with no live target-action page. The original reasoning, previous closure/reopening decisions and terminal outcome remain recorded; archival does not certify every finding was fixed.

### Fork indexing labels

- **repo:\<repository\>:** target repository, such as `repo:sonic-mgmt`.
- **Historical Import:** a saved historical report, not a fresh review.

These are orthogonal to category and workflow state. Do not infer current blocking findings
or submitted target feedback from a historical recommendation.
