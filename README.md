# Home Lab

Learning virtualisation, Linux and security monitoring on my own hardware.

## Setup

| System | Role |
|---|---|
| Proxmox VE 9 host | Virtualisation |
| ubuntu01 (Ubuntu Server 26.04 LTS) | Hardened Linux server, monitored by Wazuh |
| wazuh01 (Ubuntu Server 26.04 LTS) | Wazuh 5.0 SIEM |

## Completed

- Built a Proxmox virtualisation host and deployed Linux VMs
- Hardened SSH on ubuntu01: key-only login and UFW firewall
- Extended an LVM volume on a running server
- Set up remote access with Tailscale, with no router ports opened
- Deployed Wazuh and enrolled ubuntu01 as an agent
- Recorded first findings, mapped to MITRE ATT&CK
- Recorded a CIS benchmark baseline for ubuntu01: 53%

## Problems solved

| Problem | Cause | Fix |
|---|---|---|
| No internet on host | Wrong subnet and gateway | Set correct static IP and DNS |
| VM would not start | SVM disabled in BIOS | Enabled SVM |
| Locked out of SSH | Passwords disabled before key worked | Recovered via Proxmox console |
| Agent install failed | Chose the RPM package on Ubuntu | Used the DEB package |
| Package lock error | Another install process was running | Waited and retried |
| SSH timed out | VM address had changed | Found the new address via console |

## Next

- Investigate findings and write an incident report
- Improve the CIS benchmark score
- Add an OPNsense firewall and network segmentation
