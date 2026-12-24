## Hi, I'm Aziz

Second-year Professional Master's student in Network Expertise (network and information systems security) at ISIMa, Tunisia, with a Bachelor's in Computer Engineering earned with high honours. I design, automate and secure infrastructure, then break it on purpose to prove it holds.

I'm looking for a final-year internship (PFE) from January 2027 in networks, security, cloud or monitoring.

**Portfolio:** [azyzex.github.io/AzyzPortfolio](https://azyzex.github.io/AzyzPortfolio/) · **LinkedIn:** [mohamed-aziz-guenni](https://www.linkedin.com/in/mohamed-aziz-guenni/) · **Email:** [azizguenni0@gmail.com](mailto:azizguenni0@gmail.com)

### Infrastructure and security

| | |
| --- | --- |
| **[ha-storage-platform](https://github.com/azyzex/ha-storage-platform)** | Highly available file storage on Kubernetes (k3s): GlusterFS replicated over three nodes with Ansible, GitOps with Argo CD, Prometheus, Grafana and Loki, restic backups. CI scans with Trivy and gitleaks, then kills a node and checks the platform survives, and runs k6 load tests. |
| **[kube-runtime-guard](https://github.com/azyzex/kube-runtime-guard)** | Kubernetes runtime threat detection with Falco (eBPF): suspicious activity triggers a guard-railed pod containment and a Slack alert, with measured response times. |
| **[FiberTwin-Ops](https://github.com/azyzex/FiberTwin-Ops)** | Network operations twin: containerised FRR/OSPF core, GitOps CI and human-approved remediation. |
| **[tunisia-data-mcp](https://github.com/azyzex/tunisia-data-mcp)** | MCP connector giving Claude sourced access to Tunisia's official statistics and open data, on Cloudflare Workers. |

### Tools I've built

| | |
| --- | --- |
| **[Rehearsal](https://github.com/azyzex/Rehearsal)** | VS Code extension that runs a database migration against your real data inside a rolled-back transaction and tells you what it would have done. |
| **[Faultix](https://github.com/azyzex/faultix)** | Turns build, test and runtime failures into short repair briefs your coding agent can use. |
| **[PromptProtect](https://github.com/azyzex/PromptProtect)** | Chrome extension that catches API keys and personal data before you paste them into an AI chat. 100% local. |
| **[Claude Code Sounds](https://github.com/azyzex/ClaudeCodeSounds)** | Distinct sound alerts for Claude Code: finished, needs you, hit the limit, limit reset. |
| **[TTVC](https://github.com/azyzex/TTVC)** | Type a message and everyone in the voice chat hears it, with local text-to-speech. |

### What I work with

- **Systems:** Ubuntu Server, Windows Server, LDAP, Samba, VMware, Docker, Docker Swarm, Kubernetes (k3s)
- **Automation:** Ansible, Bash, PowerShell, Python, Git, GitHub Actions, Argo CD
- **Security:** Trivy, gitleaks, Falco, SSL/TLS, SSH, iptables, Linux hardening, penetration testing (Nmap, Gobuster)
- **Networking:** TCP/IP, VLAN, DNS, DHCP, VPN, OSPF (FRR), QoS (DiffServ)
- **Monitoring:** Prometheus, Grafana, Loki
