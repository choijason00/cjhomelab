# cjhomelab



Documenting my personal homelab and self hosted services!

Built on Proxmox with a segmented UniFi network, designed for reliability,

security, and learning real infrastructure skills.



\---



\## Hardware



| Device | Role | Specs |

|--------|------|-------|

| Lenovo Mini PC | Proxmox host

| Raspberry Pi 5 | Reserved for future use | — |

| Mac Mini | Reserved for future use | — |

| Raspberry Pi 5 | Reserved for future use | — |

| Various Laptops | Practice End User Devices | — |

| UniFi Cloud Gateway Fiber | Router / Firewall | — |

| UniFi U7 In-Wall AP | Wireless access point | — |



\---



\## Network



\- \*\*ISP:\*\* AT\&T Fiber (\~1 Gbps)

\- \*\*Router/Firewall:\*\* UniFi Cloud Gateway Fiber

\- \*\*Segmentation:\*\* VLAN-based zone separation

\- \*\*Remote Access:\*\* Tailscale subnet router

\- \*\*DNS:\*\* AdGuard Home (planned)



See \[infrastructure/network.md](infrastructure/network.md) for full VLAN scheme.



\---



\## Self-Hosted Services



| Service | Purpose | URL |

|---------|---------|-----|

| Grimmory | Ebook library management | books.cjhomelab.dev |

| BookBot | Discord bot for automated book intake | Discord |



\---



\## IT Lab



Practice environment for enterprise IT skills.



| Project | Status |

|---------|--------|

| Active Directory | Planned |

| MDT Deployment | Planned |





\---



\## Repository Structure



cjhomelab/

├── infrastructure/      # Network, Proxmox, IP scheme

├── self-hosted/         # Self-hosted service documentation

│   ├── grimmory/        # Ebook library

│   └── bookbot/         # Discord download bot

├── it-lab/              # IT practice environment docs

└── restore-guide.md     # Disaster recovery procedures





\---



\## Principles



\- \*\*Security first\*\* — services exposed only when necessary, via Cloudflare Tunnel

\- \*\*Document decisions\*\* — not just what was done, but why

\- \*\*Avoid over-engineering\*\* — start simple, add complexity only when needed

\- \*\*Real recovery paths\*\* — every service has a documented restore procedure



\---



\## Author



Jason Choi — Senior IT Specialist growing toward Systems Administrator/Engineer



\[cjhomelab.dev](https://cjhomelab.dev)

