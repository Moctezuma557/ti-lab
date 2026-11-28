# Lab Setup: Windows Server 2022 and Packet Tracer

**Goal:** have a working lab environment for Phase 1 (Windows Server and networking).

## Environment

| Item | Value |
| --- | --- |
| Hypervisor | VirtualBox |
| Guest OS | Windows Server 2022 Standard Evaluation (Desktop Experience) |
| RAM / CPU / Disk | 4 GB / 2 vCPU / 50 GB (adjust) |
| Keyboard layout | Spanish (Latin America) |
| Snapshot | `base-limpia` (clean install, before any configuration) |

## Windows Server 2022 installation

The installation went well overall. I only had one problem with VirtualBox.

**Problem:** I created the VM with the option `Proceed with Unattended Installation`
enabled. When I started it, the installer failed with this error:

> Windows cannot find the Microsoft Software License Terms. Make sure the
> installation sources are valid and restart the installation.

**Solution:** I deleted the VM, created it again and **unchecked**
`Proceed with Unattended Installation`. This time the installation ran normally.

**Tip:** when creating a VM for Windows Server 2022 in VirtualBox, deactivate
`Proceed with Unattended Installation`.

## Packet Tracer

I had no problems with it. I'm a systems engineering student and we use it in
class, so it was already installed on my PC.

## Result

![VM first boot](capturas/Arranque-WS2022.png)
![Installation](capturas/Instalación-WS2022.png)
![Clean system](capturas/Sistema%20limpio-WS2022.png)
![Snapshot creation](capturas/Creación%20de%20snapshot-WS2022.png)


