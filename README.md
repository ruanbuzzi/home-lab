# Home Lab

Learning virtualisation, Linux and security on my own hardware.

## Setup
- Proxmox VE host: Ryzen 7, 32 GB RAM, 1 TB
- VM: Ubuntu Server 26.04 LTS

## Completed
- SSH key-only login and UFW firewall
- LVM volume extension

## Problems solved
| Problem | Cause | Fix |
|---|---|---|
| No internet on host | Wrong subnet and gateway | Set correct static IP and DNS |
| VM would not start | SVM disabled in BIOS | Enabled SVM |
| Locked out of SSH | Passwords disabled before key worked | Recovered via Proxmox console |

## Next
- Windows Server domain
