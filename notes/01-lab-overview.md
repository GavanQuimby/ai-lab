# AI Lab overview

## Goal of the AI Lab
Build a secured, self-hosted AI assistant in about two weeks of evenings, with one LinkedIn post per checkpoint. The main selling point is security: private access over Tailscale and nothing exposed to the public internet.

## Hardware
- Main PC: Windows 11 desktop, Ryzen 7 7700X, NVIDIA RTX 4060 with 8GB of video memory. It runs the AI models and Open WebUI.
- Home server: a 2016 Alienware running Ubuntu Server and Immich. It is on Tailscale but does not run any AI software yet.
- Phone: an iPhone 15, used to reach the assistant remotely.

## Software and what each part does
- Ollama runs AI models locally on the main PC.
- Open WebUI is the chat interface in the browser. It runs in Docker.
- Docker Desktop runs containers on Windows, using WSL 2 underneath.
- OpenRouter is a paid service for cloud models that are too big for the RTX 4060.
- Tailscale is the private network that connects the PC, server and phone.

## Checkpoint status as of December 22
1. Ollama on the RTX 4060: done, posted on LinkedIn December 17.
2. Open WebUI with local and OpenRouter models: working since December 18.
3. Phone access over Tailscale: working since December 19.
4. Document Q&A over notes: started December 22.
5. Hardening, key handling and a threat model: not started.
6. GitHub README and portfolio write-up: not started.
