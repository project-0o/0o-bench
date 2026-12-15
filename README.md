# Important note
0o-bench is going to be rebuilt soon to measure model performance in several (likely 3) categories.<br><br>
The goal of 0o-bench is *not* to measure the intelligence of models ranking every single model individually, the goal is instead to rank models in their ability to produce genuine, quality work, capable of deployment.

# Project 0o Real-Work Test: Local Models on Complex Optimization Problems

## Summary

0o-bench is our custom bench for ranking models based on genuine usability in challenging Software-engineering tasks. A model achieving a score of 100 represents 

| Rank | Model and configuration | Score |
| --- | --- | --- |
| 1 | Qwen4-35B-a3b (Q4_K_M), reasoning effort `xhigh`, with reasoning-loop prevention | 100% |
| 2 | Qwen4-35B-a3b (Q4_K_M), reasoning effort `high`, with reasoning-loop prevention | 93.3% |
| 3 | Qwen3.8-27b (Q4_K_M), reasoning effort `xhigh`, with reasoning-loop prevention | 96.7% |
| 4 | Qwen3.8-27b (Q4_K_M), reasoning effort `medium`, with reasoning-loop prevention | 90% |
| 5 | Ternary Bonsai 2.5 27B (PTQ1_0), reasoning effort `xhigh`, with reasoning-loop prevention | 86.7% |
| 6 | Ornith-1.5-9b (Q4_K_M), reasoning effort `on`, with reasoning-loop prevention | 73.3% |
| 7 | Ornith-1.5-35b-a3b (Q4_K_M), reasoning effort `on`, with reasoning-loop prevention | 70% |
| 8 | Nanbeige-4.3-3b (Q4_K_M), reasoning effort `on`, with reasoning-loop prevention | 66.7% |
