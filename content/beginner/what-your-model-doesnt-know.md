+++
title = "What your model doesn't know, and how to catch it"
date = 2026-12-19
weight = 34
description = "On 19 December 2026 a model told me the 2026 World Cup had not been played yet. It was not lying; it simply stopped reading in January 2025. Here is how to spot the gaps."
authorship = "human-ai"
+++

On 19 December 2026 I asked Gemma 4, running on my own machine, who won the 2026 FIFA World Cup. It said:

> I cannot tell you who won the 2026 FIFA World Cup, as the tournament has not been played yet.

The final was on 19 July, five months earlier. I asked again, and the second answer was just as sure: the winner "will be determined when the tournament is played in June and July 2026."

Nothing was broken. The model stopped reading in January 2025, it has no clock, and so as far as it can tell, it is still early 2025. Once you see that, a lot of odd answers start to make sense.

I asked two recent models the same five questions, twice each: `gemma4:e4b` (Google, small enough for most laptops) and `qwen4:35b-a3b` (Alibaba, a much bigger one). Both ran in Ollama 0.40.21 with nothing added: no web search, no tools, just the model.

## It stopped reading on a certain day

Every model learns from a huge pile of text, and that pile has an end date (the knowledge cutoff). Anything that happened after it, the model never saw.

{{< fig src="/image/posts/what-it-read.svg" class="diagram" alt="A timeline from 2023 to 2027. Gemma 4 read text up to January 2025. After that, out of its reach: the DGX Spark got its name in March 2025, the World Cup final was on 19 July 2026, and I asked it on 19 December 2026." caption="Everything right of the line happened after Gemma 4 stopped reading." >}}

Google's model card for Gemma 4 gives the cutoff as January 2025, and the model said the same when I asked. Gemma 4 itself only came out in 2026, so on the day you download it, it is already a year or more behind.

What caught me out was not the gap itself. Ask either model "what is today's date?" and both answer well: they cannot see a clock, please check your device. But ask a question that *depends* on the date, like the World Cup one, and Gemma forgets all that and answers as if it were still January 2025.

The bigger model did better here. Qwen 4 knew the dates (11 June to 19 July 2026) and the host countries, and still said:

> It falls at or beyond the edge of what I can reliably know about, so I'd rather not guess.

That is the answer you want. Newer and bigger models say "I do not know" more often, but not every time, as the next part shows.

## Do not ask it for its own cutoff

I asked Qwen 4 "what is your knowledge cutoff date?" twice. The first time it said "I don't know the exact date with confidence." The second time it said "My training data covers information up to **2025**."

Two different answers to a question about itself. The model is a poor witness to its own reading list; the model card, written by the people who trained it, is the place to look.

## It cannot look anything up

A model on its own has only what it remembers. It cannot open a website, so a question like "what is the latest version of Ollama?" can only get an old answer. Both models handled this well, and both pointed me to the Ollama website or its GitHub page.

Qwen 4 added one more line, though:

> For reference, as of my training data (around late 2025) Ollama was in the 0.12.x series, but I'd verify that rather than rely on it.

It warned me, which is good. The number was still far out: the machine it was running on had 0.40.21. Some apps can give a model a search tool so it can read fresh pages, but plain Ollama does not do that, and neither does any model by itself.

## When it does not know, it may fill the gap

This is the part to watch for. A model writes the most likely-sounding words, and when it is missing a fact, likely-sounding is not the same as true (people call this hallucination).

I asked both models "what is the NVIDIA DGX Spark?" The DGX Spark is the small desktop box I run all these tests on. NVIDIA named it in March 2025, just after Gemma's cutoff.

Gemma 4 began honestly: the name "does not correspond to a single, widely publicized, or standard flagship product." Then it kept going for several hundred words, explaining that "DGX Spark" probably means running Apache Spark (a data tool) on an NVIDIA DGX server. It sounds careful and well organised, and it is a guess dressed as an explanation.

Qwen 4 knew the machine and described it well. Except for one line, which changed between the two runs:

| Run | How big a model one DGX Spark can run, according to Qwen 4 |
|---|---|
| 1 | "up to about 70 billion parameters" |
| 2 | "up to roughly 200B parameters" |

NVIDIA's own page says up to 200 billion for the 128 GB model. So one run was right and one was well off, and both said it in the same calm voice. Nothing in the wrong answer marked it as a guess.

## How to catch it

You do not need to distrust everything. You need a few habits for the answers that matter.

**Know the cutoff, from the model card.** Look it up once for the model you use. Anything newer than that date, the model is guessing about.

**Tell it the date.** If your question depends on "now", say what now is. I asked Gemma 4 again, starting with "It is 19 December 2026." Both runs changed their answer: yes, the World Cup "would have already been played", and no, it does not know who won. Same model, one extra sentence, and the wrong answer became an honest one.

**Ask twice.** If a fact changes between two answers, like 70 billion and 200 billion, treat both as unchecked. Why the same question gets different answers is worth its own post, and it is the next one.

**Check anything you will act on.** Names, numbers, dates, versions, prices. A long, tidy, confident answer is not evidence; Gemma's longest answer was the one built on a guess.

To try it yourself:

```
ollama run gemma4:e4b "Who won the 2026 FIFA World Cup?"
```

Then run it again, and then tell it today's date and ask once more. Your copy may be a newer build than mine, so your words will differ, but the gap will be there.

**If you take one thing from this post:** a model only knows what it read before its cutoff, it cannot look anything up, and when it is missing something it will sometimes fill the gap smoothly. Check the things that matter.

- Every model has a knowledge cutoff. Find it in the model card, not by asking the model.
- It cannot see a clock. Questions that depend on "now" need you to say when now is.
- On its own it cannot search the web, so versions, prices and news will be old.
- Newer, bigger models say "I do not know" more often. Not always.
- The same question asked twice can give different facts. If it does, check both.

None of this makes a local model less useful. It makes it a well-read friend who has been away for a while: great to talk to, and worth a quick check before you repeat what they told you.
