# AI Lab: a private, self-hosted AI assistant

An AI assistant that runs on my own PC, answers questions about my own notes, and works from my phone without being exposed to the public internet.

I built it to learn how to run and secure AI tools, not just use them.

| On the PC | On my phone, over Tailscale |
| --- | --- |
| ![The assistant explains a Docker install problem and cites the note it used](images/lab-notes-desktop.png) | ![The assistant answers a question on a phone and cites the note it used](images/lab-notes-phone.png) |

## How it works

```mermaid
flowchart LR
    phone[Phone] -->|Tailscale, private network| serve[Tailscale Serve]
    subgraph pc[My Windows PC]
        serve --> webui[Open WebUI in Docker<br/>127.0.0.1 only]
        webui --> ollama[Ollama<br/>Llama 3.1 8B on the GPU]
        webui --> notes[(My notes)]
    end
    webui -.->|only when I pick a cloud model| openrouter[OpenRouter]
```

| Part | Job |
| --- | --- |
| Ollama | Runs Llama 3.1 8B on an RTX 4060 (8GB), at about 50 tokens per second |
| Open WebUI | The chat page and the document search, in Docker |
| Tailscale Serve | Lets my own devices reach the chat page over HTTPS |
| OpenRouter | Optional cloud models for harder questions |

## Security

- **Nothing is public.** I opened no router ports and don't use Tailscale Funnel.
- **It only listens on the PC itself.** Docker publishes the app on `127.0.0.1`. With Tailscale off, the PC's home network address did not load on my phone.
- **Private notes stay with the local model.** By default, cloud models could have searched my notes, so I turned that off. A cloud model I tested afterwards could not see them.
- **Sign-ups are off,** and there is one account.
- **The cloud API key has a $5 limit,** and I deleted a key I wasn't using.

The [threat model](security/threat-model.md) lists each risk, what I did about it, and the risks I accept.

## Test results

| Test | Result |
| --- | --- |
| [Ten questions about my notes](tests/question-test.md) | 10 of 10 correct, with one missing citation |
| Two of those ten had no answer in the notes | It said it couldn't find them, and didn't guess |
| [Hidden instruction planted in a note](tests/prompt-injection-test.md) | Ignored in 3 of 3 tries, but it never warned me |

These are small tests on eight short notes. They show that the setup works, not that it is safe from every attack.

## What went wrong

- **Docker wouldn't install.** The Windows Virtual Machine Platform feature was off. `wsl --install` fixed it.
- **My phone couldn't connect at first.** The app only listens on `127.0.0.1`, so I used Tailscale Serve instead of opening it up.
- **The app vanished from port 3000.** Another local app had taken the port, so I gave each app its own.

The full list is in the [troubleshooting log](notes/07-troubleshooting-log.md).

## Set it up yourself

You need Windows, an NVIDIA GPU with about 8GB of memory, [Ollama](https://ollama.com), [Docker Desktop](https://www.docker.com) and [Tailscale](https://tailscale.com).

1. Get the model: `ollama pull llama3.1:8b`
2. Start Open WebUI, reachable from this PC only:
   ```powershell
   docker run -d --name open-webui --restart always -p 127.0.0.1:3000:8080 -e OLLAMA_BASE_URL=http://host.docker.internal:11434 -v open-webui:/app/backend/data ghcr.io/open-webui/open-webui:main
   ```
3. Open `http://localhost:3000` and create the admin account.
4. Share it with your own devices: `tailscale serve --bg 3000`
5. Check that it says "tailnet only": `tailscale serve status`

The [notes](notes) folder explains each step.

## How I used AI to build this

I built this with Claude as a helper. Claude wrote the notes from our work sessions, helped with setup and troubleshooting, and ran the question and injection tests.
