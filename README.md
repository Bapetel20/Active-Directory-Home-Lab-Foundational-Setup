# Active-Directory-Home-Lab-Foundational-Setup
A from-scratch build of a working Active Directory domain on local virtualization, covering domain controller deployment, inter-VM networking, and basic enumeration — the groundwork for later offensive/defensive work.

Overview

Before diving into attack simulation and SIEM detection, this project focused on getting a real AD environment up and reachable: a domain controller promoted from a clean Windows Server install, a Linux attacker-style VM networked alongside it, and confirmation that both could talk to each other and be enumerated like a real internal network.

Domain: Shem.local
Domain Controller: DC2 — Windows Server 2022
Secondary VM: Kali Linux
Hypervisor: VirtualBox

What Was Built
Domain Controller — Installed Windows Server 2022 (Evaluation ISO), promoted it to a domain controller via Install-ADDSForest, and stood up the Shem.local domain.
Networking — Configured a VirtualBox NAT Network (rather than plain NAT or separate adapters) so the domain controller and Kali VM could communicate directly on a shared subnet.
Attacker VM — Deployed a pre-built Kali Linux VM, extracted and configured on the same NAT Network, with Guest Additions set up for clipboard sharing.
Connectivity verification — Confirmed bidirectional reachability between both VMs with ping, including a sustained-run test to validate stability (0% packet loss over 291 packets).
Host resolution — Edited /etc/hosts on Kali to map the domain controller's IP to DC2.Shem.local, avoiding the need to reference it by raw IP going forward.
Initial enumeration — Used NetExec (netexec smb DC2 -u '' -p '') to confirm the domain controller was reachable and enumerable over SMB from the Kali VM.
Tools Used
VirtualBox — hypervisor and NAT Network configuration
Windows Server 2022 — Active Directory Domain Services
Kali Linux — attacker-side VM and enumeration platform
NetExec (formerly CrackMapExec) — SMB enumeration
Challenges Encountered & Resolved
VM storage planning — redirected VirtualBox's Default Machine Folder to a secondary drive with more free space before building out multiple VMs.
Networking choice — chose a NAT Network over plain NAT/bridged adapters specifically because it allows multiple VMs to reach each other while still reaching the internet, without extra adapter configuration per VM.
Clipboard sharing — Guest Additions had to be explicitly set to bidirectional before copy/paste worked between host and guest.
Domain promotion — successfully promoted the server to a domain controller via Install-ADDSForest, confirmed functional after initial setup friction.
Why This Matters

A lot of AD security work assumes the domain already exists. Building it from the ground up — networking, promotion, name resolution, and basic enumeration — forces an understanding of how these pieces fit together before layering attacks or detection on top of them.

Next Steps

This environment became the foundation for a follow-on project: AD Attack & Detection Lab, which layers in a Wazuh SIEM, Sysmon logging, and simulated attacks (DCSync, Kerberoasting, Golden Ticket) with detection verification.
