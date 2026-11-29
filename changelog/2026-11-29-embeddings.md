---
date: 2026-11-29
slot: embeddings
type: challenged
title: Harrier-OSS v1 27B added as challenger; Nemotron-3-Embed-8B's RTEB claim flagged
  as stale
old: null
new: Harrier-OSS v1 27B
sources:
- https://huggingface.co/nvidia/Nemotron-3-Embed-8B-BF16
---
Nemotron-3-Embed-8B keeps the title, but on thinner evidence than when it took it.

The #1 RTEB placing behind the pick is NVIDIA's own snapshot from 16 July 2026, computed over the 16 public RTEB tasks the model card reports, not a placing on the live RTEB(beta) multilingual board — which runs 30 tasks across 22 languages, ranks by Borda count of per-task ranks rather than mean score, and has had its private column suspended since January 2026. Four months on, that figure is unmatched rather than freshly won, and our own caveat text previously described it as a score "on the retrieval-only board", which it is not. That wording is corrected.

The nearest challenger is now Microsoft's Harrier-OSS v1 27B. The Prompt20 compilation, last updated 18 November 2026, puts it first on a 74.27 MTEB average and 78.27 retrieval nDCG@10, ahead of Tencent's KaLM-Embedding-Gemma3-12B-2511 (72.3 / 75.7), with Nemotron third on retrieval at 75.5. Microsoft's own card claims state-of-the-art on Multilingual MTEB v2 at release on a 74.3 average, with no task count or rival scores given.

That is not yet enough to move the title. It is one third-party compilation plus a vendor card, with no second independent board corroborating, and Harrier publishes no RTEB figure at all — so on this slot's principal criterion the two models have never been compared directly. Separately, November coverage reportedly places voyage-4-large top of the live retrieval-only board; we could not read that board directly, so it is noted, not relied on. Both need a readable, independent run before the title moves.
