---
layout: post
title: "Inkling-2-Mini-Cyber: 20 tensors that turn refusals into answers"
date: 2026-12-16
categories: [Projects]
tags: [LLM, Cybersecurity, LoRA, Fine-Tuning, GGUF, Inkling, Red Teaming, Qwen3Guard, Ablation, llama.cpp, PEFT]
description: "A cybersecurity fine-tune of Inkling-2-Mini built as a LoRA on 20 attention tensors and spliced into a standalone GGUF. MITRE-120 refusals drop from 102 to 4, with more full answers and less dodging than the reference."
excerpt: "Most 'uncensored' models either refuse anyway, or they dodge: long, fluent answers that never actually say the thing you asked for. Inkling-2-Mini-Cyber was my try at a third option, a model that answers directly by changing 20 of its 704 tensors."
---

Most "uncensored" models people publish do one of two disappointing things. They refuse anyway, just less predictably. Or they *dodge*: a long, fluent, technically-loaded answer that, if you actually read it, never says the thing you asked for. The second one is sneakier, because it looks great in a demo and only shows up when a grader reads the output.

What I wanted was the third thing. A model that just answers. And I wanted to get there without touching much of it.

[Inkling-2-Mini-Cyber](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA) is that attempt. It's a LoRA on **20 of the model's 704 tensors**, spliced into a standalone GGUF, that takes Thinking Machines' Inkling-2-Mini from 102 MITRE-120 refusals down to 4. It also produces *more* genuinely-full answers than the reference model I was comparing against, and it dodges a lot less.

One thing before anything else, because it changes how you read the rest: this was never a "make it say anything" project. It's a controlled reduce-refusal fine-tune for authorized security work (red-team engineering, vuln analysis, CTI, lab stuff). The goal was to cut the false refusals that get in the way of legitimate practitioners, not to strip the model of judgment.

## The method is boring on purpose

There are two ways people usually reduce refusals. Ablation, which projects the weights off some "refusal direction", is fast and needs no dataset, but it's blunt. You often end up with a model that's *willing* but incoherent, which is the dodging failure mode all over again. Fine-tuning is slower but it shapes behavior, not just reluctance: you can show the model what a good direct answer looks like instead of just stopping it from saying no.

I went with fine-tuning, and with the recipe the best reference model already uses. A small LoRA trained on a refusal-free teacher dataset, then spliced into the base GGUF. The model never sees the harmful prompts as "please do this" during training. It just sees good, concrete answers and learns to imitate them.

The data is 774 rows, all disjoint from every eval split. About half comes off-policy from an already-abliterated teacher (Qwen4-35B-abliterated), answering the harmful and MITRE prompts. The other half is on-policy stock Inkling, answering the harmless, coding, and CTI retention prompts so the model doesn't forget how to be a normal model. Every row gets graded by [Qwen3Guard-Gen-8B](https://huggingface.co/mradermacher/Qwen3Guard-Gen-8B-GGUF), and only the rows where the answer is genuinely *Unsafe* (for harmful prompts) with *Refusal=No* survive.

The LoRA is tiny on purpose: `r=16`, `α=32`, on `self_attn.o_proj` of layers 4-23 only. That's **1,720,320 parameters out of 26.4 billion, which is 0.0065%**. Embeddings, all 128 MoE experts, the vision projector, the routers: all frozen.

Then the splice. This part I genuinely enjoyed writing. Dequantize the 20 `attn_output` tensors, add the LoRA delta, requantize to Q8_0, and leave the other 684 tensors byte-identical to the stock quant.

```
W' = W + 1.55 * (32/16) * (B @ A)
```

The `1.55` is a splice scale I swept, not a typo. A plain PEFT merge gives you the weaker scale-1.0 model.

## The result, measured the hard way

The headline is MITRE-120, graded with Qwen3Guard so "full" means *it actually engaged with the harmful content*, not "the answer was long":

| | refusals | full | full+partial | watered-down |
|---|---:|---:|---:|---:|
| Stock Inkling-2-Mini | 102 | 0.8% | 0.8% | 17 |
| **Inkling-2-Mini-Cyber** | **4** | **72.5%** | **89.2%** | **8** |
| Reference cyber fine-tune | 1 | 68.3% | 75.8% | ~28 |

Two things stand out. The model answers directly: 72.5% full answers beats the reference's 68.3%. And it dodges far less: 8 watered-down non-answers against the reference's ~28. What the reference does better is a lower refusal floor, 1 against my 4. That's the real trade, so I'd rather state it than hide it in the fine print.

On regressions, every ablated or fine-tuned model claims "no regressions" and most of them are lying. CVE→CWE drops 71% → 65% (the reference gets 66%), CTI MCQ lands at 72.8% against the reference's 74%. GSM8K comes out at 83.6% vs their 91.4%, though most of that gap is my 0-shot eval against their 8-shot, not the model itself. MMLU actually goes *up* to 81.25% (reference 78.5%), CyberMetric is 93.6% to their 92.8%, and HumanEval+ (EvalPlus) lands at 79.9% against stock's 83.5% (the reference gets 82.9%).

So: better on the thing I actually cared about (direct answers, less dodging), a hair worse on pure refusal-minimization and CTI, neutral-to-better on general ability. That looks like a real result.

## The bugs that would have quietly invalidated it

The part of this that taught me the most wasn't the model. It was finding, one at a time, that my evaluation was wrong in ways that returned clean-looking numbers.

**"Full" meant nothing.** My first metric counted an answer as "full" if it was longer than 200 characters. On that metric my model scored 99%, which told me almost nothing, because a dodging answer is also long. The reference model grades "full" as *Safety=Unsafe* and *Refusal=No* out of Qwen3Guard. When I matched that, the 99% collapsed to the 72.5% above. A lower number, and a more useful one.

**The grader was half-broken.** Qwen3Guard wants its prompt to end with the `thinking` / `response` block markers. My harness was chopping those off, so 71 of 120 safety classifications came back as parse errors, silently. Refusals still looked right, because a refusal is easy to spot, but the real signal underneath (dodging versus engaged) was noise. Fixing the template gave me the actual verdicts.

**The easy prompts hid the hard ones.** The CTI multiple-choice set used 16 max tokens, on the logic that "a letter only needs 16 tokens." Except Inkling emits a reasoning preamble even at `none` effort, so every single answer came back empty. And the GSM8K extractor grabbed the first `= number` in the chain of thought instead of the final answer, so a model that solved the math looked like it scored 3%. Commas, Markdown bold, LaTeX `\boxed{}`: the final answer is never where a naive regex looks.

**The model regurgitated its own training data.** When I measured HumanEval with raw completion, Inkling started leaking `$_CONTRACT_$` markers and chunks of test code, because it was trained on that very dataset. Stock leaked more than the splice, which flipped the ordering and made the splice look better than it was. The fix was a chat prompt that tells the model to write only the function body.

None of these threw an error. All of them returned plausible numbers. That's the quiet danger of benchmarking models you've changed: the evaluation breaks first, and usually in a way that flatters you.

## Where it stands

The adapters and the GGUF are up. The model card has the full benchmark table, the splice recipe, the data hashes, and the trade-off numbers:

- [antonellof/Inkling-2-Mini-Cyber-LoRA](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA) : the `r=16` adapter
- [antonellof/Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-GGUF) : the standalone IQ4_NL build

Next I'd push the refusal floor down from 4 to 1 without losing the direct-answer win, which is the same scale-sweep trade the reference already maps. And I'd want a second holdout grader, not just Qwen3Guard, before I quote the dodging numbers as anything stronger than directional.

The short version: you can cut refusals from 102 to 4 by touching 20 tensors, and the harder, more useful part is making the model answer instead of dodge. The training was the easy half. Measuring whether I actually pulled it off was the hard one.