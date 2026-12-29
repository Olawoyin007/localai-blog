+++
title = "What Linux closes first when memory runs out"
topic = "Memory"
date = 2026-10-10
description = "When my machine ran out of memory, Linux closed my login session and kept the 20GB model running. Here is how it chooses, and how to change that."
weight = 11
authorship = "human-ai"
+++

My machine ran out of memory three times in one day. Each time, the model that used the memory kept running and my login session was closed. Nothing was misconfigured. That is what Linux does by default.

**When memory runs out, Linux picks a program to close, and you can have a say in which one.**

## It did not look like a memory problem

What I saw, in order, was this. Mid-morning, asking my own document search a question returned an error. The log behind it said connection refused on a port. The service listening on that port had stopped at 07:21, and I found out at 09:02.

No memory warning reached me. Nothing said "out of memory". The visible failure was a refused connection, nearly two hours after the thing that caused it.

> Connection refused, on a service you did not stop, is a memory question. Check whether the thing that manages it is still alive before you start debugging the service itself.

## How Linux chooses

The kernel gives every process a score. The higher the score, the sooner it gets closed. I went and read the actual numbers on my box, which took [some care]({{< relref "every-meter-lied" >}}), because the table it prints is easy to misread:

| Process | score |
|---|---|
| desktop session processes | 200 |
| `systemd --user` | 100 |
| `llama-server` holding the model | 0 |

Read that from the top. The desktop helpers go first, then the thing that manages all my user services, and only after both of those, if the machine is still short, does it consider the process holding twenty gigabytes.

So the model uses the most memory, and it is the last one Linux would close.

There is a second effect, and it mattered more to me. Several of my services run under the user manager, which makes them its children. When `systemd --user` is closed, **they all close with it.** One of mine was using almost no memory and still went, because its parent had a higher score.

> A user service has no independent survival. It is exactly as safe as the manager above it, which the kernel prices at 100.

## A good setting with a side effect

A while back I had stopped the model server from using swap. That was a good decision for a good reason: a model paged out to disk is too slow to use, because every token has to be read back. Denying it swap means an overrun hits a wall straight away rather than crawling for an hour.

It does exactly that. What I had not thought through is the consequence. Those pages are now unevictable. When memory gets tight the kernel's usual move is to push something out to swap, and it cannot. So it closes something instead, and it chooses by score, which takes us back to the table above.

The setting is still right. It just needed the score fixed next to it.

## The guard that could not act

I had a tool installed for exactly this, `earlyoom`, which is supposed to kill something before the kernel has to. It was running each time and did nothing. Its configuration:

```
EARLYOOM_ARGS="-m 4 -s 6 -r 3600"
```

Memory below 4 percent **and** swap below 6 percent. Both. Its own help text says so plainly, and I had never read that line.

My box has 47GB of swap that the model server is forbidden from touching, so free swap sat near 100 percent permanently. The second condition could never be true. So the tool kept logging every hour and never acted.

Fixing it took two goes, and the second reason is also in the help text. Setting `-s 100` ungated the polite kill but not the forceful one, because the kill threshold defaults to **half** whatever you set. So I had a guard that would warn at 100 percent and act at 50, against 79 percent free. Half of it still could not act, and the service reported itself healthy.

It is `-s 100,100`.

> When a tool takes a setting as `A[,B]` and you only set `A`, go and find out what `B` defaults to. Otherwise only half of the guard may be working.

## The fix

Make the model the first thing to close, not the last:

```ini
# /etc/systemd/system/ollama.service.d/oom-victim.conf
[Service]
OOMScoreAdjust=500
```

Five hundred beats the session's two hundred, so the model becomes the kernel's first choice instead of its last. The service already restarts automatically, so it is back in seconds. A model closing and reloading is a short wait. Losing the manager that runs all your services takes much more down with it.

Child processes inherit the score, which is the part that matters here, because the parent holds almost nothing and the child holds the weights.

{{< fig src="/image/posts/oom-kill-order.svg" class="diagram" alt="Kill order before and after: the 20GB model moves from last to first, above the desktop session and the user service manager." caption="Before, the model was the last thing to close. After, the model goes first and comes straight back." >}}

## It worked

That night, for the first time, the guard actually fired:

```
earlyoom: low memory! at or below SIGTERM limits: mem 4.00%, swap 100.00%
earlyoom: sending SIGTERM to "llama-server": badness 1004
earlyoom: process exited after 0.3 seconds
```

It picked the model. Gone in three tenths of a second, restarted automatically. Later the same evening a request ran with free memory down to 4.8GB, the same condition that had closed my session twice, and nothing was closed.

One night is not proof. It is the first evidence pointing the right way.

## Why it was hard to spot

**A broken config file looked correct and the service reported healthy.** I wrote the drop-in with `echo -e` inside `sh`, which on Ubuntu is dash, whose `echo` does not understand `-e`. The file began with a literal `-e [Service]`. systemd logged "Assignment outside of section. Ignoring." and started up fine with the setting at zero. Two rounds lost to a file that existed and contained text that looked right. Use `printf`, and verify with `systemctl show` rather than by reading the file back.

**A tool that cannot act looks exactly like a tool with nothing to do.** `earlyoom` logged its memory readings every hour, all of them accurate, none of them revealing that its second condition made it inert.

**From the outside, a stopped service and an empty answer look the same.** The message I saw for "that service was killed" and the message for "it found nothing" were both just a failure in a chat window.

This can happen on a small machine too, because any Linux box running something memory-hungry has the same defaults. To see what yours would close first, read `/proc/<pid>/oom_score_adj` for the big process and for `systemd --user`.

Running out of memory happens. What cost me the morning was which program got closed, and that is a setting you can change.
