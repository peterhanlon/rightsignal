---
date: 2026-12-13
slot: tts-open-weight
type: challenged
title: Fish Audio Drama 3 challenges BreezeBlue Breeze TTS 2 Open Weights for best
  open-weight tts
old: null
new: Fish Audio Drama 3
sources:
- https://artificialanalysis.ai/text-to-speech/leaderboard
- https://huggingface.co/BreezeBlue/Breeze-TTS-2
---
Fish Audio Drama 3 would take this title on today's evidence, but the case has not yet cleared our bar for a change, so it is recorded as the challenger for now. The adjudicator's reasoning:

Breeze TTS 2 was picked for leading the open-weight field on the Artificial Analysis provider-voice board. It no longer does. On the live board it scores 1231, which puts it third among open-weight models behind Fish Audio Drama 3 (1280, tenth overall) and Drama 3 Preview (1241), with Ming-3.0-tts (1179) and Step Audio EditX (1101) further back. That ordering has held across successive readings of the same board, not just today's snapshot, so this is a settled gap rather than a one-off reading.

Drama 3 also has the better licence for the people this slot serves. Its Fish Audio Community Licence v1.0 allows commercial use below US$500k annual revenue, whereas Breeze's weights sit under a research and non-commercial licence that requires a separate arrangement for any commercial self-hosting. The catch with Drama 3 is the paid licence needed if you serve it to third parties as a voice or inference service, whatever your revenue.

Hardware is where Breeze still wins. Drama 3's default FP8 checkpoint needs 37.0 GB of engine weights before KV cache and vocoder, or 20.8 GB on the official int4 GPTQ build, against roughly 7.7 GiB for Breeze under plain eager inference. If you are on a single 12GB or 16GB card, Breeze remains the one that fits.

StepFun's StepAudio 3 TTS is well ahead of both at 1308 (fifth overall), but it is API-only with no weights published, so it is out of scope here.
