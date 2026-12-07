---
layout: post
title: "Persistent KV and recurrent state for local coding agents"
date: 2026-11-29
categories: [Deep Dive]
tags: [LLM Inference, KV Cache, Coding Agents, Apple Silicon, Metal, Hybrid Models, Gated DeltaNet, Prefix Caching, Local LLM, Saetta]
image: /assets/images/posts/stateful-local-inference-header.png
description: "A coding agent resends its whole conversation at every step, and a local server forgets it on every restart. Keeping the KV cache and the recurrent state on the SSD turns a 200-second re-read into a few seconds of loading. What it saves, where it doesn't help, and what hybrid models change."
excerpt: "A coding agent sends the whole conversation at every step, and a local server forgets it every time it restarts. On my Mac, keeping the model state on the SSD cut a session's prefill from 204 to 50 seconds. Here is how it works, what it saves on real sessions, and where it doesn't help."
---

<figure>
  <img src="{{ '/assets/images/posts/stateful-local-inference-header.png' | absolute_url }}" alt="Two timelines of the same coding-agent session. On the server that forgets, every restart is followed by a long bar of re-reading the whole conversation. On the server that keeps state, the bars after each restart are short.">
  <figcaption>The same session twice. A schematic: bar lengths are illustrative.</figcaption>
</figure>

A coding agent is a loop of model requests. It reads a file, runs a command, edits something, and every step sends the model the whole conversation again: the system prompt, the tool definitions, every file it read and every command output so far. Prompts of 50k to 200k tokens are normal. The model's reply to each step is often a few dozen tokens.

On a datacenter API this is cheap, because the provider caches the prefix and you pay for the new part. On your own machine it depends on whether the server still remembers the conversation. If it does, a step reads a few hundred new tokens and answers in a second. If it doesn't, it reads the whole thing again. On the Mac I use for this, an M5 Max with 128 GB running a Qwen3.8-Flash-Next Coder pack, reading costs about 0.4 seconds per thousand tokens. A 70k-token conversation that has to be read again turns a one-second step into a half-minute wait.

I have spent the last weeks making my inference engine, [Saetta](https://github.com/antonellof/saetta), remember conversations across everything that makes a local server forget them. This post is about what that takes, what it saves on real sessions, and where it doesn't help at all.

## How a local server forgets

Prefix caching, keeping the KV cache of a prompt so the next prompt that starts the same way reuses it, is standard. llama.cpp, mlx-lm, vLLM and SGLang all do some version of it. The cache lives in memory, and a local server loses that memory more often than you'd think:

- **The server restarts.** Many local setups start the model with the agent and stop it when the agent exits, to give back the 80 GB the model holds. Close the terminal at lunch, open it again, and the conversation you resume starts cold.
- **Memory runs out.** A 200k-token conversation is several gigabytes of KV. With a few agents open, or subagents running beside the main one, the server evicts the oldest, and when you come back to it, it is read again.
- **The agent branches.** Retry a step, fork the session at an earlier message, or start subagents that share the parent's prompt, and the new request no longer extends the old one. It shares a prefix with it, which a prefix cache handles only if it kept the state at the right place.

The second and third cases get worse with the models I care about.

## Why hybrid models make it worse

Qwen3.8-Flash-Next, like a growing number of open models, is hybrid. Three in four layers are Gated DeltaNet, a linear-attention layer that summarizes everything it has read in a fixed-size state, updated in place at each token. The other layers are ordinary attention with a KV cache.

The attention part is easy to cut: the KV cache of the first n tokens is just the first n rows. The recurrent part can't be cut. After reading 80,000 tokens, the DeltaNet state is the summary of all 80,000, and there is no way to recover the state at token 60,000 from it. To resume at position p, the server needs a snapshot taken at p. A pure-attention model can reuse any shared prefix; a hybrid model can only reuse up to the nearest snapshot.

So the question for a hybrid model is not only whether to keep state, but where to take snapshots, and which ones to keep.

## What the server keeps

Here is what Saetta does now.

**State is saved to the SSD.** At the end of each turn, and when a conversation goes idle, the server writes its state: the attention KV, in chunks of 4,096 tokens, plus a snapshot of the recurrent state. Chunks are named by the tokens they hold and everything before them, so two conversations that share a prefix share the files. On this model a saved token costs about 35 KB, plus about 0.3 GB of fixed recurrent state per saved conversation. The write runs in the background, outside the request.

**Restoring is reading, not computing.** When a request arrives and its prompt starts with a saved conversation, the server loads the chunks instead of running the model over them. Loading a token costs 3 to 9 microseconds. Prefilling it costs about 0.4 milliseconds. That ratio, roughly a hundred to one, is the whole argument. Even counting the model load after a restart, 5 to 12 seconds here, it wins as soon as the conversation is longer than a few thousand tokens.

**Snapshots go where conversations branch.** Within a session, the server keeps recurrent snapshots at the points where requests tend to diverge. Prompt matching finds those points without any help from the agent. I also tried placing snapshots at the start of each message, which is what llama.cpp does for hybrid models. On my recordings it made no measurable difference: the branches happened at request boundaries anyway. It would matter for an edit to an earlier message, which none of my sessions did.

**Nothing changes for the agent.** The client sends the same requests it always sent. If a saved state doesn't match the prompt token for token, the server falls back to the ordinary prefix match. A wrong guess costs reuse, never correctness.

## What it saves

To measure this fairly I needed to send exactly the same requests to each configuration. A live agent session never repeats: the model writes a different answer, the agent takes a different path, and two runs differ by more than the effect you want to see. So I recorded real sessions through a proxy and replayed them, request by request, to each server, restarting the server wherever the recorded run restarted.

On those replays, keeping state on the SSD cut the summed latency by 49% to 70% on workloads where the server restarts with the agent. On a synthetic workload where memory holds two conversations out of six, it cut 62%, because evicted conversations come back from the SSD instead of being read again. I ran the same restart replays against [oMLX](https://github.com/jundot/omlx), an MLX server that also spills its prefix cache to the SSD, and it avoided the same share of prefill. That matters: the gain comes from keeping state, not from anything specific to my engine.

Then the live version, with the real agent driving the session and four restarts along the way:

<figure>
  <img src="{{ '/assets/images/posts/stateful-local-inference-live-session.png' | absolute_url }}" alt="Bar chart. Prefill over the session: 203.8 seconds when the server forgets on restart, 49.8 seconds when it keeps state on the SSD. Longest wait in one turn: 43.9 seconds against 11.2 seconds.">
  <figcaption>Live sessions are not identical runs, so the comparison is prefill time, not total time.</figcaption>
</figure>

Prefill over the whole session went from 204 seconds to 50, and the longest wait in a single turn from 44 seconds to 11. The restarted server picked up exactly where the old one stopped.

## What it's worth on real sessions

The numbers above come from scripted sessions. To see what this is worth in practice, I went through 20 days of my own agent transcripts: 61 sessions with a hosted agent, median prompt about 200k tokens. Then I asked what a local server without persistent state would have spent re-reading them.

A few things stood out.

- **Restarts cost at least 18 minutes of prefill**, over 23 hours in which a request was actually in flight. That is a lower bound: I only counted restarts I could identify for sure.
- **Memory decides more than restarts.** Below roughly 26 to 32 GB of memory for conversations, evictions take over and the cost climbs fast. With subagents running beside the main session, it climbs much faster, because each one is a conversation of its own.
- **The store has to be big enough.** A store only helps if it holds more than memory does. My default of 20 GiB holds two full-context conversations, not three, and on this trace it would have served only 40 of the 331 minutes of evicted re-reads in the main sessions. A store of 35 GB would have served all of them. Disk is cheap; size it for your longest conversations.

These are my sessions, with one agent and one way of working. Your numbers will differ, but the shape is easy to check against your own habits: how often your server stops, and how much memory is left for conversations once the model is loaded.

## Two things only the agent knows

Everything above works with an unmodified agent. Two more gains need the agent to say something the server can't infer.

**Fork points.** When an agent starts subagents, their prompts usually copy the parent's prompt up to some point and then diverge. If the parent marks that point, with one extra field in its request (`"saetta_fork_point": true`), the server keeps a snapshot exactly there and keeps the parent resident while the children run. On a subagent-heavy workload this cut the children's prefill by a quarter and their time to first token from 14.6 to 9.8 seconds. The total session time didn't change measurably, so this is a latency win more than a throughput one.

**Tool output while the tool runs.** When the agent runs a compiler or a test suite, the output becomes the next prompt. The server can read it as it streams, extending the conversation's state while the tool is still running, so that when the tool exits, only the last lines are left to read. On a build-heavy workload, the wait between the tool finishing and the next token went from 2.3 to 3.1 seconds down to 0.2. This one needs a side channel from the agent to the server, which I've only built inside my own tooling so far.

## Where it doesn't help

If your server never restarts and has memory for every conversation you keep open, persistence adds nothing: the in-memory cache already does the job. On my session recording, a server that stayed up the whole time matched the one that saved state. Persistence still pays for evictions in that setup, but if you have the memory, a resident server is simpler.

The trade-off is the memory the model holds while you're not using it: 81 GB here. Keeping it loaded costs nothing in latency and a lot in RAM. Saving state lets you stop the server freely and come back to the same conversation a few seconds later.

A few other things to know:

- **Saved state is your conversation.** The files hold token ids, which means the text of everything the agent read. Saetta writes them readable only by your user, in a directory only you can open, without encryption. Deleting the directory deletes them.
- **SSD wear is small but real.** At my usage the store writes 50 to 100 GB a day. Against a common 1 TB NVMe drive rated for 600 TB written, that is 3 to 6% of the rating per year. Apple doesn't publish the endurance of its internal drives.
- **Restored isn't always bit-identical.** Loading a state and continuing gives the same tokens as never having stopped, in the case I measured: a clean save and a restore at the same point. Batched GPU kernels aren't bit-identical across batch shapes, so a restore at a different point can drift in the last digits, as any prefix cache can.

## What I'd like from agents

Most of this needs no change to anything but the server. But a small interface would make the rest easy: a session id so the server can key saved state by conversation instead of matching prompts, a hint at the end of a turn saying when the agent expects to come back, the fork point above, and a stream of tool output. Each is optional in both directions. A server that ignores them serves requests as it does today; an agent that doesn't send them gets what prompt matching finds.

Hosted APIs already expose a version of this, with cache breakpoints and a time-to-live. For a local server the equivalent lifetime is days on the SSD, not minutes in memory.

Saetta is open source at [github.com/antonellof/saetta](https://github.com/antonellof/saetta). Persistent state is on by default, and its own coding agent, Saetta Code, resumes and forks sessions on top of it. If you run local agents and your server restarts more than you'd like, it's the cheapest speedup I know of: the model already did the work once, so keep it.
