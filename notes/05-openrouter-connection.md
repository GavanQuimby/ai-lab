# OpenRouter connection

## What OpenRouter is for
OpenRouter gives pay-per-use access to large cloud models that the RTX 4060 cannot run. The account has about 10 dollars in credits, kept as a backup for hard questions.

## How OpenRouter was connected to Open WebUI on December 18
1. Create a new API key on openrouter.ai, used only for Open WebUI.
2. In Open WebUI, go to the admin settings and open Connections.
3. Add an OpenAI-style connection with the URL `https://openrouter.ai/api/v1`.
4. Choose "OpenAI-Compatible Chat Completions" as the type, not "Responses". Chat Completions is the format OpenRouter supports for all its models.
5. Enter the key and save. The cloud models then appear in the model list next to Llama.

## Rules for the OpenRouter key
- Use a separate key for each app, so one can be revoked without breaking the others.
- Set a credit limit on the key, for example 2 to 5 dollars, so a leaked key cannot use up the balance.
- OpenRouter shows the full key only once, when it is created.
- Never put the key in a chat, a screenshot, a note or GitHub.

## Privacy point
Anything sent to an OpenRouter model leaves the PC. Private documents should only be used with the local Llama model.
