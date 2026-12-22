# Ollama and local models

## Which local model the lab uses
The main local model is Llama 3.1 8B, tagged `llama3.1:8b` in Ollama. It runs at about 50 tokens per second on the RTX 4060.

## Why only 7B to 8B models
The RTX 4060 has 8GB of video memory. Models of 7 to 8 billion parameters fit in it, at roughly 5GB of download each. Bigger models spill over to the CPU and slow down a lot.

## Useful Ollama commands
- `ollama run llama3.1:8b` starts a chat in the terminal. Type `/bye` to leave.
- `ollama list` shows which models are installed.
- `ollama ps` shows which model is loaded and whether it is on the GPU.
- `ollama rm <model>` deletes a model to free disk space.

## Local models compared with cloud models
A local model is private and free to run, but limited by the 8GB card. Cloud models through OpenRouter can be far larger, but they cost money and the prompt leaves the PC.
