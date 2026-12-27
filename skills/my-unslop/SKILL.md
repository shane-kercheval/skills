---
name: my-unslop
description: Rewrites the messages the agent has written since the user's previous message, using the editing method in my-edit-prose. Use when the user invokes /my-unslop or $my-unslop.
metadata:
  short-description: "The agent's latest messages are hard to follow or break the writing rules. Rewrites every message it sent since the user's previous message as one reply."
  example: "/my-unslop"
disable-model-invocation: true
---

# Unslop

The user could not easily follow what you just wrote, or it broke their writing rules. Read [my-edit-prose](../my-edit-prose/SKILL.md) and follow it to rewrite your messages.

Rewrite every message you sent between the user's previous message and this request, and return the result as one reply. Keep what the user still needs, such as each finding, decision, recommendation, question and completed action. Where a later message corrects or replaces an earlier one, give only what the later one says.

Words after the skill's name are instructions for the rewrite, such as "shorter". If the user pasted text or named a file there, edit that text instead of your messages.
