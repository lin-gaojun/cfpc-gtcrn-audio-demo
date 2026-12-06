# CFPC & GTCRN · Audio & Spectrogram Comparison

[Open the audio demo](https://lin-gaojun.github.io/cfpc-gtcrn-audio-demo/)

4 DNS3 random-room recordings, with eight tracks each: Clean, Noisy, SC-GTCRN, DC-GTCRN, CFPC (3 iterations), H-GTCRN-CFPC-Stream, H-GTCRN-CFPC3-WPE and H-GTCRN (IVA mask). Stream uses its dedicated epoch-86 weights. SC, DC and Stream run framewise with ONNX Runtime.

- Replay the same 3 s context or 1.2 s focus interval in A/B, with looping, reverse order and optional level matching.
- Drag any spectrogram to zoom all eight tracks to the same time and frequency range.
- Play full recordings and download the original WAV files.

16 kHz · 10 s · SNR −20 dB · 4 cm microphone spacing. PESQ-WB and ESTOI cover the full recordings and the recommended 3 s excerpts. All tracks within a recording share one spectrogram color scale. Playback-level matching uses a fixed gain per track. WAV files and scores use the original audio levels.

[DNS Challenge 3 audio credits and licenses](https://github.com/microsoft/DNS-Challenge/blob/master/README-DNS3.md#dataset-licenses)
