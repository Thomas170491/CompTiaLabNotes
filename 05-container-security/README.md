# Windows Container Management and Security

## Summary

This lab deployed and managed Windows containers on a Windows Server 2019 host using Docker and PowerShell. It examined image use, container lifecycle states, NAT networking, local identities, privileged execution and container filesystem persistence.

**Outcome:** Successful Windows container deployment with security analysis of administrative access, network exposure, image governance and persistent data.

## Environment

| Item | Value |
|---|---|
| Host | MS10, Windows Server 2019 version 1809 |
| Platform | Docker Engine for Windows Server |
| Image | `mcr.microsoft.com/windows/nanoserver:1809` |
| Containers | `MyFirstContainer`, `TestContainer` |
| Network | Default Docker NAT |
| Tools | PowerShell, Docker CLI, Windows command tools |

## Activities and Findings

| Activity | Result |
|---|---|
| Host and engine validation | Confirmed Docker Engine running on MS10 |
| Image review | Located the version-pinned Nano Server image |
| Stopped container creation | `MyFirstContainer` entered Created, then Exited state without an active process |
| Interactive launch | Opened a command session in `TestContainer` |
| Network inspection | Identified container IP `172.28.3.70`, gateway `172.28.0.1` and host connectivity |
| Identity review | Inspected container-local users and groups |
| Privileged execution | Entered as `ContainerAdministrator` |
| User administration | Created a test user and modified local group membership |
| Persistence test | Created `MyFolder/test.txt`; data remained after exit and re-entry |
| Shutdown | Stopped the container cleanly |

## Security Analysis

Containers maintain their own runtime context, networking, accounts, hostname and filesystem state. They should not be treated as security-free disposable processes. `docker ps -a` provided evidence of Created, Up and Exited states, while the privileged session demonstrated why interactive administrator access must be controlled and audited.

The persistence test showed that container data survives stop and restart while the container exists, but would be lost on removal unless stored in a volume.

## Recommended Controls

- Use trusted, version-pinned images.
- Scan images for vulnerabilities and embedded secrets.
- Run containers with least privilege.
- Restrict container network access and exposed ports.
- Use secrets management rather than command-line or image-embedded credentials.
- Monitor image pulls, container creation, `exec` sessions and unusual network activity.
- Rebuild patched images instead of manually maintaining long-lived containers.
- Use protected volumes intentionally for persistent data.

## Skills Demonstrated

- Docker image and lifecycle management.
- Container network and port inspection.
- Container-local account administration.
- Privileged-session risk analysis.
- Filesystem-persistence validation.
- Container hardening recommendations.

## Full Report

[Download the complete report](./report.pdf)

