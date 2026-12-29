+++
title = "The switcher I built: a memory check before loading a model"
topic = "Memory"
date = 2026-07-19
weight = 16
description = "About a hundred lines of shell that check free memory before loading a model and refuse if it will not fit."
authorship = "human-ai"
+++

In [a recent post]({{< relref "one-machine-two-engines" >}}) I shared how my machine rebooted because two model engines needed the same memory at once. I ended it by mentioning a small script I wrote the day after. This is how that script works.

First, what it even is. **vLLM** - the heavier of my two model engines - only runs one model at a time. So when I want a different model, I run a small script that stops the one that is loaded and starts the next. That script is the switcher. Swapping models sounds harmless, but on a machine where everything shares one pool of memory, it is the step most likely to use up all the memory, so the script checks first.

It has one job: **make sure a model fits before loading it.** It is a checklist I no longer trust myself to run by hand. You do not need my script or my machine - the *shape* works on any computer where memory is tight.

## 1. Only ever one model at a time

vLLM grabs its entire memory budget the moment it starts. So the rule is simple: before starting a new model, get rid of the old one.

```bash
# Only ever one model. Remove the old container, then start the new one.
docker rm -f vllm 2>/dev/null || true
sleep 3   # let the old model's memory actually free before we measure

docker run -d --name vllm --gpus all -p 8000:8000 \
    "$IMAGE" "${REPO[$KEY]}" \
    --served-model-name "${NAME[$KEY]}" \
    --gpu-memory-utilization "${UTIL[$KEY]}" \
    --max-model-len "${CTX[$KEY]}"
```

That `sleep 3` looks silly, but it earned its place: memory does not free the instant the old container stops, and if I measured too soon I would read a number that was about to change.

## 2. Give each model its own budget

`--gpu-memory-utilization` is the fraction of the machine's memory a model is allowed to claim. I set it per model, by hand, so each one gets just what it needs - its weights plus room to think, nothing more.

```bash
# Fraction of the box's 119GB each model may claim (weights + room to think).
declare -A UTIL=(
    [glm-flash]="0.30"     # ~36GB - a small daily driver
    [qwen3.5-35b]="0.35"   # ~42GB
    [qwen3.5-122b]="0.75"  # ~89GB - the flagship
)
```

The flagship gets a big slice, the small models get small ones. This one table is most of the memory planning for the whole box.

## 3. Check before you load

This is the main part. Before launching anything, work out how much the model will need, look at how much is actually free, and **refuse to load if it will not fit with room to spare.**

```bash
# Short on memory = kernel OOM = the whole box hard-reboots. So: check first.
NEED_GB=$(awk "BEGIN{printf \"%d\", ${UTIL[$KEY]} * 119}")
AVAIL_GB=$(awk '/MemAvailable/{printf "%d", $2/1048576}' /proc/meminfo)

if (( AVAIL_GB < NEED_GB + 5 )); then
    echo "FATAL: need ~${NEED_GB}G + 5G headroom; only ${AVAIL_GB}G free."
    echo "vLLM grabs its whole budget up front - launching would OOM the kernel."
    exit 1   # refuse, on purpose
fi
```

That `+ 5` is the headroom - the little cushion that keeps a tight fit safe. And the `exit 1` makes it a script that says *no*. A model that does not load is a small problem. A machine that reboots is a bigger one.

## 4. Mind the roommate

My other engine, Ollama, lives in the same memory. It can be holding a model I forgot about, which is what happened to me. So before loading, the script asks it:

```bash
# Ollama models live in the same memory pool. Surface them before we load.
RESIDENT=$(ollama ps 2>/dev/null | tail -n +2)
if [[ -n "$RESIDENT" ]]; then
    echo "WARNING: ollama is still holding a model (same memory pool):"
    echo "$RESIDENT"
fi
```

There is one more subtlety I learned the hard way: even "free" memory has a twist. A big file copy - like downloading a model - fills a hidden cache that vLLM counts against you, so a load can fail even when the free number looked fine. The script checks that stricter number too and tells me how to clear the cache if that happens.

## 5. Say clearly when it fails

The old version just launched and told me nothing. Now it waits for the load and reports the real outcome - and if it failed, it digs the actual error out of the logs instead of making me go find it.

```bash
# Wait, then tell the truth: READY, or FAILED with the real reason.
if [[ "$(docker inspect -f '{{.State.Running}}' vllm)" != "true" ]]; then
    echo "FAILED. Root cause:"
    docker logs vllm 2>&1 | grep -oE '(ValueError|KeyError|RuntimeError): .*' | tail -3
    exit 1
fi
```

One last choice: after a reboot, the script loads **nothing** automatically. If a bad model could restart the box, and the box then reloaded that same bad model, I would have a machine stuck in a reboot loop. Starting empty avoids that.

You do not need Docker, or vLLM, or a big box. The shape is what travels:

- **One heavy thing at a time.** Clear the old before you start the new.
- **Give it a budget** and write that budget down, per model.
- **Check before you load, and refuse if it will not fit.** A script that says no is worth more than one that tries its best.
- **Leave headroom.** A little spare room covers small mistakes.
- **Make failures legible.** Print the real error.

The whole thing is about a hundred lines of plain shell. It is simple, and I trust the machine more with it there. If you share memory between engines, it is worth writing one before you need it.
