---
date: 2026-11-29
slot: tts-open-weight
type: challenged
title: Fish Audio Drama 3 challenges BreezeBlue Breeze TTS 2 Open Weights for best
  open-weight tts
old: null
new: Fish Audio Drama 3
sources:
- https://artificialanalysis.ai/text-to-speech/leaderboard
- https://fish.audio/
- https://huggingface.co/BreezeBlue/Breeze-TTS-2
---
Fish Audio Drama 3 would take this title on today's evidence, but the case has not yet cleared our bar for a change, so it is recorded as the challenger for now. The adjudicator's reasoning:

Breeze TTS 2 has been overtaken on the measure this slot leads with. On the Artificial Analysis provider-voice arena, Fish Audio Drama 3 sits at 1277 and inside the overall top ten (1280, #9 in the 29 November standings), while Breeze TTS 2 is on 1228 and no longer in the top ten; Drama 3 Preview (1237) is also ahead of it. AA's own FAQ names Drama 3 as the highest-ranked open-weights model, and the gap has held across the dossier's readings rather than appearing once.

The licence also moves the right way. Breeze's weights, derivatives and self-hosted outputs fall under the BreezeBlue Research and Non-Commercial Licence, so commercial self-hosting needs a separate arrangement. Drama 3 ships under Fish Audio's Community Licence v1.0, free for commercial use below US$500k annual revenue — but read the service clause: it grants no right to offer the model to third parties as a hosted TTS, voice-cloning or inference service, whatever your revenue.

The cost is hardware. Drama 3 is a 35B MoE with roughly 3B active per token; the default FP8 checkpoint is 37.0 GB of engine weights before KV cache, preprocessing and vocoder, and the official int4 build brings that to 20.8 GB. Breeze remains far lighter — about 7.7 GiB eager, a 12 GB practical floor — so it stays a sensible pick if you are GPU-constrained and non-commercial.

If you need a clean commercial licence including hosted service use, MIT-licensed Ming-3.0-tts (1179) is still the tidiest route, and it leads AA's Controlled Voice and Pronunciation Robustness boards among open weights. StepAudio 3 TTS (1307, third overall) is API-only with no weights.
