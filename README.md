# Project 0o Real-Work Test: Local Models on Complex Optimization Problems

*December 2026*

## Summary

We tested three configurations of two open-weight models on a private set of hard engineering problems taken from
real work on the Project 0o inference engine. Every problem is one we had already solved and verified in the engine,
so each answer could be graded against a known-good solution.

| Rank | Model and configuration | Score | Typical reasoning per answer |
| --- | --- | --- | --- |
| 1 | **Qwen3.8-27B, reasoning effort `xhigh`, with reasoning-loop prevention** | **93%** | 45-65k tokens |
| 2 | Qwen3.8-27B, reasoning effort `medium` | 87% | 10-30k tokens |
| 3 | Inkling 2 Mini (reasoning effort default) | 81% | 17-110k tokens |
| 4 | Qwen3.8-27B, reasoning effort `xhigh`, no loop prevention | 80% | 40-150k tokens |

The headline findings:

- **Qwen3.8-27B is the strongest model we tested for this kind of work.** At its highest reasoning effort it produced
  the best answers on every kind of problem, but only when it did not get stuck repeating itself.
- **Its `medium` effort is the best value.** It came within six points of the top score while reasoning three to five
  times less, and it never ran out of budget.
- **Inkling 2 Mini is fast and strong at low-level code, but less reliable on subtle correctness and needs a very
  large reasoning budget.** At smaller budgets it often never reached an answer.
- **Reasoning budget decides the results more than anything else.** Several of the problems could not be finished in
  40k tokens by any model; at 80k-150k most of them were.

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

**Setup.** All models ran locally on an NVIDIA DGX Spark (GB10, 128 GB unified memory) in the Project 0o engine:

- Inkling 2 Mini: the official checkpoint's own NVFP4 expert weights, everything else Q8_0 (a lossless conversion of
  the release). Sampling as recommended by its publisher (temperature 1.0). Default reasoning effort.
- Qwen3.8-27B: Unsloth's dynamic 4-bit GGUF (about 4.8 bits per weight on average), with a DFlash2 draft model for
  speculative decoding. Sampling as recommended by Qwen for coding (temperature 0.6, top-p 0.95, top-k 20).
  Reasoning effort set through the chat template (`xhigh` is Qwen's default; `medium` was set explicitly).
- Output budget (reasoning plus answer) of 40k, 80k, and finally 150k tokens per answer.

## How the models did

### Qwen3.8-27B, `xhigh` with reasoning-loop prevention: 93%

The best results overall. Its code was consistently correct and often more thorough than our own fixes: on one
problem it produced a fully correct solution that also handled edge cases our shipped fix still misses. Its designs
covered details the other models missed.

**Strengths:** writing correct code, low-level and kernel work, careful handling of edge cases, complete designs.

**Weaknesses:**

- **It often fails to explain its work.** It reliably finds the right fix, but tends to skip *why* the failure happens
  at all or how a piece of code is reached. Several answers lost points only for that.
- **Small slips in otherwise correct code.** One answer had a compile error (writing to a loop variable declared
  `const`). Given the compiler output, it fixed it immediately.
- **It reasons for a long time.** 45-65k tokens per answer, about 1.5-2 hours per problem on the Spark when running six
  at once.

### Qwen3.8-27B, `medium`: 87%

Nearly as good as `xhigh` at a fraction of the cost: 10-30k tokens per answer, and it finished every problem with room
to spare. On one problem it gave the only fully correct explanation and fix of any model. It matched our own fixes on
most code problems.

**Weaknesses:** its designs are shallower on the hardest system-design work (it missed details `xhigh` caught), and on
one problem it declared a required part of the task "out of scope" instead of solving it. It also invented a
supporting detail once, contradicting the facts it was given.

This is the setting we would use for everyday work, and switch to `xhigh` for the hardest problems.

### Inkling 2 Mini: 81%

Very good at low-level, bit-exact code and kernel work. It got perfect scores there and, given enough budget, also
solved the hardest code problem perfectly. It is also by far the fastest model per token on our hardware (about 41
tokens/s for a single request versus about 27 for Qwen3.8-27B with speculative decoding).

**Weaknesses:**

- **Subtle correctness.** On the problem that required reasoning about hidden state across a restart, both of its
  answers contained the same off-by-one that would have silently corrupted results, while being confidently argued.
- **Inconsistency.** Its two answers to the same problem were sometimes far apart (a full score and less than half).
- **Budget hunger.** At 40k tokens it finished fewer than half of its answers; at 80k most; one problem needed up to
  110k. At a lower sampling temperature than recommended it fell into reasoning loops, which its publisher also lists
  as a known limitation.

### Qwen3.8-27B, `xhigh` without loop prevention: 80%

When it worked, the same quality as above. But on long design problems it twice fell into a degenerate loop, repeating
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

## Limitations

- Small sample: six problems, one or two answers per problem per configuration. The two `xhigh` rows have one answer
  per problem, so they are less certain than the others.
- Rubric-graded problems were graded by us, against rubrics fixed before seeing any output; the automatically graded
  problems need no judgment.
- One quantization per model, on one machine. Qwen3.8-27B ran as a lossy 4-bit quantization; a higher-precision file
  might score differently.
- The problems are all from one domain (inference-engine development). We make no claims about other kinds of work.
