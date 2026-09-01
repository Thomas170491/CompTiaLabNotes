# Hyper-V Virtualization and Network Isolation

## Summary

This lab installed Microsoft Hyper-V on a Windows Server 2019 host, deployed a nested Windows Server VM and compared private and external virtual switches to demonstrate how virtual-network design changes isolation and exposure.

**Outcome:** The private switch prevented communication between the guest and host, while the external switch enabled host/network connectivity.

## Environment

| Item | Value |
|---|---|
| Host | MS10 - Windows Server 2019 version 1809 |
| Platform | Microsoft Hyper-V |
| VM | `My Lab VM` |
| VM generation | Generation 1 |
| Startup memory | 1024 MB |
| Virtual disk | 90 GB |
| Guest OS | Windows Server 2019 Standard Desktop Experience |
| Guest IP | `10.1.16.225` |
| Switches | `Private Lab Switch`, `External Lab Switch` |

## Key Evidence

| Test | Result | Interpretation |
|---|---|---|
| Hyper-V role installation | Role and management tools installed successfully | Host prepared for virtualization |
| Private-switch ping | Guest to MS10 failed | Private switch isolated the VM from the host/external network |
| External-switch ping | Guest to MS10 succeeded | External switch extended guest connectivity and exposure |

## Method

1. Installed Hyper-V and its management tools.
2. Created `My Lab VM` with a virtual disk and attached installation media.
3. Installed Windows Server 2019 inside the guest.
4. Created private and external virtual switches.
5. Configured the guest with a static IPv4 address.
6. Tested host connectivity on each switch type.

## Security Analysis

Virtualization improves flexibility but does not remove normal host-security requirements. A private switch can isolate lab or untrusted workloads, while an external switch connects the guest to a broader network path and therefore increases exposure. Incorrect switch selection can accidentally bridge testing environments into networks they were meant to be isolated from.

## Recommended Controls

- Use isolated/private switches for untrusted or pre-production workloads.
- Connect VMs externally only after baseline security checks.
- Document VM purpose, ownership, IP configuration and exposure level.
- Restrict Hyper-V administration with least privilege.
- Patch and harden both host and guest systems.
- Apply segmentation, firewalls and monitoring to externally connected VMs.
- Use Generation 2 security features such as Secure Boot and virtual TPM where supported.

## Skills Demonstrated

- Hyper-V installation and VM deployment.
- Windows Server virtualization.
- Virtual-switch configuration.
- Network-isolation validation.
- Virtualization security analysis.

## Full Report

[Download the complete report](./report.pdf)
