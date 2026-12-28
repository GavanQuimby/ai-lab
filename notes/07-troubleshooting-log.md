# Troubleshooting log

## December 18: Docker Desktop would not install
Cause: the Windows Virtual Machine Platform feature was off. Fix: run `wsl --install` in an administrator PowerShell, restart, and run the installer again.

## December 18: Open WebUI showed "empty response"
Cause: the container was still starting for the first time. Fix: wait a few minutes and refresh.

## December 19: the phone could not open the PC's Tailscale address on port 3000
Cause: Open WebUI is bound to 127.0.0.1, so it refuses connections from other devices. Fix: use `tailscale serve --bg 3000` instead of connecting directly.

## December 19: the Tailscale address gave a 502 error
Cause: Tailscale Serve was working, but Open WebUI was not answering yet, because localhost:3000 did not load on the PC either. Fix: wait for the container to finish starting, check localhost:3000 on the PC, then try again.

## December 19: `tailscale serve status` gave an error about a non-local host target
Cause: the word "status" was misspelled, so Tailscale read it as an address to share. Fix: retype the command correctly.

## December 28: port 3000 showed a "cross-origin request refused" error
Cause: another local web app was already using port 3000, so Docker could not publish Open WebUI there, and `docker ps` showed no port. Fix: move the other app to port 3001. Docker then took port 3000 by itself.

## Lesson: check from the inside out
When remote access fails, first test the app on the PC itself at localhost:3000. If that fails, the problem is the app, not Tailscale.
