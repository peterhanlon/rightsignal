---
date: 2026-12-20
slot: stt-open-weight
type: challenged
title: SOV-Transcribe-1 added as challenger; ARK-ASR-3B's hold now rests on a self-reported
  board
old: null
new: Salesforce SOV-Transcribe-1
sources:
- https://artificialanalysis.ai/speech-to-text
- https://huggingface.co/Edge0/ARK-ASR-3B
- https://huggingface.co/spaces/hf-audio/open_asr_leaderboard
---
ARK-ASR-3B keeps the title for now, but on thinner ground than before. Its 4.76 mean WER sits on the self-reported eval-results surface, where rows are publisher-supplied YAML and the eight-set mean is not like-for-like with rivals: on the seven datasets every row shares, ARK is at 5.04 and MOSS-Transcribe-preview-2B at 4.87.

On the two independently run surfaces ARK does not lead. The official Open ASR Leaderboard Space has re-based to v1.16.3, a nine-dataset average reproduced on H200 BF16, where ARK's 4.76 does not appear and Oruk's Fourier 2B heads the single-model open-weights field at 5.52%. Artificial Analysis, meanwhile, names Salesforce's SOV-Transcribe-1 (Apache-2.0, released November 2026) the most accurate open-weights entry at 2.28% AA-WER, from 18 open-weights models among 77 evaluated. Today's AA board movement is all closed models — Grok Voice Transcribe 2.0 enters at #5 (2.23%), behind Fun-Realtime-ASR-preview (1.67%) and Voxtral Small Transcribe 3 (1.93%).

We are not moving the title yet because the two challengers split the boards and each appears on one surface only. SOV-Transcribe-1 clears the licence test but its AA-WER figure comes from a three-dataset, duration-weighted index that will not line up with the multi-set means quoted here; Fourier 2B leads the more rigorous nine-dataset board, but its licence and language coverage are unconfirmed against this slot's criteria. If either holds its lead across a second surface, ARK's position goes.

Note also that the ARK repo now canonicalises to Edge0/ARK-ASR-3B.
