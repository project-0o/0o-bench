# Project 0o Real-Work Test: Local Models on Complex Optimization Problems

*December 2026*

## Summary

0o-bench is our custom bench for ranking models based on genuine usability in challenging Software-engineering tasks. Each problem is one we've already encountered and solved in the Project 0o inference engine, so each answer could be graded against a known-good solution.

| Rank | Model and configuration | Score | Typical reasoning per answer |
| --- | --- | --- | --- |
| 1 | **Qwen3.8-27B (UD-Q4_K_M), reasoning effort `xhigh`, with reasoning-loop prevention** | **93%** | 56k average |
| 2 | Qwen3.8-27B (Q4_K_M-0o-max), reasoning effort `xhigh`, with reasoning-loop prevention | 88% | 59k average |
| 3 | Qwen3.8-27B (UD-Q4_K_M), reasoning effort `medium` | 87% | 18k average |
| 4 | Inkling-2-Mini (reasoning effort default) | 86% | 46k average |
| 5 | Ternary Bonsai 2.5 27B (PTQ1_0), reasoning effort `xhigh`, with reasoning-loop prevention | 84% | 54k average |
| 6 | Qwen3.8-27B (UD-Q4_K_M), reasoning effort `xhigh`, no loop prevention | 80% | 82k average |

The headline findings:

- **Qwen3.8-27B is the best model we've tested so far** At its highest reasoning effort it produced
  the best answers on every kind of problem, but only when it did not get stuck repeating itself.
- The `medium` effort is the best balance It came within six points of the top score while reasoning three to five
  times less.
- Inkling 2 Mini is fast and strong at low-level code, but less reliable on subtle correctness and reasons a substantial amount.

## The test

The Project 0o real-work test consists of complex optimization and correctness problems from the development of a
GGUF inference engine (a llama.cpp fork): low-level data-layout work, GPU kernel code, server behavior under load, and
memory/performance design. Each problem gives the model the real code as it was *before* we fixed it, plus the
symptoms, and asks for a diagnosis and a fix. The model has no tools, no repository access, and no access to our
solutions; everything it needs is in the prompt.

**We are not publishing the problems, prompts, or per-problem results.** The point of the test is to measure whether a
model can do our actual work, and that only stays meaningful if no model has been trained on it. The problems were
never published as question/answer pairs anywhere.

**Grading.** Some problems are graded fully automatically: the model's code is compiled or executed and checked
against a reference implementation on many inputs, bit for bit where that applies. The others are graded against
rubrics written before any model output was seen, listing exactly what earns a point (root cause, correct fix,
safety argument, and so on). Only the final answer is graded; reasoning is not. An answer that runs out of tokens
before answering scores zero. Code that does not compile scores zero; we allowed one follow-up turn with the
compiler's error output, the way a developer would report it, and counted the corrected answer.

**Scoring.** Each problem is scored as a fraction of its points, and the overall score is the average over problems,
each weighted equally. Where a configuration answered each problem twice, both answers count.

**Setup.** All models ran locally on an NVIDIA DGX Spark in the Project 0o engine:

- Inkling 2 Mini: the official checkpoint's own NVFP4 expert weights, Default reasoning effort.
- Qwen3.8-27B: Unsloth's dynamic 4-bit GGUF, with a DFlash2 draft model for speculative decoding. Sampling as recommended by Qwen for coding (temperature 0.6, top-p 0.95, top-k 20).
- Ternary Bonsai 2.5 27B: PrismML's ternary release (PTQ1_0)

## How the models did

### Qwen3.8-27B, `xhigh` with reasoning-loop prevention: 93%

**Strengths:** This model did great at writing functioning code and following through thoroughly on difficult tasks. This is the best for truly difficult problems and tasks.

**Weakness** The only real/consistent struggle with this model is explaining it's work (this can likely be resolved by just *asking* the model why it decided to approach things the way it did) otherwise can feel particularly slow waiting for this model to finish it's work.

### Qwen3.8-27B, `medium`: 87%

**Strengths:** This model and config were nearly as good as xhigh for a fraction of the cost and time, very decent work.

**Weaknesses:** its designs are shallower on the hardest system-design work (it missed details `xhigh` caught), and on
one problem it declared a required part of the task "out of scope" instead of solving it. It also invented a
supporting detail once, contradicting the facts it was given.

This is the setting we would use for everyday work, and switch to `xhigh` for the hardest problems.

### Ternary Bonsai 2.5 27B, `xhigh` with reasoning-loop prevention: 84%

answers finished on their own (30-80k tokens, about 51k typical); the loop prevention never had to act.

**Strengths:** low-level and data-layout code, precise bug finding, complete designs with the right edge cases.

**Weaknesses:**
- Model still struggles to explain the process (could again be resolved by asking the model yourself though)
- Failures were typically small issues a compiler would catch.
- Less consistent than Qwen3.8-27b.

### Inkling 2 Mini: 81%

**Strengths:** Very good at low-level, bit-exact code and kernel work. It got perfect scores there and, given enough budget, also
solved the hardest code problem perfectly. It is also by far the fastest model per token.

**Weaknesses:**

- **Subtle correctness.** On the problem that required reasoning about hidden state across a restart, both of its
  answers contained the same off-by-one that would have silently corrupted results, while being confidently argued.
- **Inconsistency.** Its two answers to the same problem were sometimes far apart (a full score and less than half).
- **High reasoning.** This model used the most reasoning tokens (excluding qwen3.8-27b xhigh without loop prevention) and performed worse than medium which was decently fast and token efficient.

### Qwen3.8-27B, `xhigh` without loop prevention: 80%

When it worked it had the same quality as above. But on long design problems it twice fell into a degenerate loop, repeating
the same sentence with one word changed. Once it recovered by itself after wasting about 30k tokens; once it never
recovered and used its entire 150k-token budget without answering. That single failure is the difference between this
row and the top one.

## Reasoning-loop prevention

To make `xhigh` usable without that risk, we added an engine option, `--reasoning-loop-prevention`. While the model is
reasoning, the engine watches for the same short span of text repeating many times in a short window. The first time,
it adds a short note to the model's own reasoning saying that it is going in circles and should move on; if it loops
again, the reasoning is ended and the model writes its answer from what it has. Nothing else changes: not the prompt,
the sampling, the effort level, or the budget, and the final answer is never touched.

We set its thresholds from recorded reasoning: in replays of all our recorded answers it caught both real loops (about
5k tokens after they started) and never triggered on healthy reasoning, including code drafts, tables, and lists that
naturally repeat. In the scored run it never had to act; the loops simply did not occur that time, so the gap between
the two `xhigh` rows reflects that run's luck, not a quality change caused by the option. Its value is that when a loop
does happen, it costs a few thousand tokens instead of the whole answer.

## Practical notes

- **Give reasoning models a large budget for hard problems.** At 40k tokens most answers to our hardest problems never
  arrived. Clients with a fixed per-response cap (for example 32k) will cut off high-effort reasoning on hard tasks.
- **Reasoning effort is a real dial.** For Qwen3.8-27B, `medium` costs a third to a fifth of the tokens of `xhigh` for
  most of the quality. Project 0o maps the reasoning-effort field of OpenAI and Anthropic clients to the model's own
  levels, so it can be changed per request.
- **Use the publisher's recommended sampling.** Inkling 2 Mini at a lower temperature than recommended looped far more
  often.
