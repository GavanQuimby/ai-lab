# AI Lab threat model

Checked Dec 28, 2026.

## What I am protecting
- My notes and chats, stored in the Open WebUI Docker volume on my PC
- My Open WebUI admin login
- My OpenRouter key and credits
- The PC itself

## Risks and controls

| Risk | Control | Status |
| --- | --- | --- |
| A stranger on the internet finds the assistant | No port forwarding, no Tailscale Funnel; phone access uses Tailscale Serve | Page failed with Tailscale off (Dec 19). Serve is tailnet only and Funnel is not public (Dec 28) |
| Someone on my home Wi-Fi opens it | Published on 127.0.0.1 only | Tested Dec 28: the page did not load on my phone with Tailscale off |
| Someone creates their own account | New sign-ups off; new accounts would start as "pending" | Confirmed Dec 28. Mine is the only account |
| A lost phone or another device on my tailnet reaches the login page | Open WebUI password; remove the device in the Tailscale console | Password is in place. Tailscale's default policy lets all devices on a tailnet reach each other; I have not reviewed those rules yet |
| The OpenRouter key leaks | Separate key for Open WebUI with a $5 limit | Limit confirmed Dec 28 |
| An unused key leaks | Delete keys I do not use | Done Dec 28: deleted a never-used "Default key" that had a $100 limit. One key is left |
| Cloud models see my notes | Built-in tools off; notes attached only to the local model | One cloud model tested Dec 22, could not see them |
| A bad note tricks the model (prompt injection) | Only add files I trust; built-in tools off | Ignored in 3 of 3 tries of one simple attack, with no warning given |
| Another program answers on port 3000, which Tailscale Serve shares | Give each app its own port | Happened Dec 28: another local app had the port. Moved it to 3001 for good, including its start file |

## Risks I accept
- Any device signed in to my tailnet can reach the login page. Two-factor sign-in is not required in Open WebUI.
- Anyone with admin access to my PC, or my Open WebUI admin login, can read my notes and chats.
- Anything I send to an OpenRouter model leaves my PC.
- The assistant only works while my PC is on.

## Sources
- Open WebUI hardening guide: https://docs.openwebui.com/getting-started/advanced-topics/hardening.md
- Tailscale access control: https://tailscale.com/docs/features/access-control/acls
