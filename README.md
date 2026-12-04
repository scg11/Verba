# Verba

Verba is a dictation app for Windows. This repository holds only its downloads: the installer, the updates and the speech model. Its code isn't here.

Each version is under [Releases](https://github.com/scg11/Verba/releases).

## The speech model

Verba writes what you say on your PC with [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The sherpa-onnx project [converted it to ONNX and made it smaller](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8) (int8). Verba uses those files as they are. NVIDIA doesn't endorse Verba.
