# Security decisions

## Nothing is exposed to the public internet
There is no port forwarding on the router and no Tailscale Funnel. Remote access works only from devices signed in to the tailnet.

## Open WebUI is bound to localhost
The container is published on 127.0.0.1 only. Other devices on the home network cannot connect to port 3000 directly.

## Test result: Tailscale off means no access
On December 19 the phone reached the Open WebUI login page with Tailscale on. With Tailscale switched off, Safari said the server could not be found. This shows that the assistant is not public.

## The difference between the 127 and 100 addresses
The 127.0.0.1 address is the PC talking to itself. The address starting with 100 is the PC's Tailscale address, which only signed-in devices can use. Tailscale Serve connects the two.

## HTTPS certificates and names
Turning on HTTPS in Tailscale lists machine names in a public certificate log. The machines are still not reachable by the public, but the names should not contain anything private.

## What to hide before posting a screenshot
IP addresses, Tailscale device names, the ts.net address, the output of `tailscale status`, API keys and tokens.

## Checks from the hardening checkpoint, December 28
- New sign-ups are turned off in Open WebUI, and there is only one account.
- The OpenRouter key has a 5 dollar limit. An unused key was deleted.
- The PC's home network address on port 3000 did not load on the phone with Tailscale off.
- Tailscale Serve is tailnet only, and Funnel is off.
