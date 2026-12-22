# Open WebUI setup

## What Open WebUI is
Open WebUI is a free, self-hosted chat interface for AI models. It is only the front end. The answers come from models in Ollama or OpenRouter.

## Command used to start Open WebUI
```
docker run -d --name open-webui --restart always -p 127.0.0.1:3000:8080 -e OLLAMA_BASE_URL=http://host.docker.internal:11434 -v open-webui:/app/backend/data ghcr.io/open-webui/open-webui:main
```

## What the parts of the command mean
- `-p 127.0.0.1:3000:8080` publishes the app on port 3000 of the PC only. Port 8080 is the port inside the container. Without `127.0.0.1`, Docker would open port 3000 to the whole home network.
- `--restart always` starts the container again after a reboot.
- `-v open-webui:/app/backend/data` keeps accounts, chats and documents in a Docker volume, so they survive if the container is recreated.
- `OLLAMA_BASE_URL` tells the container how to reach Ollama on the Windows host.

## How to open it on the PC
Go to `http://localhost:3000` in a browser. The first account created is the admin account.

## Problem: the page says "empty response"
This happened right after the first start. Open WebUI needs a few minutes on its first launch. Waiting and refreshing fixed it. Nothing was broken.
