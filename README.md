# Lausu models

Speech model releases for the Lausu dictation keyboard (Estonian, on-device).

The models here are quantized GGML conversions of
[TalTechNLP/whisper-large-v3-turbo-et-verbatim-2604](https://huggingface.co/TalTechNLP/whisper-large-v3-turbo-et-verbatim-2604)
(MIT license, by the TalTech NLP group), produced with
[whisper.cpp](https://github.com/ggml-org/whisper.cpp). No changes to the weights other
than format conversion and quantization.

This repo intentionally contains no code; the binaries live under Releases so the app
can download them directly.
