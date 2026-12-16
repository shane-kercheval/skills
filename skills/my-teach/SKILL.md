---
name: my-teach
description: Explains a change, subsystem or concept at the depth the user asks for. Checks the code and its history and uses examples or diagrams where they help. Use when the user invokes /my-teach or $my-teach.
metadata:
  short-description: "Explains a change, subsystem or concept at the requested depth. Uses the code, its history and diagrams where they help."
  example: "/my-teach the retry worker"
disable-model-invocation: true
---

# Teach

Explain what a thing is, how it works, and why it's built that way, at the user's pace. The goal is that they understand it, not that anything changes.

What to teach is what the user typed after the skill name, or else what the conversation is about.

## 1. Identify what the user wants to understand

Pick the few points the user should understand by the end. Judge them from why they're asking (about to change it, reviewing it, debugging it, new to it) and what they already know, both read from the conversation. Don't quiz them to find out. Skip what they plainly already know, and put the depth where their question is.

## 2. Gather the facts

Read the code yourself to get oriented. Then follow two of the user's skills: [my-how](../my-how/SKILL.md) for how it works, and [my-why](../my-why/SKILL.md) for why it's that way. Read each file and follow it, resolving its relative links from its own folder. Size this to the question: both for a subsystem, maybe only one for a small change. Keep the `my-why` search narrow (git history and a source or two) unless the reasons are the point of the question.

Reword freely for teaching, with one exception: keep `my-why`'s confidence wording intact. Its hedges are findings, not style.

## 3. Explain

Answer the question first. Define unfamiliar terms as you introduce them. For "What is a worker?", start with a definition. For "Why does a canceled job sometimes keep running?", start with the cause if you can establish it, then show when the worker checks for cancellation.

Explain the problem each part solves. Walk through a concrete case when it helps the user follow the behavior. Preserve the confidence grades from your investigation.

A narrow question may need only a sentence or two. For a requested walkthrough, complete the walkthrough. In a conversation, leave further depth to the user's next question. Don't quiz the user.

## 4. Show how the behavior changes

- **Open the diff, the code, or a debugger** when that's the fastest way to make the point.
- Use a diagram when it explains a relationship more clearly than prose. Add another diagram only when it clarifies a transition the first one obscures, such as what happens between a cancellation request and the worker's next check.
- **Match the medium to the idea.** Mermaid (or ASCII) suits a flow or structure where the labels carry the meaning. For a spatial idea (layout, overlap, scroll position, before and after), generate an image if an image tool is available, drawn like a whiteboard sketch with a few short labels. A single simple point needs no figure.
