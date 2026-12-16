---
name: my-review-ai-feedback
description: Checks AI review findings against a plan or code change. Reports which claims hold, which are refuted, what remains unverified and who owns each decision. Use when the user invokes /my-review-ai-feedback or $my-review-ai-feedback.
metadata:
  short-description: "Deciding what to do about reviews written by AI agents. Checks each finding against the code or plan, and says whose decision each one is."
  example: "/my-review-ai-feedback reviews.md"
disable-model-invocation: true
---

# Evaluate AI review feedback

Evaluate reviews of an implementation plan, project plan or code change. Explain the consequences to the engineer and give the implementer enough detail to act on the decision.

**The reviews.** If the user gave file paths, read the reviews from them. If they pasted or forwarded reviews, now or earlier in this session, use those. With none, ask.

**Share the assessment before making changes.** For a review-only request, stop there. Edit only if the current task authorizes implementation and any decisions or approvals needed for that edit are settled. If an orchestrator requested recommendations, return them and wait for its decision.

## Separate correctness from scope

Verify each claim independently. Effort cannot refute a defect, and a confident reviewer can be wrong. Recommend the technically sound fix. The engineer decides whether to change scope, reorder milestones or ship a user-facing improvement before an internal redesign. Explain the consequences of deferring a fix.

## Check every point

Before forming an opinion on a finding, check it against the actual code or plan. Read the code path or plan section it refers to, and cite it. For a claimed bug, show it where you can: a failing input, a one-off command, a single test, or a short script. Don't run the test suite, linters, or type checkers. Each finding's assessment then starts with one of:

- **Confirmed:** the evidence shows the reviewer is right.
- **Refuted:** the evidence shows the reviewer is wrong. Say what shows it.
- **Couldn't check:** say what would settle it. Never drop a finding because you couldn't check it.

## More than one review

If you're given several reviews, for example from two tools:

- Merge duplicate findings, name the reviewers who raised each one and check their assumptions against the evidence.
- Where reviewers disagree, say so, and say which side the evidence supports.

## Who owns the decision

Tag every finding:

- **Agent's call.** Make the technical recommendation yourself when it follows from correctness or consistency with the codebase. For example, replace repeated state updates with one idempotent helper. Choosing the fix does not authorize an edit.
- **Engineer's call:** affects what the system does, what users experience, what's in scope, or when it ships. There's a recommendation, but the call belongs to the engineer because it's a product or priority judgment, not a purely technical one. For example: surface parser warnings in the UI now, or defer them to a later milestone. A fix that would break existing callers, stored data, or a public API is always the engineer's call.

If a finding involves both a technical fix and a scope or user-facing decision, tag it **Engineer's call**. Explain the decision the engineer owns and specify the technical fix. A purely technical choice stays the agent's even for a large change.

## Output format

For several decisions, start with a table. Put decisions the engineer needs to make first.

| Topic | Category | Owner | Assessment | Recommendation |
|---|---|---|---|---|
| Showing parser warnings would change what users see. | Design | Engineer | Confirmed | DISCUSS |
| Reopening a project duplicates conversations. | Correctness | Agent | Confirmed | ACCEPT |

For one decision, omit the table. Give the same information in the finding. Use ACCEPT, REJECT, MODIFY or DISCUSS for the recommendation.

Give each distinct issue one section. Start with the assessment and the consequence for the user or system. Cite the code or plan, the evidence and any disagreement about severity. Explain the recommendation and any choice the engineer faces, including what happens if the fix waits.

- For an accepted or modified finding, specify the files and functions or plan milestones that would change. Describe the tests or evidence of completion that would distinguish the correct behavior from the defect.
- For a refuted claim, show what disproves it. A refutation needs no fix or test plan.
- For a claim you couldn't check, name the missing evidence and any question that has to be answered before implementation.

Categories:

- **correctness:** bugs, wrong behavior, logic errors.
- **design:** architecture, patterns, abstractions, API shape, milestone structure.
- **cleanup:** naming, style, dead code, simplification.
- **testing:** missing tests, test quality, coverage gaps, weak evidence of done.
- **security:** vulnerabilities, input validation, auth, data exposure.
- **performance:** efficiency, unnecessary work, scaling.
- **other:** doesn't fit the above.

For any rejection, explain why the suggestion would not improve the design or identify the explicit scope decision. Keep rejected findings and reasons for the [follow-up review brief](../my-review-followup/SKILL.md). Reopen a settled decision only if new evidence invalidates it.
