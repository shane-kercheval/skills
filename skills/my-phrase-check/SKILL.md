---
name: my-phrase-check
description: Runs a script that finds dashes, curly quotes and phrases common in AI writing in a file, then rewrites or lists the sentences it reports. For a document that is about to go to other people. Use when the user invokes /my-phrase-check or $my-phrase-check.
metadata:
  short-description: "Checking a document before it goes to other people. Finds dashes, curly quotes and phrases common in AI writing with a script, and fixes the sentences it reports."
  example: "/my-phrase-check docs/design.md"
disable-model-invocation: true
---

# Phrase check

The [phrase check](scripts/check_phrases.py) is a script that finds three kinds of text in a file: em and en dashes, curly quotes, and the phrases in the [phrase list](references/ai-phrases.tsv). A listed phrase usually takes the place of a fact the writer did not state, such as "blazing-fast" where the read time belongs.

## Run the script

Run it on the files the user names:

`python3 <skill-directory>/scripts/check_phrases.py <file> [<file> ...]`

For text that is not in a file, such as a reply in this conversation, pass `-` as the file and send the text on standard input.

The script prints one line for each match: the file, the line and column, the matched text, and a note on what to write instead. It skips code and text in straight double quotes. It exits with 1 when it finds a match, so that exit code is not a failure. An exit code of 2 means it could not read a file or the phrase list.

If the user names a part of a file, handle only the matches in that part.

## Handle each match

If the user asked for a review, list each match with the fix you propose and leave the text as it is. Otherwise make the changes below in the file, or return the revised text when it was not in a file.

- Replace each dash and each curly quote as its note says.
- Reread the sentence around a listed phrase. Rewrite the sentence when the phrase takes the place of a fact, a number, or the point. Keep the phrase when it is the exact term, such as a document's title or "robust standard errors".
- When the rewrite needs a fact the text doesn't contain, such as a time or a count, don't replace the phrase with another general one, such as "blazing-fast" with "fast". Ask the user for the fact, or mark the gap in the text, such as "[read time?]".

Change only the sentences the script reports. The global writing rules apply to each sentence you rewrite.

## Report

Give the number of dashes and curly quotes you replaced, each sentence you rewrote for a listed phrase, each listed phrase you kept and why, and each gap you marked.
