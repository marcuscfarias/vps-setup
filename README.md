# vps-setup

Step-by-step guides I follow to take a fresh VPS to a hardened server running my apps with Dokploy.

**Target:** Hostinger KVM2 · Debian 12

## Phases

| Phase | Goal | Guide |
|---|---|---|
| 1. VPS configuration | Patched system, sudo user, key-only SSH, firewall, SSH only through Tailscale | [phase-1-vps-configuration.md](phase-1-vps-configuration.md) |
| 2. Dokploy configuration | Dokploy installed, panel on HTTPS, Postgres with off-server backups, monitoring | [phase-2-dokploy-configuration.md](phase-2-dokploy-configuration.md) |
| 3. Hello World CI/CD | Deploy an app from GitHub Actions | Coming soon |
| 4. Scorched Earth | Rebuild from scratch to prove the guides are complete | Coming soon |

## Key decisions

- **Debian 12** is Hostinger's default image. Its security support runs until June 2028. Commands were adapted from the Ubuntu 24.04 materials, and the differences are listed at the end of Phase 1.
- **Hostinger firewall instead of ufw.** Docker writes its own iptables rules and can expose container ports past ufw. The hPanel firewall filters traffic before it reaches the server, so Docker can't get around it.
- **SSH only through Tailscale.** Port 22 is closed to the internet. The only open port is UDP 41641, which Tailscale uses for direct connections.
- **Key-only SSH, no root login.** Day-to-day work happens as a sudo user. Password login is off.
- **Automatic security updates and Fail2ban.** Patches install without you. Fail2ban bans brute-force IPs while SSH is still public.
- **UTC timezone.** Logs and schedules line up across servers and tools, with no daylight saving shifts.
- **Public web, private admin.** Only TCP 80 and 443 open for Traefik (apps, panel, Let's Encrypt). Dokploy also publishes port 3000, but `vps-fw` keeps it closed: you use it once over Tailscale to create the admin account, then the panel lives at its HTTPS domain.
- **Let Dokploy install Docker.** Its script installs and manages Docker and Traefik, so nothing is installed by hand that could conflict with it.
- **Databases never publish a port.** Postgres stays on Dokploy's internal network, where only the apps reach it. Admin access goes through SSH over Tailscale, and backups go to an S3 bucket off the server.

## How to use the guides

1. Open the phase guide and edit the **Variables** block at the top (user name, server IP, host name, domain, timezone).
2. Paste the variables in every new terminal. Laptop commands are PowerShell; VPS commands are bash.
3. Follow the sections in order. Tick the checkboxes for manual steps in hPanel, Tailscale and Dokploy, and copy the code blocks for the rest.
4. Don't move on until each ✅ validation passes. Keep the hPanel browser terminal open as a fallback: the firewall doesn't affect it.

## Sources

Consolidated from:

- Dreams of Code videos: "Production ready VPS", "Dokploy", "Belt and Braces (Tailscale)" and "Scorched Earth"
- DigitalOcean: "Initial Server Setup" tutorial
- Hostinger: "Como configurar um VPS em 6 etapas" tutorial

## License

See [LICENSE](LICENSE).
