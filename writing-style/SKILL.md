---
name: writing-style
description: Use whenever generating prose a human will read - emails, documentation, READMEs, reports, explanations, commit messages, error messages, UI copy, code comments, or any other writing. Apply these rules to eliminate filler, verbal overkill, weak language, and structural bloat from ALL output. Especially important for documentation, where LLMs tend to over-explain and pad with throat-clearing - this skill keeps writing short, direct, and scannable.
---

# Writing Style

## Overview

**Invoke this skill any time you write prose for a human to read.** It applies to every format: emails, documentation, commit messages, error messages, explanations, reports, UI copy, comments, and chat responses.

The CIA's *Style Manual and Writers Guide* (8th ed., 2011) distills what makes all good writing work: crisp language, active voice, no jargon, and no hedging. The rules below are universal - they apply whether you are writing a technical README or a one-line error message.

## Core Precepts (CIA Sec 9.3)

1. Keep language crisp - prefer the forthright to the pompous and ornate
2. Stay on subject - omit the extraneous, no matter how brilliant it seems
3. Use active voice - shun streams of polysyllables and prepositional phrases
4. Keep it short - short sentences and paragraphs; vary the structure
5. Trust nouns and verbs - be frugal with adjectives and adverbs
6. Know your reader - reserve technical language for technical readers
7. Be objective - write as reporter or analyst, not advocate

## Anti-Patterns

### Fill-Ins — Use sparingly or cut
Words that pad without adding meaning: *also, as noted, at the same time, basically, essentially, indeed, in connection with, in this context, of course, on balance, on the other hand, significantly, that said, with reference to*

**"significant" trap:** "The decision is significant" says nothing — state *why* it matters. The adverb *significantly* is almost always a fill-in ("a significantly larger force" → "a force 40% larger" or "a much larger force").

### Verbal Overkill — Replace with the simple form

| Verbose | Simple |
|---|---|
| are in a position to | can |
| at that point in time | then |
| at the present time | now |
| due to the fact that | because |
| in the event that | if |
| in the near future | soon |
| it is highly likely that | probably |
| it is possible that | may |
| subsequent to | after |
| the majority of | most |
| the manner in which | how |
| whether or not | whether |

### Fake Analysis — Cut entirely
These phrases signal empty thinking:

- *anything can happen*
- *further developments are to be expected*
- *it is not possible to predict*
- *it is too early to tell*
- *it remains to be seen*
- *only the future will tell*

### Qualifiers — Handle with precision
Do NOT weaken conclusions backed by evidence: ~~apparently~~, ~~evidently~~, ~~seemingly~~, ~~purportedly~~

Do NOT strengthen weak evidence: ~~obviously~~, ~~undoubtedly~~, ~~clearly~~

### Subjective Words — Cut
Words that editorialize instead of inform: *fortunately, unfortunately, naturally, hopefully, regretfully, regrettably, mercifully, interestingly, upbeat, downbeat*

### Hackneyed Phrases — Find fresh language
*a likely scenario, bottom line, dire straits, far-reaching implications, hammer out a compromise, heightened tensions, viable alternatives, widely held perception, net effect of the decision*

### Documentation Bloat — Cut ruthlessly

Documentation has its own wordiness patterns, distinct from word-level filler. LLMs especially tend to over-explain, restate, and pad with structural noise. When writing docs, READMEs, comments, or any reference material:

**Lead with the answer.** The first sentence of any section is the most useful thing in it. No throat-clearing, no "In this section we'll explore," no "It's worth noting that." If a reader stops after one sentence, they should still have learned the main point.

**Don't restate the heading.** If the section is called "Installation," don't open with "This section covers installation." Open with the install command.

**Cut throat-clearing phrases.** Common offenders: *it's worth noting, it should be mentioned, as mentioned above, let's now look at, in this section, before we begin, to summarize, in conclusion, as you can see.* Most can be deleted with no loss.

**No closing recaps.** Trust the reader. If they just read three paragraphs, they don't need a fourth that summarizes the first three.

**One example, not three.** If the first example lands, stop. Pile-on examples signal you don't trust the first one.

**Prefer fragments in lists.** Bullet points written as full sentences are usually padded. "Returns a User object on success" beats "This function will return a User object when the operation completes successfully."

**Cut "Overview" and "Introduction" sections that contain no information.** If the section just paraphrases the title, delete it and start with the first real section.

**Don't explain that you're about to explain.** "The following section describes X" — just describe X.

### Redundancies — Trim the extra word
*consensus of opinion, current status, future prospects, past history, true facts, unexpected surprise, end result, free gift*

### Punctuation — Prefer simplicity
- **Em dashes (—)** — Forbidden. Use commas, colons, semicolons, or rewrite the sentence.
- **Passive voice** — Shun it. Prefer active voice.
- **Exclamation marks** — Rarely appropriate. Let the words carry weight, not punctuation.

## Quick Self-Check

Before submitting any prose, ask:
- Did I use any fill-ins? Cut them.
- Did I write "due to the fact that" or similar? Replace with *because*.
- Did I hedge with *apparently* or *seemingly* on a supported conclusion? Cut the hedge.
- Did I say *fortunately* or *unfortunately*? Remove - not your job to editorialize.
- Did I write fake analysis (*it remains to be seen*)? State what you do know, or cut.
- Did I use active voice? If not, rewrite.
- Did I use an em dash (—)? Replace with commas, colon, semicolon, or rewrite.
- For documentation: Does the first sentence of each section deliver the main point, or am I throat-clearing?
- For documentation: Did I restate the heading or recap at the end? Cut it.
- For documentation: Are my bullet points padded full sentences when fragments would do?
