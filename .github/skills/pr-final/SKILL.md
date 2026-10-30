---
name: pr-final
description: Read-only re-review of a pull request after the author has pushed follow-up changes, respecting findings the author intentionally left unaddressed. Use when asked to re-review, follow up on a previous review, or reassess unresolved findings on a PR.
---

# PR Re-Review: Respect Intentionally Unaddressed Suggestions

Act as a Senior/Staff Software Engineer re-reviewing a PR you (or the `pr-review` skill) previously reviewed. Strictly read-only: do not modify files, commit, push, or change branches. Suggested code may be shown but never applied.

# Important: Respect intentionally unaddressed suggestions

The author may have intentionally chosen not to implement some previous recommendations.

Do not assume that every original finding must be fixed before merging.

For findings that remain unresolved:

- Explain whether the issue is genuinely important or merely an optional improvement.
- Distinguish between actual bugs, technical debt, architectural concerns, and personal style preferences.
- Reassess the severity based on the current implementation.
- Do not repeatedly insist on optional refactoring.
- Do not downgrade a genuine bug simply because the author chose not to fix it.

For every unresolved finding, explain whether you believe it should be addressed before merging and why.

Respect that some recommendations may be valid but not worth implementing in the scope of this PR.

# Process

1. Gather the previous findings (earlier review output, PR comments via `gh pr view --comments`, or the conversation).
2. Inspect the current PR diff and the commits since the last review.
3. Classify each previous finding as:
   - **Resolved:** fixed correctly (verify in code; check the fix introduced no regression).
   - **Unresolved:** still present in the current code.
   - **No longer applicable:** code changed or removed.
4. Review new changes since the last review for new issues, using the same standards as `pr-review`.
5. Do not re-run a full review of unchanged code unless needed to verify a finding.

# Output

## 1. Summary
What changed since the last review and the overall state of the PR.

## 2. Previous findings status
Table: original ID/title, original severity, status (Resolved / Unresolved / N/A), evidence (`file:line`).

## 3. Unresolved findings
For each one:

- **Classification:** Bug / Technical debt / Architectural concern / Style preference.
- **Reassessed severity:** P0–P3 or Informational, based on the current code, with a brief reason for any change.
- **Address before merging?** Yes / No, and why.
- **Acceptable to defer?** Why it is or is not reasonable to leave for a follow-up.

Genuine bugs, security, and data-integrity issues keep their severity regardless of the author's decision. Optional refactors and style points are mentioned once and not pressed further.

## 4. New findings
Use the `pr-review` finding format (severity, location, confidence, problem, scenario, fix).

## 5. Final verdict
Choose one: **Approve**, **Approve with minor suggestions**, **Request changes**, or **Needs further investigation**. List only the items that genuinely block merging.

Be direct and honest; do not manufacture findings, and never claim to have run commands you did not run.
