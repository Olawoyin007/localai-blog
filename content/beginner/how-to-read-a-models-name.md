+++
title = "How to read a model's name, piece by piece"
date = 2026-12-11
weight = 33
description = "A name like llama3.1:8b-instruct-q4_K_M is not noise. Each piece tells you something, and the short names hide half of it."
authorship = "human-ai"
+++

One of the models on my machine is called `gemma4:e4b`. That "4b" reads like four billion, so I asked Ollama what was actually inside it:

```
ollama show gemma4:e4b-it-q4_K_M
```

```
  Model
    architecture        gemma4
    parameters          8.0B
    context length      131072
    quantization        Q4_K_M
```

Eight billion, not four. Nothing was broken and nobody lied; I just did not know how to read the name. The "e" in front of the 4b changes what the number means, and once you know the pieces, a name like that stops being a puzzle and starts being a label.

So here is one full name, taken apart.

## The full name

{{< fig src="/image/posts/model-name-pieces.svg" class="diagram" alt="The name llama3.1:8b-instruct-q4_K_M with each piece labelled: llama is the family, 3.1 the version, the colon starts the tag, 8b is the size, instruct means it is for chatting, q4_K_M is the shrink level." caption="One name, six pieces. The hyphens are just glue." >}}

Read it left to right.

**`llama`** is the family: who made it and what line it belongs to. Llama comes from Meta, Gemma from Google, Qwen from Alibaba, Mistral from Mistral.

**`3.1`** is the version of that family. Higher is newer, but a newer version is not always bigger, and it is not always better at the one thing you want.

**`:`** is where the family ends and the *tag* begins. Everything after the colon picks one particular file out of many. One family can have dozens: the Llama 3.1 page on Ollama lists 30 files for the 8b size alone.

**`8b`** is the size, in billions of parameters (the numbers the model learned). 8b means about eight billion. Bigger usually means smarter, and always means a bigger download and more memory.

**`instruct`** means the model was trained to follow instructions and hold a conversation. This is the one you want for chatting. Its sibling is `text`, which is the raw model before that training: it continues whatever you type rather than answering it. Gemma writes this piece as `it`, which means the same thing as `instruct`.

**`q4_K_M`** is how much the model was shrunk (quantization). The `q4` means each number is stored in about 4 bits instead of 16. The `K_M` is the recipe: `K` is the newer way of shrinking, and `M` is medium. You will also see `S` and `L`, for small and large.

## What the shrink level costs you on disk

The same 8b model, from the Llama 3.1 tags page on Ollama:

| Tag | Download size |
|---|---|
| `8b-instruct-q2_K` | 3.2 GB |
| `8b-instruct-q4_K_M` | 4.9 GB |
| `8b-instruct-q8_0` | 8.5 GB |
| `8b-instruct-fp16` | 16 GB |

Same model, same knowledge, and the biggest file is five times the smallest. `fp16` is the full, unshrunk model. `q8_0` is very close to it in quality. `q4_K_M` is the usual starting point, small enough for most machines and still good. `q2_K` is the most squeezed of all, and I would only reach for it if nothing else fits.

## The short names hide half of it

Almost nobody types the full name. You type `ollama run llama3.1:8b` and something downloads. So what did you get?

Every model in Ollama has an ID, and two names with the same ID are the same file. On my machine:

```
ollama list
```

```
NAME               ID              SIZE
llama3.1:8b        46e0c10c039e    4.9 GB
llama3.2:latest    a80c4f17acd5    2.0 GB
llama3.2:1b        baf6a787fdff    1.3 GB
```

I checked those IDs against Ollama's own list of files. They match:

- `llama3.1:8b` is `llama3.1:8b-instruct-q4_K_M`.
- `llama3.2:latest` is `llama3.2:3b-instruct-q4_K_M`. "latest" does not mean newest or biggest; it means "whatever the default is", and here the default is the 3b.
- `llama3.2:1b` is `llama3.2:1b-instruct-q8_0`.

That last one caught me out. Both short names come from the same family, yet one quietly gives you 8-bit and the other 4-bit. The short name is fine for a first download, but it makes choices for you, and the only way to see them is to ask.

## Letters that change what the number means

Back to the model from the top. Two letters can sit in front of the "b" and bend its meaning.

**`e`, as in `e4b`: effective.** Ollama's Gemma 4 page says the E4B has "4.5B effective (8B with embeddings)". Part of the model is a big lookup table (embeddings) that does not count towards the effective number. So the name says 4b, the page says it is made for small devices, and the file still carries eight billion parameters. That is the 8.0B Ollama showed me.

**`a`, as in `35b-a3b`: active.** This is a mixture-of-experts model, where only a few parts wake up for each word. 35 billion in total, about 3 billion doing the work at any moment. It runs fast like a small model but needs the memory of a big one. [The words post](/beginner/the-words-you-keep-seeing/) has more on this.

## The same idea, spelled differently, on vLLM

Ollama is not the only way to run a model. Bigger setups often use vLLM, which takes its names straight from Hugging Face, the site where most models live. The model running on my box as I write this is:

```
txn545/Qwen3.5-122B-A10B-NVFP4
```

The pieces are the same ones, with capitals and no colon. `Qwen3.5` is the family and version, `122B` is the size, `A10B` means about 10 billion active, and `NVFP4` is the shrink recipe (a 4-bit one built for recent NVIDIA chips).

The new piece is the part before the slash: who uploaded it. Compare `Qwen/Qwen2.5-0.5B-Instruct`, which comes from the Qwen team itself, with `txn545`, which is not Qwen at all but someone who took Qwen's model and shrank it. That is normal, and often the only way to get a model in the size you need, but it is worth a look at who you are downloading from.

vLLM also lets you rename a model when you start it. Mine is started with `--served-model-name qwen3.5-122b`, so every app that talks to it sees that short name, and none of them can tell it is the NVFP4 file. The name an app shows you can be a nickname.

## How to check any name yourself

You do not have to remember any of this. One command answers it:

```
ollama show llama3.1:8b
```

Look at two lines: `parameters` tells you the real size, and `quantization` tells you the real shrink level, whatever the name said.

**If you take one thing from this post:** the name is a label, not a promise, and `ollama show` reads the label for you.

- Family and version come first, then a colon, then the tag that picks the exact file.
- `instruct` (or `it`) is for chatting; `text` is the raw model, and not what you want to start with.
- `q4_K_M` is the usual starting shrink level; `q8_0` if you have room, `fp16` for the full thing.
- Short names like `llama3.1:8b` or `:latest` hide the shrink level, and it is not always the same one.
- An `e` or an `a` in front of the "b" means the number is not the whole model.
- On vLLM and Hugging Face, the part before the slash is who uploaded it, and that is not always the maker.

Next time a model page shows you dozens of files with near-identical names, you can read them, pick one, and get on with your day.
