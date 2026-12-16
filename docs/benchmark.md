# Local benchmark: Whisper + Ollama

English · [Português](benchmark.pt-BR.md)

**Date:** 2026-11-12. **Machine:** i7-11390H (4c/8t), 16 GB RAM, NVIDIA MX450 (2 GB, driver 610.60).
**Audio:** a debate in Portuguese, 12 min 50 s, several speakers, one mixed channel (no "Eu"/"Outros" split).
**Scripts:** `bench/transcribe.mjs` and `bench/summarize.mjs`. Raw outputs go to `bench/out/` (not in git).

## Transcription: whisper.cpp b5454, `large-v3-turbo` q5_0

| Run | Time | Speed | 1-hour meeting (estimated) |
|---|---|---|---|
| GPU (CUDA), default beam search (5) | 2023 s | 0.4× real time | ~2 h 40 |
| **GPU (CUDA), greedy (`-bs 1 -bo 1`)** | **135 s** | **5.7× real time** | **~10 min** |
| CPU, greedy (`-t 8 -bs 1 -bo 1`) | 1259 s | 0.6× real time | ~1 h 40 |

- Beam search spends 29 of its 34 minutes in decoding. With greedy decoding, decoding time becomes negligible and almost all the time goes to the encoder.
- The MX450 has no tensor cores (whisper.cpp warns about it); even so, the GPU is ~9× faster than the CPU.
- Quality: good overall understanding, with occasional word errors ("inteiro da mãe" instead of "útero da mãe"). Greedy mode produced no hallucinated repetitions and captured more speech (3000 words vs. 2799 with beam search). Quality was checked by reading the transcripts; it was not measured with WER.
- Each configuration ran once, on this machine and this recording.

**Decision:** GPU + greedy decoding by default; greedy on CPU only as a fallback when there is no NVIDIA GPU.

## Summary: Ollama 0.40.16, `qwen3.5:4b` (thinking mode off)

| Metric | Value |
|---|---|
| Input tokens (12.8 min of speech) | 4970 |
| Prompt processing | 55.7 tokens/s |
| Generation | 5.4 tokens/s (472 tokens) |
| Total time | 216 s (3.6 min) |
| Layers on GPU | 0 of 33 (ran entirely on CPU; the 3.3 GB model does not fit in the 1.5 GB of free VRAM) |

- A 1-hour meeting should be ~23k tokens: ~7 min of prompt processing + ~1.5 min of generation, **~9 min**.
- 23k tokens do not fit in the 16,384-token context used here. For long meetings: raise `num_ctx` to 32,768 (more RAM) or summarize in chunks and merge.
- Quality: the summary captures the topics and disagreements well, and the JSON was valid. But it **gets wrong who said what** and invented details that were not in the audio. Part of this comes from the test setup: the audio is a single channel with no speaker labels. In the app, the "Eu"/"Outros" channels help, but the prompt should tell the model not to attribute statements when unsure.

## Full pipeline for a 1-hour meeting

~10 min of transcription (GPU) + ~9 min of summary ≈ **20 min**, better than the initial estimate of 30–60 min.
Without an NVIDIA GPU: ~1 h 40 + ~9 min.

## Real test in the app (2026-11-12)

A 20 min 38 s recording made by the app: an English-language YouTube video on the system channel and the microphone almost always silent.

| Problem found | Cause | Fix |
|---|---|---|
| System channel came out as meaningless mixed text | Language fixed to `pt`; the video was in English | `-l auto` (detected `en` with p = 0.9999) |
| Repetitions in long stretches | Text context carried between windows | `-mc 0` |
| Microphone: 144 lines, only 10 distinct ("E aí" 81×) | Whisper invents phrases in silence | `--vad` with Silero v6.2.0 |

With `-l auto -mc 0 --vad`:

- **Microphone:** 14 s instead of 276 s; 10 real lines, no repetition.
- **System:** 214 s; 7062 words (6996 without VAD), no speech lost.
- **Full pipeline in the app:** 238 s for both channels (≈ 5× real time), 498 segments sorted by time.

## Next tests

- A second summary model (e.g. `gemma4:e4b`) to compare quality in Brazilian Portuguese.
- Chunked summarization for meetings longer than ~40 min.
- A real recording with both channels (microphone + system).
