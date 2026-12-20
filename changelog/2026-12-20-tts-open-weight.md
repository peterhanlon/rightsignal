---
date: 2026-12-20
slot: tts-open-weight
type: challenged
title: Fish Audio Drama 3 challenges BreezeBlue Breeze TTS 2 Open Weights for best
  open-weight tts
old: null
new: Fish Audio Drama 3
sources:
- https://artificialanalysis.ai/text-to-speech/leaderboard
- https://huggingface.co/BreezeBlue/Breeze-TTS-2
- https://fish.audio
---
Fish Audio Drama 3 would take this title on today's evidence, but the case has not yet cleared our bar for a change, so it is recorded as the challenger for now. The adjudicator's reasoning:

Breeze TTS 2 took this title in September as the top open-weight model on the Artificial Analysis provider-voice leaderboard. It no longer is. On the live board it sits third among open-weight models at 1230, behind Fish Audio Drama 3 (1280) and Drama 3 Preview (1240), and just outside the overall top ten (currently headed by Qwen-Audio-3.1-TTS-Plus at 1359, with Fish Audio S3 Pro fourth at 1340). The same ordering was already recorded in this slot's own caveats and challenger notes at the previous reading, so this is a sustained gap on the slot's headline quality measure rather than a one-week wobble.

Licence also moves in Drama 3's favour. Breeze's weights, derivatives and self-hosted outputs fall under BreezeBlue's Research and Non-Commercial Licence, so commercial self-hosting needs a separate arrangement. Fish Audio's Community Licence permits commercial self-hosting while annual revenue stays under US$500,000; offering the model to third parties as a voice or inference service needs a paid licence whatever you earn.

Two caveats. Hardware is the real trade-off: Drama 3 is a 35B mixture-of-experts model (about 3B active per token) with FP8 experts, served through SGLang-Omni or vLLM-Omni, and Fish Audio's streaming figures are measured on H200s. The int4 builds on the hub are community quantisations, not an official release. If you are on a 12GB card, Breeze still fits where Drama 3 will not. Second, Artificial Analysis has made Ming-3.0-tts the #1 open-weights model on its Controlled Voice and Pronunciation Robustness boards, though Ming sits at 1175 on provider-voice; Drama 3 leads on more of this slot's criteria, so it takes the title.
