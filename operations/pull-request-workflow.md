# Pull request workflow

**Status: Proposed operating guidance.** GitHub settings described below are recommendations for a maintainer to review and configure; this document does not change repository settings.

Pull requests make changes reviewable and keep `main` as the integration branch. They are also a place to check that public explanations remain evidence-based and distinct from raw research.

## Contribution flow

1. **Orient.** Read the [contributor guide](../CONTRIBUTING.md), [project status](../docs/project-status.md), and any relevant research or decision records. Open an issue first for a substantial or direction-setting change so its scope can be discussed.
2. **Branch.** Start from an up-to-date `origin/main`. Use a focused branch named `docs/<short-name>`, `fix/<short-name>`, `feat/<short-name>`, or `chore/<short-name>`.
3. **Make a focused change.** Keep research, proposals, accepted decisions, and public claims distinct. Preserve useful original material and update affected indexes and links.
4. **Verify.** Review the diff and run relevant checks. This repository currently has no automated test suite or configured CI checks; for documentation-only changes, inspect links, wording, and formatting manually and say that no automated checks apply. Do not report checks that were not run.
5. **Open a PR.** Target `main`, use the repository PR template, summarize the purpose and scope, list checks and results, and state limitations or unresolved questions. Mark work as a draft if it is not ready for review.
6. **Review.** A maintainer checks scope, evidence, privacy, links, and verification. Resolve review conversations and update the same branch. Contributors should not approve their own PR.
7. **Merge.** Merge only after review is complete, required conversations are resolved, and applicable checks pass. Choose the repository's enabled merge method. Delete the feature branch after merge when it is no longer needed.
8. **Close the loop.** Update the relevant project status, decision record, or work log for substantial changes. Keep follow-up work in a separate issue or PR when it is not required for this change.

## Proposed `main` rules

These are candidate settings, not accepted governance decisions. A maintainer should confirm reviewer availability and merge preferences before enabling enforcement.

In **Repository Settings → Rules → Rulesets**, create an active branch ruleset targeting `main`. Consider enabling:

- **Require a pull request before merging**, so changes are reviewed on a PR rather than pushed directly.
- **Require conversation resolution**, so review threads are addressed before merge.
- **Block force pushes** and **restrict deletions** for the integration branch.
- **Require one approval** only when another eligible maintainer can review. Do not require an approval that the current maintainer cannot obtain; first establish reviewer coverage. Contributors must still use PRs.
- **Require status checks** only after the repository has reliable CI checks with stable names. There are no configured checks today, so requiring checks now could block every PR.

Decide separately whether administrators may bypass the rules and which merge method(s) to allow. Keep these settings visible to maintainers and revisit them as the contributor and CI setup changes. GitHub settings cannot be verified from this repository alone.

## Possible enhancements

1. **Add lightweight CI when a repeatable check is selected.** Start with Markdown/link validation and an HTML check appropriate for the static page; make checks non-flaky before requiring them in the ruleset.
2. **Add `CODEOWNERS` if review ownership becomes clear.** Avoid assigning unconfirmed or inactive reviewers.
3. **Add issue forms or labels if contribution volume grows.** Keep the reporting path simple while the project is small.
4. **Revisit review requirements as maintainers join.** A second reviewer makes approval rules useful without creating a single-person merge bottleneck.

These are proposals for maintainability, not evidence that a production product or automated quality gate exists.
