---
date: 2026-12-20
slot: embeddings
type: challenged
title: Qwen3-Embedding-8B challenges Nemotron-3-Embed-8B for best text embeddings
old: null
new: Qwen3-Embedding-8B
sources:
- https://huggingface.co/Qwen/Qwen3-Embedding-8B
- https://huggingface.co/nvidia/Nemotron-3-Embed-8B-BF16
- https://huggingface.co/spaces/mteb/leaderboard
---
Qwen3-Embedding-8B would take this title on today's evidence, but the case has not yet cleared our bar for a change, so it is recorded as the challenger for now. The adjudicator's reasoning:

The title moves to Qwen3-Embedding-8B. The deciding point is that Nemotron-3-Embed-8B no longer leads either benchmark named in this slot's criteria. On the live RTEB beta multilingual board, read on 23 November 2026, Qwen3-Embedding-8B ranked first overall at 0.6937 mean nDCG@10 and was one of only two models scored on every task then in the benchmark, with our pick third. On MTEB Multilingual v2, harrier-oss-v1-27b sits first at 74.27 (confirmed again on a 28 November 2026 reading) and the pick has no complete entry.

That leaves two challengers splitting the boards. Qwen3-Embedding-8B is ahead on more of this slot's criteria: it leads the RTEB board, the principal retrieval criterion here, and it wins the dimension/cost trade-off with Apache-2.0 weights, a 32K context and up to 4,096 dimensions user-definable down to 32. Harrier-OSS v1 is 27B and still publishes no RTEB run, so the main criterion remains untested for it; it stays listed as a challenger on the strength of its MTEB Multilingual v2 placing.

Two caveats to carry. RTEB ranks by Borda count of per-task ranks, so first place is a board position rather than a win on every task, and the private column has been removed since January 2026. The board has also grown to 34 tasks across 26 languages since the November reading, and neither Qwen nor the outgoing pick has been re-read on that basis. The old 78.46 figure for Nemotron was always a vendor snapshot of a 16-task public subset, not a live placing.
