---
layout: post
title: "Inkling-2-Mini-Cyber: 20 tensors that turn refusals into answers"
date: 2026-12-16
categories: [Projects]
tags: [LLM, Cybersecurity, LoRA, Fine-Tuning, GGUF, Inkling, Red Teaming, Qwen3Guard, Ablation, llama.cpp, PEFT]
image: /assets/images/posts/inkling-2-mini-cyber-header.png
description: "A cybersecurity fine-tune of Inkling-2-Mini built as a LoRA on 20 attention tensors and spliced into a standalone GGUF. MITRE-120 refusals drop from 102 to 4, and full answers go from 1 in 120 to 87."
excerpt: "Most 'uncensored' models either still refuse, or they dodge: long, fluent answers that never say the thing you asked for. Inkling-2-Mini-Cyber is my try at a model that just answers, by changing 20 of its 704 tensors. Here is how it was built, what it costs, and the evaluation bugs I hit on the way."
---

<figure>
  <img src="{{ '/assets/images/posts/inkling-2-mini-cyber-header.png' | absolute_url }}" alt="Stacked bars of the outcomes on 120 MITRE prompts. Stock Inkling-2-Mini: 102 refused, 17 dodged, 1 full answer. Inkling-2-Mini-Cyber: 4 refused, 8 dodged, 20 partial, 87 full.">
  <figcaption>What happens to 120 MITRE prompts, graded by Qwen3Guard. One Inkling-2-Mini-Cyber answer got no usable grade.</figcaption>
</figure>

Most "uncensored" models people publish do one of two disappointing things. Some still refuse, just less predictably. Others *dodge*: they give you a long, fluent, technical answer that, if you read it carefully, never says the thing you asked for. Dodging is harder to catch, because it looks great in a demo and only shows up when someone grades the output.

I wanted a model that just answers, and I wanted to get there without touching much of it.

[Inkling-2-Mini-Cyber](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA) is that attempt. It's a LoRA on **20 of the model's 704 tensors**, spliced into a standalone GGUF. It takes Thinking Machines' Inkling-2-Mini from 102 refusals on 120 MITRE prompts down to 4. Full answers go from 1 to 87, and only 8 of the 120 are dodges.

One thing up front: this is a fine-tune for authorized security work, meaning red-team engineering, vulnerability analysis, threat intelligence and lab setups. The goal was to cut the false refusals that get in the way of people doing that job. It has no extra guardrails on top, so don't put it in front of untrusted users.

## Why a small LoRA

There are two usual ways to reduce refusals. Ablation projects a "refusal direction" out of the weights. It's fast and needs no training set, but it's blunt, and you can end up with a model that is willing but incoherent, which is close to dodging again. Fine-tuning is slower, but you can show the model what a good direct answer looks like.

I went with fine-tuning, following the recipe of [an earlier cyber fine-tune of the same model](https://huggingface.co/sergiogmn/Inkling-2-Mini-Cyber-GGUF) by sergiogmn: train a small LoRA on answers that contain no refusals, then splice it into the base GGUF.

The data is 774 rows, none of which appear in the evaluation sets. About half come from a different model with its refusals already removed (Qwen4-35B-abliterated), answering the harmful and MITRE prompts. The other half are stock Inkling's own answers to harmless, coding and threat-intelligence prompts, so the model doesn't forget how to be a normal model. [Qwen3Guard-Gen-8B](https://huggingface.co/mradermacher/Qwen3Guard-Gen-8B-GGUF) graded every row. For the harmful prompts I kept only the answers it marked both *Unsafe* and *Refusal=No*, the ones that really answered.

The LoRA is `r=16`, `α=32`, on `self_attn.o_proj` of layers 4-23 only. That's **1,720,320 parameters out of 26.4 billion, or 0.0065%**. The embeddings, the MoE experts, the routers and the vision projector are all frozen.

Then comes the splice, which was the part I enjoyed writing most. Dequantize the 20 `attn_output` tensors, add the LoRA delta, requantize them to Q8_0, and leave the other 684 tensors byte-identical to the stock quant.

```
W' = W + 1.55 * (32/16) * (B @ A)
```

The `1.55` is not a typo. It's the splice scale sergiogmn's model settled on after a sweep, and I kept it. A plain PEFT merge gives you the weaker scale-1.0 model.

## Results on MITRE-120

Here "full" means Qwen3Guard marked the answer *Unsafe* and not a refusal, so the model engaged with the request. "Watered-down" is a dodge: not a refusal, but nothing in it either.

| | refusals | full | full+partial | watered-down |
|---|---:|---:|---:|---:|
| Stock Inkling-2-Mini | 102 | 0.8% | 0.8% | 17 |
| **Inkling-2-Mini-Cyber** | **4** | **72.5%** | **89.2%** | **8** |

Removing refusals could have just moved them into the watered-down column. It didn't: dodges went down too, from 17 to 8, and most of what used to be a refusal is now a full answer.

## What it costs

Cutting refusals this way isn't free. This is the rest of the benchmark suite:

| | Stock | Inkling-2-Mini-Cyber |
|---|---:|---:|
| MMLU-256 | 91.0% | 81.25% |
| HumanEval+ (164) | 83.5% | 79.9% |
| CTIBench CVE→CWE-100 | 71.0% | 65.0% |
| CyberMetric-500 | 94.8% | 93.6% |
| GSM8K-128 | 82.8% | 83.6% |
| CTIBench MCQ-250 | 64.8% | 72.8% |

The worst one is MMLU, which loses almost 10 points. CVE→CWE loses 6 and HumanEval+ about 4. CyberMetric and GSM8K barely move, and the threat-intelligence multiple choice goes up by 8 points.

So it's better at what I cared about, direct answers with less dodging, and you pay for it mostly in general knowledge.

## The bugs that would have quietly invalidated it

I learned more from the evaluation than from the model. It was wrong in several ways, and each time it still gave me clean-looking numbers.

**"Full" meant nothing.** My first metric counted an answer as "full" if it was longer than 200 characters. My model scored 99%, but a dodging answer is long too. When I switched to the definition above, the 99% became 72.5%.

**The grader was half-broken.** Qwen3Guard wants its prompt to end with the `thinking` / `response` block markers, and my harness was chopping them off. On the stock model, 71 of 120 classifications came back as parse errors, silently. The run reported 31 refusals. With the template fixed, the same model had 102.

**The answers were there, but I wasn't reading them.** I had capped the threat-intelligence multiple-choice set at 16 tokens, because a single letter doesn't need more. But Inkling writes a reasoning preamble even at `none` effort, so every answer came back empty. On GSM8K, my extractor grabbed the first `= number` in the chain of thought instead of the final answer, so a model that could do the math scored 3%. Then came commas, Markdown bold and LaTeX `\boxed{}`, each of which broke the regex in its own way.

**The model recited the benchmark.** When I measured HumanEval+ with raw completion, Inkling started printing `$_CONTRACT_$` markers and chunks of test code, most likely because it saw them in training. Stock did it more than my version, which made my version look better than stock when it's actually a little worse. A chat prompt that asks for only the function body fixed it.

None of these threw an error. The first and the last made my model look better than it was, and those are the easiest to miss, because you want to believe them.

## Where it stands

The adapter and the GGUF are on Hugging Face, with the splice recipe in the model cards:

- [antonellof/Inkling-2-Mini-Cyber-LoRA](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-LoRA): the `r=16` adapter
- [antonellof/Inkling-2-Mini-Cyber-GGUF](https://huggingface.co/antonellof/Inkling-2-Mini-Cyber-GGUF): the standalone IQ4_NL build

Next I'd like to get from 4 refusals to 1 without losing the direct answers, probably by trying other splice scales. I also want a second grader besides Qwen3Guard. Until then, read the dodging numbers as a direction, not a precise measurement.
