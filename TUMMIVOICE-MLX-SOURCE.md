# TummiVoice VoxCPM2 MLX adapter source

This source offer corresponds to VoiceStudio base commit `32a56551e0058f9000b714de465b614268935722` plus the changes in this branch. The modified file is `backend/engines/voxcpm2_subprocess/main.py`; it adds an explicit, opt-in `OMNIVOICE_VOXCPM2_RUNTIME=mlx` path while retaining the default PyTorch path. It rejects URL reference paths and requires a transcript for reference cloning.

## Reproduction

- Python: 3.11 on Apple Silicon/macOS 14 or later.
- Runtime dependency closure: `backend/engines/voxcpm2_subprocess/tummivoice-mlx-voicestudio-macos-arm64.lock` (complete hash-pinned 79-distribution environment export; includes VoiceStudio service and `mlx-audio==0.6.10`).
- Model: `mlx-community/VoxCPM2-4bit`, immutable revision `dc9e5c187858da5f4a13dc4c247e297339216381`.
- Expected `model.safetensors` SHA-256: `25bddc99a7cc6d28214f12dd676ed0afa9b0a805d6477f85c275bb113cb8acee`.
- Provision the snapshot locally, then set `OMNIVOICE_VOXCPM2_RUNTIME=mlx` and `OMNIVOICE_VOXCPM_MODEL` to that local directory. The backend refuses a missing local directory; inference does not download weights at request time.

The Apache-2.0 model card and model terms remain separate from VoiceStudio's AGPL-3.0-only code. Preserve the model attribution and follow the model publisher's safety conditions: do not use for impersonation, fraud or disinformation, and clearly label generated audio as AI-generated. No model weights, personal recordings, credentials or TummiVoice customer data are included in this source offer.

This repository branch contains the complete corresponding VoiceStudio source tree at the base commit plus the modified source and runtime lock. It is offered under the existing VoiceStudio AGPL-3.0 terms. See `LICENSE`, `LICENSE-NOTICE.md` and the model card for binding terms.
