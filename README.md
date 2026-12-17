# Speech Enhancement · Audio & Spectrogram Comparison

[Open the audio demo](https://lin-gaojun.github.io/cfpc-gtcrn-audio-demo/)

6 DNS3 recordings with 12 tracks each. [Compare causal and offline BandGRU](https://lin-gaojun.github.io/cfpc-gtcrn-audio-demo/?compare=b2) or [compare H-GTCRN-CFPC3-WPE and offline BandGRU](https://lin-gaojun.github.io/cfpc-gtcrn-audio-demo/?compare=bandgru).

- **Reference signals** — Clean and Noisy.
- **Causal models** — SC-GTCRN, DC-GTCRN and CFPC-Stream 2 + Causal Dual-Path BandGRU. All three use framewise TorchScript with a 16 ms hop.
- **Noncausal methods** — CFPC (3 iterations), H-GTCRN-CFPC3-WPE, CFPC + Dual-Path BandGRU, H-GTCRN (IVA mask), AuxIVA (20 iterations) †, ILRMA (50 iterations) † and OGIVE-a-ng (200 iterations).

The six retrained models use the epoch with the highest mean validation WB-PESQ across five SNRs from −20 to +20 dB. The demo lists each selected epoch and shows separate averages for the six examples and the 400 random-azimuth Test recordings at −20 dB.

Replay the same excerpt in A/B, loop, reverse the order and optionally match active levels with a fixed gain for each track in the current pair. Drag a spectrogram to zoom all tracks together, play the full recordings or download the original WAV files.

[Rank methods on each recording](https://lin-gaojun.github.io/cfpc-gtcrn-audio-demo/?rank=1). Switch between the full recording and its fixed 3 s excerpt, then select a metric heading to sort. Causal and noncausal methods are ranked separately by default. Noisy is shown as a baseline.

16 kHz · 10 s · SNR −20 dB · 4 cm microphone spacing. PESQ-WB and ESTOI are shown for full recordings and 3 s excerpts. Tracks share the same spectrogram color scale.

† AuxIVA and ILRMA use the output channel with higher full-recording, 512-tap target-reference SDR.

[DNS Challenge 3 audio credits and licenses](https://github.com/microsoft/DNS-Challenge/blob/master/README-DNS3.md#dataset-licenses)
