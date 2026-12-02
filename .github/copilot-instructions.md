# Review report repository constraints

- This repository's publication destination is `pnakka28/sonic-review-reports`. Read `WORKFLOW.md`
  before publication. Both PR base and head must belong to this fork, with base `main`.
- Never push or open report PRs against upstream or a target `sonic-net` repository.
- Keep one independent feature branch and one report PR per target PR. Reuse that branch for
  revisions; never discard discussion by creating a replacement PR.
- Never link or auto-reference target PRs/issues anywhere you publish (PR titles, bodies, comments,
  commit messages, report files): no `https://github.com/<owner>/<repo>/pull/...` URLs, no
  `owner/repo#N`, no target `#N`. GitHub records these as "mentioned this pull request" on the
  target. Use plain text such as `sonic-net/sonic-mgmt` PR `12345`; pinned blob/commit source links
  are allowed. See WORKFLOW "Target references". Existing reports are left as published.
- Keep reports under `reports/<repository>/<target-number>.md`. Preserve actual head/base pins,
  dates, participants, validation limits, stable IDs and dated disposition history.
- Apply one origin category, one workflow state and the target repository label. Historical
  copies are not fresh reviews or evidence of current blocking findings or submitted feedback.
- Do not publish private-source reports, work items, inventories, credentials, internal hosts,
  workstation paths, raw prompts, reviewer transcripts or complete source patches.
- Publishing a report PR requires user authorization. It never authorizes target feedback,
  approvals, merges, device changes, recurring jobs, force-pushes or branch deletion.
- Inherited site links, monitoring and authorizations belong to their original owner. No
  fork-specific Pages deployment or recurring review service is enabled by these instructions.
- Do not use the inherited `tools/bind_report_pr.py` for fork reports; it is upstream-pilot-only.
- Validate the intended staged files with `git diff --cached --check`, screen each report for
  public suitability and verify the actual remote PR's repository, revisions, files and labels.
- Keep workflow/documentation changes separate from individual target-report PRs.
