# Phone access over Tailscale

## What Tailscale does in this lab
Tailscale is a private network between signed-in devices. The phone can reach the PC from anywhere without opening any ports on the router.

## How phone access was set up on December 19
1. Sign in to Tailscale on the Windows PC and the iPhone with the same account as the home server.
2. Run `tailscale status` in PowerShell to check that all devices are listed.
3. In the Tailscale admin console, open the DNS page. Turn on MagicDNS and HTTPS certificates.
4. In PowerShell, run `tailscale serve --bg 3000`.
5. Run `tailscale serve status` and check that it says "tailnet only".
6. Open the https address it prints on the phone and log in to Open WebUI.

## Where the Tailscale admin console is
The admin console is a website, login.tailscale.com. It is not the desktop app. The desktop app does not have the DNS settings.

## Why Tailscale Serve was used
Open WebUI only listens on 127.0.0.1, so opening the PC's Tailscale address with port 3000 on the phone did not connect. Tailscale Serve passes the phone's traffic to Open WebUI on the PC, so the container did not need to be changed or opened up.

## Serve compared with Funnel
Tailscale Serve shares an app only with devices on the tailnet. Tailscale Funnel puts it on the public internet. This lab never uses Funnel. If Funnel is ever on by mistake, run `tailscale funnel reset`.

## How to turn phone access off
Run `tailscale serve reset` in PowerShell.
