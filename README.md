# StemTube Desktop — Release Assets

Installer and backend payloads for [StemTube Desktop](https://github.com/benasterisk/stemtube-desktop-app) (standard edition — local files, no YouTube, no license).

## Install

Download **StemTube_Desktop_2.0.0_x64-setup.exe** from the [latest release](https://github.com/benasterisk/stemtube-desktop-releases/releases/latest) and run it. Nothing else to download by hand.

## How it works

On first launch, the Tauri shell detects your hardware and fetches the matching engine from this repository:

| Hardware | Assets | Size |
|---|---|---|
| NVIDIA GPU (CUDA) | stemtube-backend-standard-gpu.zip.000 + .001 (concatenated then extracted) | ~2.8 GB |
| CPU only | stemtube-backend-standard-cpu.zip | ~524 MB |

Each archive contains the full Python engine (source + virtual environment) with FFmpeg bundled. The shell self-repairs the Python runtime on machines where the shipped venv is not relocatable.

*Historical note: release v1.0.0 below is the legacy Pro edition payload.*
