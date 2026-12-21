---
date: 2026-12-20
slot: llm-coding
type: changed
title: Claude Fable 5.2 takes the coding title from Claude Opus 5.5
old: Claude Opus 5.5
new: Claude Fable 5.2
sources:
- https://www.tbench.ai/leaderboard/terminal-bench/2.1
- https://www.anthropic.com/claude
- https://www.anthropic.com/claude/opus
- https://artificialanalysis.ai/
- https://www.vals.ai/
---
The case for Opus 5.5 has thinned out on every measure this slot tracks. On the official Terminal-Bench 4.1 table it is no longer alone at the top: it ties Claude Fable 5.2 at 65.8% among model entries, with Copilot Fusion ahead on 71.2% in the GitHub Copilot harness. On Vals' current Terminal-Bench 4.1 board (updated 12 December 2026) Opus 5.5 has slipped to eighth on 62.12%, while Fable 5.2 is second on 66.16%. On repo-scale work, FrontierCode 2.0 puts Fable 5.2 on 49.1% against Opus 5.5's 45.5%. And Artificial Analysis's Coding Agent Index no longer has Opus 5.5 sharing the lead: Antigravity CLI with Gemini 4 Neon is on 59 and Claude Code with Fable 5.2 on 58, the top model entry.

So Fable 5.2 matches or beats the outgoing pick on all three criteria, across more than one board and holding across dates. That is enough to move the title.

The complication is GPT-6.3 Astra, which leads Vals' 4.1 board on 71.72% and its archived 4.0 board on 68.69%. That is a real lead, but it is one evaluator and one harness (mini-swe-agent); Astra does not appear in the official 4.1 top ranks, sits fifth on AA's Coding Agent Index via Codex, and has no repo-scale number yet. It is listed here as the challenger rather than the holder.

As ever, harnesses are not interchangeable: Vals runs everything through mini-swe-agent, the official table runs each model in its own CLI. Match the board to your setup before reading much into two or three points.
