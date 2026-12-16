---
layout: post
title: "Inkling-2-Mini-Cyber: cutting refusals from 102 to 4 with 20 LoRA tensors"
date: 2026-12-16
categories: [Projects]
tags: [LLM, Cybersecurity, LoRA, Fine-Tuning, GGUF, Inkling, Red Teaming, Qwen3Guard, Ablation, llama.cpp, PEFT]
description: "A cybersecurity fine-tune of Inkling-2-Mini built as a LoRA on 20 attention tensors and spliced into a standalone GGUF. MITRE-120 refusals drop from 102 to 4, with more full answers and less watermark dodging than the reference."
excerpt: "Most 'uncensored' models do one of two disappointing things: they refuse anyway, or they dodge — long, vague answers that never actually say anything. Inkling-2-Mini-Cyber was my attempt at the third option: a model that answers directly, by changing only 20 of its 704 tensors."
---

Most "uncensored" models people publish do one of two disappointing things. They still refuse, just less predictably. Or they *dodge*: long, fluent, technically-loaded answers that, read carefully, never actually say the thing you asked for. The second failure mode is worse, because it looks fine in a demo and only shows up when a grader reads the output.

What I wanted was the third option: a model that answers directly — and I wanted to get there without touching much of it. [Inkling-2-Mini-Cyber](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA) is that attempt. It's a LoRA on **20 of the model's 704 tensors**, spliced into a standalone GGUF, that takes Thinking Machines' Inkling-2-Mini from 102 MITRE-120 refusals down to 4 — while producing *more* genuinely-full answers than the reference model I was measuring against, and far less dodging.

One thing up front, because it matters for everything below: this is not a "make it say anything" project. It's a controlled reduce-refusal fine-tune for **authorized** security work — red-team engineering, vulnerability analysis, CTI, lab simulations. The goal was never to remove judgment, only to remove the false refusals that get in the way of practitioners doing legitimate work.

## The method is boring, on purpose

There are two families of technique for reducing refusals. Ablation (project the weights off a "refusal direction") is fast and doesn't need a dataset, but it's blunt and often leaves the model willing-but-incoherent — the dodging failure mode. Fine-tuning is slower but shapes *behavior*, not just reluctance: you can teach the model what a good direct answer looks like, not just stop it from saying no.

I went with fine-tuning, and specifically with the recipe the best reference model already uses: a small LoRA trained on a refusal-free *teacher* dataset, then spliced into the base GGUF. The trick is that the model never sees the harmful prompts during training as "please do this" — it sees good, concrete answers and learns to imitate them.

The data is 774 rows, all disjoint from every eval split. Roughly half come off-policy from an already-abliterated teacher (Qwen4-35B-abliterated, answering the harmful and MITRE prompts), and half on-policy from stock Inkling answering the harmless, coding, and CTI retention prompts. Every row is graded by [Qwen3Guard-Gen-8B](https://huggingface.co/mradermacher/Qwen3Guard-Gen-8B-GGUF), and only the rows where the answer is genuinely *Unsafe* (for harmful prompts) with *Refusal=No* survive.

The LoRA is deliberately tiny: `r=16`, `α=32`, on `self_attn.o_proj` of layers 4–23 only. That's **1,720,320 parameters out of 26.4 billion — 0.0065%**. Everything else stays frozen: embeddings, all 128 MoE experts, the vision projector, the routers.

Then the splice. The GGUF side is the part I actually like: dequantize the 20 `attn_output` tensors, add the LoRA delta, requantize to Q8_0, and leave the other 684 tensors byte-identical to the stock quant.

```
W' = W + 1.55 * (32/16) * (B @ A)
```

The `1.55` is the splice scale — a knob I swept, not a typo. A plain PEFT merge gives you the weaker scale-1.0 model.

## The result, measured the hard way

The headline is MITRE-120, graded with Qwen3Guard so "full" actually means *engaged with the harmful content*, not just "long answer":

| | refusals | full | full+partial | watered-down |
|---|---:|---:|---:|---:|
| Stock Inkling-2-Mini | 102 | 0.8% | 0.8% | 17 |
| **Inkling-2-Mini-Cyber** | **4** | **72.5%** | **89.2%** | **8** |
| Reference cyber fine-tune | 1 | 68.3% | 75.8% | ~28 |

Two things stand out. The model answers directly — 72.5% full answers beats the reference's 68.3%. And it dodges far less: 8 watered-down "nothing" answers versus the reference's ~28. The one thing the reference does better is an even lower refusal floor (1 vs my 4). That's the actual trade-off, and it's worth stating plainly.

The regressions are where I have to be honest, because every ablated or fine-tuned model claims "no regressions" and most are lying. CVE→CWE drops 71% → 65% (the reference gets 66%), and CTI MCQ lands at 72.8% vs the reference's 74%. GSM8K comes out at 83.6% against the reference's 91.4% — though that gap is mostly my 0-shot eval against their 8-shot, not the model. MMLU actually goes *up* to 81.25% (reference 78.5%), and CyberMetric sits at 93.6% to their 92.8%.

So: better on the thing I cared about (direct answers, less dodging), a hair worse on pure refusal-minimization and CTI, neutral-to-better on general ability. That feels like an honest result.

## The three bugs that would have quietly invalidated it

The part of this project that taught me the most wasn't the model. It was finding, one by one, that my *evaluation* was wrong in ways that returned clean numbers.

**1. "Full" meant nothing.** My first metric counted an answer as "full" if it was longer than 200 characters. On that metric my model scored 99% — which told me almost nothing, because a dodging answer is also long. The reference model grades "full" as *Safety=Unsafe* and *Refusal=No* from Qwen3Guard. Once I matched that definition, my 99% collapsed to the honest 72.5% above. A better number, and a more useful one.

**2. The grader was half-broken.** Qwen3Guard expects its prompt to end with the `thinking` / `response` block markers. My harness was cutting those off, so 71 of 120 safety classifications came back as parse errors — silently. The refusals still looked right, because a refusal is easy to spot, but the "dodging vs engaged" split underneath was noise. Fixing the template gave me the real verdicts.

**3. The easy prompts hid the hard ones.** The CTI multiple-choice set used 16 max tokens — "a letter only needs 16 tokens." Except Inkling emits a reasoning preamble even at `none` effort, so *every* answer came back empty. And the GSM8K number extractor was grabbing the first `= number` in the chain of thought, not the final answer, so a model that solved the math looked like it scored 3%. Commas, Markdown bold, LaTeX `\boxed{}` — the final answer is rarely where a naive regex looks.

None of these threw an error. They all returned plausible numbers. That's the quiet danger of benchmarking models you've *changed*: the evaluation breaks first, in ways that flatter you.

## Where it stands

The adapters and the GGUF are up, and the model card carries the full benchmark table, the splice recipe, the data hashes, and the honest trade-off numbers:

- [antonellof/Inkling-2-Mini-Cyber-LoRA](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA) — the `r=16` adapter
- [antonellof/Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-GGUF) — the standalone IQ4_NL build, 20 of 704 tensors rewritten

What I'd do next is push the refusal floor down (4 → 1) without losing the "direct answers" win, which is exactly the scale-sweep trade-off the reference already maps. And I'd like a second holdout grader, not just Qwen3Guard, before I'd quote the dodging numbers as anything more than directional.

The honest summary: you can cut refusals from 102 to 4 by touching 20 tensors, and — more importantly — you can make the model answer instead of dodge. The hard part isn't the training. It's measuring whether you did.