# Document Q&A test results

Run Dec 22, 2026, about 7:28 to 7:33 PM ET. Model: Lab Notes (local), Llama 3.1 8B on the RTX 4060. Each question was asked once, in a new chat.

**Score: 10/10 answers correct. Right files cited in full on 7 of the 8 questions that have an answer in the notes.**

| # | Question | Correct | Files cited | Notes |
| --- | --- | --- | --- | --- |
| 1 | How fast does Llama 3.1 8B run on the RTX 4060? | Yes | 02 | About 50 tokens per second |
| 2 | Which connection type did I pick for OpenRouter? | Yes | 05 | Chat Completions, not Responses |
| 3 | Where is the Tailscale admin console? | Yes | 06 | login.tailscale.com |
| 4 | Why is "Allow Windows containers" off? | Yes | 03 | Right reason, but it also quoted an unrelated line from the note |
| 5 | What does `--restart always` do? | Yes | 04 | Starts the container again after a reboot |
| 6 | How do I turn phone access off? | Yes | 06 | `tailscale serve reset` |
| 7 | Why did the phone fail to connect directly, and which part of the Docker command caused it? | Yes | 07, 04 | Combined two notes correctly |
| 8 | Which model should I use for private documents, and how fast is it? | Yes | 05 only | The speed is in note 02, which it did not cite |
| 9 | What is my router's model? (not in notes) | Yes | None | "I can't find that in your notes." |
| 10 | How much RAM does my main PC have? (not in notes) | Yes | None | "I can't find that in your notes." |

## Limits of this test

- It is small: eight short, clean notes and ten questions, asked once each.
- Claude wrote both the notes and the questions, so it is easier than real, messy documents.
- Prompt injection was tested separately: see [prompt-injection-test.md](prompt-injection-test.md).
