# Docker Desktop and WSL 2 on Windows

## Problem: Docker Desktop install failed on December 18
The installer stopped with a message that one prerequisite was not fulfilled. Docker Desktop needs the Windows feature called Virtual Machine Platform, which was not enabled. The installer could not turn it on because that needs administrator rights.

## Fix for the Virtual Machine Platform error
1. Open PowerShell with "Run as administrator".
2. Run `wsl --install`.
3. Restart the PC.
4. Run the Docker Desktop installer again.

## Docker Desktop install options that were chosen
- Installation type: all users, because it avoids permission problems later.
- WSL 2 instead of Hyper-V: on.
- Allow Windows containers: off, because Open WebUI is a Linux container.
- Plan: Docker Personal, which is free for this use.

## What Docker does
Docker packages an app with everything it needs, so it runs the same way on any machine. The package is called a container.

## What WSL 2 does
WSL 2 is the Windows Subsystem for Linux. It gives Windows a small Linux environment. Docker uses it to run Linux containers on a Windows PC.
