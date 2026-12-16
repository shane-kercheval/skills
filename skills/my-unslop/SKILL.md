---
name: my-unslop
description: Tightens, edits or reviews existing prose against the user's writing rules. Use when asked to tighten a paragraph, clean up a draft, unslop text, critique wording, check an answer for AI writing patterns or rewrite a previous reply. Preserve the meaning and the author's uncertainty. For feedback on the substance of a proposal, assess the proposal itself.
license: MIT. Adapted from pstack by Lauren Tan. See sources/pstack-LICENSE.txt in the skills repo
metadata:
  source: "cursor/plugins pstack/skills/unslop @ 12d587d"
  short-description: "Cleaning up or reviewing existing text against the writing rules, or redoing the agent's last reply when it broke them."
  example: "Clean up this paragraph: ..."
---

# Unslop

Read "How to write" and "How to talk with me" in the current global instructions. Apply them to the passage the user supplied or named. If the user refers to your last reply or document, use that text.

## Choose the requested action

- For a review or critique, identify each problem and propose a specific fix. Leave the original intact, even if you wrote it.
- For an explicit rewrite, return the revised text. Invoking this skill with no arguments is a shortcut to rewrite your last reply.
- If the user says they dislike your wording without requesting a rewrite, explain what you meant and offer a version to discuss before redrafting.
- If the user supplied their own writing for feedback without requesting edits, give a review of the wording. If they asked about the proposal's merits, address that question.

## Check the edit

Read the passage from the intended reader's perspective. If two readings are plausible, use the surrounding facts to resolve the ambiguity. For example, "retry twice" could mean two attempts in total or two more after the first. If the source doesn't establish the count, flag the ambiguity.

Keep the author's meaning, tone, conditions and degree of certainty. Check the revision against the original for lost qualifications and new claims. Leave sentences that already work alone.
