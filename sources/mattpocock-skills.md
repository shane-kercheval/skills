# mattpocock/skills

- Repo: https://github.com/mattpocock/skills
- Skills path: `skills/`, in five folders: `engineering/` and `productivity/` (the ones his plugin ships), `in-progress/` (beta), `misc/` (rarely used), and `deprecated/` (empty at this commit).
- Author: Matt Pocock. Built for Claude Code, with Codex metadata beside every skill. Examples are in TypeScript. MIT license.
- Last reviewed commit: `6f7f7831a625f040a8e06a0e7954826b87ce775a` (2026-11-25, "Merge pull request #1485 from mattpocock/glossary-bold-terms")
- Last reviewed on: 2026-11-25. The user made the decisions below between 2026-11-26 and 2026-11-29.

## How the repo is built

- One flow runs through most of the engineering skills: an interview (`grilling`), a spec (`to-spec`), tickets (`to-tickets`), a build (`implement` or `implement-spec`), a review (`code-review`), a PR body (`pr`), and a look back (`retro`). The flow reads and writes an issue tracker, which `setup-matt-pocock-skills` configures once per repo. Our plan flow (`my-implementation-plan`, its review, its execute skill, and the review skills) covers the same ground with plan files instead of tickets.
- Skills reach each other with "Call the Skill tool with X". That works only for skills the model may invoke. Our skills link each other's files by relative path, because Claude Code blocks invoking an invoke-only skill.
- Many skills read a per-repo `GLOSSARY.md` (domain terms, each with the synonyms to avoid) and `docs/adr/` (short decision records). `domain-modeling` writes both.
- Every skill that starts a subagent says to start it with a fresh context window, because Codex gives a subagent a copy of the parent conversation by default. Tested here with Codex 0.170.0 on 2026-11-25 and again on 2026-11-29 (see the first row of the second table).

## Decisions

No skill was ported. The first review recommended porting four skills, and the user went through those and `to-questionnaire` one at a time. Three reasons decided most of them, and they apply to the next review too:

- A skill that fixes the order of its steps makes an agent follow that order where it doesn't fit. The user took the general practices from such a skill and left the procedure.
- An idea was dropped when no file or session of the user's showed the problem it prevents.
- A skill was skipped when `my-switchboard-orchestrator` or the plan skills already do its job.

The rows below `to-questionnaire` were not discussed one by one. On 2026-11-29 the user asked whether anything else from the repo should be incorporated, and accepted the answer that nothing else should.

| Upstream skill | Recommendation | Reason | Decision | Local name |
|---|---|---|---|---|
| diagnosing-bugs | port | A method for bugs whose cause isn't known: build one command that fails on this bug before forming any theory, shrink the reproduction, rank three to five testable hypotheses, change one thing at a time, tag debug logs so they can be removed, and add the regression test where it exercises the real failure | not ported, 2026-11-26. The user judged the fixed sequence too specific: "reproduce first" stops an agent from reading the code even when reading the code is how it learns to reproduce the bug. Four of its practices went into `fix-root-causes.md`, each worded to say when it applies: reproduce the reported failure, shrink the reproduction, name more than one possible cause before testing any, and make an intermittent failure happen more often. `my-tdd` links to that file for a bug whose cause isn't known | |
| writing-for-agents | adapt | Rules for text an agent follows (skills, `AGENTS.md`, saved prompts): delete an instruction that doesn't change what the agent does by default, say what to do instead of what not to do, end each step with a condition the agent can check, keep each fact in one place, and don't restate what one command would show | not ported, 2026-11-28. Most of its rules had no case in this repo that they would have prevented. Two lines in `AGENTS.md` came from it. The first says an agent reads "always", "never", "first", and "every" as having no exceptions. The second comes from "keep each fact in one place": when a sentence in a skill changes, search for the old sentence and update the other files that hold it. The user chose to keep copied text in skills and update it, not to replace the copies with links | |
| grilling (with its wrappers grill-me and grill-with-docs) | adapt | An interview that settles open decisions before a plan: ask every question that can be answered now in one numbered round, each with a recommended answer worded so "yes" accepts it, hold back questions that depend on an open one, look up facts instead of asking for them, and don't act until the user confirms nothing is assumed | skipped, 2026-11-29. The skill asks about every decision and has no way to leave out an obvious question, which the user does not want. `my-switchboard-orchestrator` already orders questions by what they unblock, gives a recommendation with each, and brings the user only a decision that is not obvious. `my-implementation-plan` and `my-project-plan` have the step "Open decisions first". Revisit if a single agent sends its questions one per message, or asks for a fact it could read in the code | |
| improve-codebase-architecture | adapt | Surveys a codebase for places where the design causes friction, starting from the files that change most in git history, and rates each candidate | skipped, 2026-11-29. None of the user's skills, saved prompts, or workflows surveys a codebase with no change in hand, and the upstream page says the skill rarely concludes that the code is fine. A request that names `my-architect/references/design-red-flags.md` and the files that changed most gets the same survey. Revisit if the user wants a periodic check of a repo's structure | |
| to-questionnaire | adapt, for the work setup | Turns decisions the user can't make alone into a short document for the one person who can, with the most important question first. It writes a file and sends nothing | skipped, 2026-11-29. If wanted later it is a fill-in template, which `AGENTS.md` makes a saved prompt and not a skill | |
| prototype | skip for now | A throwaway demo that answers one design question. The logic branch (one HTML file where a non-developer clicks through a state model, with guided scenarios) is the useful part. The UI branch assumes a web app with routes. Any agent can build such a file when asked, so the skill adds rules, not ability | skipped, 2026-11-29 | |
| handoff | skip | Writes a summary so a fresh session can continue. Plan files and Switchboard agents already carry state between sessions here, and each tool compacts its own conversation | skipped, 2026-11-29 | |
| teach | skip | A course workspace kept over many sessions: a mission file, HTML lessons, quizzes, and learning records. It solves a different problem from `my-teach`, which explains code in conversation and rules out quizzes. Revisit if the user wants to study a new subject over weeks | skipped, 2026-11-29 | |
| tdd | skip, borrow three points | `my-tdd` already covers the loop | skipped, 2026-11-29. Its three ideas are in the second table | |
| code-review | skip | Two reviewers, one checking coding standards and a fixed list of twelve code smells, one checking the diff against the spec. `my-review-code` and `my-review-adversarial` cover the first, and `my-review-pre-pr` checks the branch against the plan. A fixed smell list is the checklist `my-review-code` says not to be | skipped, 2026-11-29 | |
| pr | skip, borrow one point | `my-pr-description` covers the body | skipped, 2026-11-29. Its idea is in the second table | |
| retro | skip, borrow one point | `my-reflect` covers lessons from a session | skipped, 2026-11-29. Its idea is in the second table | |
| codebase-design | skip, borrow one point | A fixed vocabulary for module design ("depth", "seam", "leverage") with a rule to use those words and no others. `minimize-reader-load.md`, `design-it-twice.md`, and `my-architect` hold the same ideas in plain words | skipped, 2026-11-29. Its idea is in the second table | |
| domain-modeling | skip | Maintains `GLOSSARY.md` and decision records during design talks. It is a per-project convention more than a skill. Worth trying in one project where agents keep renaming things before deciding anything here | skipped, 2026-11-29 | |
| to-spec | skip | Writes a spec from the conversation and publishes it to the issue tracker with a label. `my-implementation-plan` is our version, and it doesn't post anywhere | skipped, 2026-11-29 | |
| to-tickets | skip, borrow one point | Splits a spec into tickets on the issue tracker | skipped, 2026-11-29. Its idea is in the second table | |
| implement | skip | Six lines that chain `tdd`, `code-review`, and a commit. `my-implementation-plan-execute` does this with a stop after each milestone | skipped, 2026-11-29 | |
| implement-spec | skip | Runs one implementer subagent per ticket in its own worktree, plus a merger subagent, and may open a draft PR. Switchboard is how the user runs several agents, and opening a PR needs the user's say | skipped, 2026-11-29 | |
| wayfinder | skip | Plans a very large effort as decision tickets on an issue tracker, with labels and assignees. `my-project-plan` and the orchestrator's plan mode cover large efforts without a tracker | skipped, 2026-11-29 | |
| triage | skip | Moves incoming issues through labels, posts comments, and closes issues. It acts on a tracker on its own, and the user's repos don't get a stream of outside issues | skipped, 2026-11-29 | |
| research | skip | Three lines: a background agent researches from primary sources and writes a cited file. The orchestrator already briefs research agents | skipped, 2026-11-29 | |
| wizard | skip | Generates a bash script that walks a person through steps only they can do, such as creating credentials, and writes the values to `.env` and GitHub secrets. The agent never sees the secrets, but the need is rare here. Revisit when setting up a service with many secrets | skipped, 2026-11-29 | |
| ask-matt | skip | A guide to which of his skills to use when. The Workflows section of our README does this job | skipped, 2026-11-29 | |
| setup-matt-pocock-skills | skip | Configures a repo's issue tracker and labels for his flow | skipped, 2026-11-29 | |
| wait-what | skip | One line asking the agent to explain its last message again. `my-unslop` with no text does this | skipped, 2026-11-29 | |
| chief-of-staff (beta) | skip | Delegates work to subagents and keeps a dated wiki. `my-switchboard-orchestrator` covers delegation in far more detail | skipped, 2026-11-29 | |
| claude-handoff (beta) | skip | Starts a background Claude Code session from a summary. Claude Code only | skipped, 2026-11-29 | |
| loop-me (beta) | skip | Interviews the user about recurring routines and writes a spec for automating each | skipped, 2026-11-29 | |
| software-factory (beta) | skip | Vocabulary for designing a system of agents on remote machines triggered by tickets and schedules. Not how the user runs agents | skipped, 2026-11-29 | |
| setup-ts-deep-modules (beta) | skip | TypeScript only | skipped, 2026-11-29 | |
| writing-fragments, writing-beats, writing-shape (beta) | skip | Three skills for writing an article: collect raw notes, then build the piece one paragraph at a time. Revisit if the user starts writing long articles with an agent | skipped, 2026-11-29 | |
| git-guardrails-claude-code | skip | A Claude Code hook that blocks `git push`, `git reset --hard`, and similar by matching text in the command. It blocks every push, which conflicts with pushing after each commit, and it does nothing in Codex | skipped, 2026-11-29 | |
| setup-pre-commit | skip | Husky and Prettier for JavaScript repos | skipped, 2026-11-29 | |
| migrate-to-shoehorn | skip | TypeScript test library | skipped, 2026-11-29 | |
| scaffold-exercises | skip | Scaffolding for his course repos | skipped, 2026-11-29 | |

## Ideas considered for existing skills

Each is a small edit to a file we already have. Two were applied.

| Idea | From | Where it would go | Decision |
|---|---|---|---|
| Start every subagent with a fresh context. Codex gives a subagent a copy of the parent conversation unless the call that starts it asks for a fresh context. A reviewer that has read the main agent's whole conversation is not independent, and it pays to read that conversation again | the repo's `CLAUDE.md` | `my-engineering-principles/references/delegate-to-subagents.md` | applied, 2026-11-29, there and in the shortened copy in `my-figure-it-out`. Tested with Codex 0.170.0 by running `my-review-adversarial` on a one-line commit. Before the edit the main agent passed no option about context, and each reviewer's session file held the main agent's conversation. After it, the main agent passed `fork_turns: none`, and each file held only the reviewer's prompt |
| Look for instructions to remove, not only to add: a line in a loaded skill or rules file that changed nothing in the session, or that the session shows is out of date. Also look for a check that exists but nothing runs | retro | `my-reflect/references/lenses.md` | applied in part, 2026-11-29. The Judgment lens now looks for an instruction that led to a mistake or that the session showed to be wrong. Left out: removing a line that "changed nothing", because a reviewer can't tell from one session that a line had no effect. Not tested with a `my-reflect` run |
| A test whose expected value is computed with the same formula as the code can never disagree with the code | tdd | `my-engineering-principles/references/test-behavior-not-implementation.md` | dropped, 2026-11-29. The file already requires "a literal expected value" |
| Replace only what the code doesn't own with a fake: outside services, time, and randomness. Don't fake the project's own modules | tdd (`mocking.md`) | the same file | dropped, 2026-11-29. No session of the user's showed an agent faking the project's own modules |
| For a new feature, write one test, make it pass, then write the next | tdd | `my-tdd` | dropped, 2026-11-29. `my-tdd` already asks for "the smallest focused test", and no session showed the problem |
| The deletion test: imagine removing a module. If its complexity disappears, the module only passed calls through. If the complexity reappears in every caller, the module was hiding real work | codebase-design | `my-engineering-principles/references/minimize-reader-load.md` | dropped, 2026-11-29. That file and the "Pass-through method" flag in `my-architect/references/design-red-flags.md` already say it |
| Prefer milestones that each make one behavior work end to end over milestones that each finish one layer | to-tickets | `my-implementation-plan` | dropped, 2026-11-29. It contradicts the plan skill, which says a milestone "need not finish the feature end to end" |
| Say whether a merge can be cheaply undone. A migration, a deletion, or a published interface cannot | pr | `my-pr-description`, under Notes for the reviewer | dropped, 2026-11-29. No session showed the problem, and that section already asks for "the part of the change where a mistake would do the most damage" |
