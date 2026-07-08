# BioAgent releases — CUDA

Public distribution channel for [BioAgent](https://github.com/SimonGrund/bioagent)
builds with NVIDIA CUDA-accelerated local model inference (Windows and Linux).
Requires an NVIDIA GPU with a recent driver. No GPU? Use the standard builds at
[bioagent-releases](https://github.com/SimonGrund/bioagent-releases) instead
(macOS builds live there too — they use Metal and need no CUDA variant).

This repo contains no source code — only built installers and the `latest*.yml`
manifests that installed apps poll via electron-updater. Apps installed from
here update from here, so they stay on the CUDA flavor.
