# Important note
0o-bench is going to be rebuilt soon to measure model performance in several (likely 3) categories.<br><br>
The goal of 0o-bench is *not* to measure the intelligence of models ranking every single model individually, the goal is instead to rank models in their ability to produce genuine, quality work, capable of deployment.

# Project 0o Real-Work Test: Local Models on Complex Optimization Problems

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
| 7 | Qwen3.5-9B (Q4_K_M), reasoning on, with loop prevention | 11% | 13k average |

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
