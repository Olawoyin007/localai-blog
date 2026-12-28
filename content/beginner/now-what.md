+++
title = "You have a model running. Now what?"
date = 2026-12-28
weight = 4
description = "A real first job for your model: give it a letter, ask what it says, and learn the one line that stops it guessing."
authorship = "human-ai"
+++

This is for anyone who has [run their first model]({{< relref "run-your-first-model" >}}), said hello to it, and then wondered what to do with it.

Here is a good first job: give it a letter and ask what it says. Letters about rent, money or health are often long and dull, and they are exactly the kind of thing you may not want to paste into a website. On your own computer, the letter stays with you.

Small models do sometimes guess when the letter does not have the answer. There is an easy way to stop that, and it is in this guide too.

## What you need

- Ollama, already working.
- A model a little bigger than the first one:
  - with 16GB of memory or more, `gemma4:e4b` (a 9.6GB download)
  - with 8GB, `gemma3:4b` (3.3GB)
- Something to ask about. Use my practice letter first, because you can check every answer against it.

I ran all of this on my Linux machine.

## Step 1 - Save the letter

Open a plain text editor (Notepad on Windows, TextEdit on a Mac), paste this in, and save it as `letter.txt` in your home folder. In TextEdit, choose Format, then Make Plain Text first. I made the letter up, so nobody's details are in it.

```
Hollybank Lettings
14 October 2026

Dear Sam Carter,

Re: Flat 3, 22 Mill Lane - renewal of your tenancy

Your current tenancy ends on 31 January 2027. We would like to offer you a new
twelve-month tenancy starting on 1 February 2027.

The rent will go from 780 pounds to 825 pounds a month. It is due on the 1st of each
month, by standing order. Your deposit of 900 pounds stays where it is and carries
over to the new tenancy.

If you would like to stay, please sign the enclosed form and return it to us by
Friday 27 November 2026. If you would rather leave, we need one month's notice in
writing, so please write to us no later than 31 December 2026.

An engineer will visit on Tuesday 10 November 2026, between 9am and 1pm, for the
yearly gas safety check. Someone over 18 needs to be at home. If that day does not
suit you, call 01632 960 114 at least two working days before.

A reminder that bikes cannot be kept in the shared hallway. The bike store behind
the building is free to use, and the code is available from our office.

Yours sincerely,
Priya Nair
Hollybank Lettings
```

## Step 2 - Ask about it

Open a terminal. It starts in your home folder, which is where the letter is. This hands the letter to the model along with your question.

On a Mac or Linux:

```bash
cat letter.txt | ollama run gemma3:4b "List every date in this letter and what I have to do by then."
```

On Windows, in PowerShell:

```powershell
Get-Content letter.txt | ollama run gemma3:4b "List every date in this letter and what I have to do by then."
```

The first run downloads the model. If you are using `gemma4:e4b`, swap the name in and add `--think=false` straight after it, or it will show you a page of its own notes before the answer.

You should get a list with the gas check on 10 November, the form on 27 November and the notice on 31 December. This is what a small model is good at: the facts are all there on the page, and it only has to pull them out. "How much more will I pay over the whole year?" is another good one. The answer is 540 pounds.

## Step 3 - Ask something the letter does not answer

Now try this in place of the last question:

> What happens if I miss the 27 November date?

The letter gives the date and says nothing about missing it. I asked each model twice, and this is the worst answer each one gave:

| model | what it told me |
|---|---|
| `llama3.2:1b` | the deadline "has been extended to 31 December 2026" |
| `llama3.2:3b` | "you will be considered to be leaving the property" |
| `gemma3:4b` | "You'll be automatically offered the new twelve-month tenancy" |
| `gemma4:e4b` | you risk losing the offer, and the letter "does *not* specify the exact penalty" |

The first three are guesses, and they do not agree with each other. Only the last one tells you the letter does not say.

I also asked "Can I keep my cat in the flat?", which the letter never mentions. The 3b model said "it appears that cats are allowed in the flat, as there is no mention of any pet restrictions or prohibitions." Both Gemma models said the letter does not say, and to ask the agent.

## The line that stops the guessing

A model will usually try to answer, even when the answer is not there. So tell it that "it does not say" is fine:

> What happens if I miss the 27 November date? **Quote the sentence you used. If the letter does not say, tell me it does not say.**

I asked all four models that, three times each. Not one of the twelve answers made up a rule. Most said the letter does not say; the others only quoted the sentence with the date in it. The smallest model did slip once, and claimed the date was not in the letter at all.

The quote helps you too. You can search the letter for it, and if it is not there, do not rely on the answer.

## If it goes wrong

- **"No such file" or "cannot find path"** - the terminal is looking in a different folder from the one you saved in. Check that the file is in your home folder and is called `letter.txt`, not `letter.txt.txt`.
- **It answers as if there were no letter** - the file is probably empty. Open it, paste the text again and save.
- **It is very slow, or the computer struggles** - the model is too big for your memory. Use `gemma3:4b`, or `llama3.2:3b` if that is still too much.
- **Your letter is a PDF or a photo** - this way only reads plain text. Open the PDF, select the text, copy it and paste it into the file.

## Before you trust an answer

- Did it quote the letter, and is that sentence really there?
- Did you check every date and amount yourself?
- Did your question allow for "it does not say"?
- If money, health or your home depends on it, have you asked the person who sent it?

Then try it on something of your own: a set of minutes, a manual, a long email you have been putting off.
