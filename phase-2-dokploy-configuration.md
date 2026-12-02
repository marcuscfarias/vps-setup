# Phase 2: Dokploy configuration

Hostinger KVM2 · Debian 12 · public HTTPS on 80 and 443, SSH only through Tailscale

Prerequisite: Phase 1 done (`ssh "$VPS_USER@$VPS_HOST"` works, `vps-fw` attached, public SSH closed).

> **Networking:** Docker would get around a firewall inside the server (like ufw), but hPanel's firewall sits outside it. Dokploy publishes 80, 443 and 3000. Only the ports you allow in `vps-fw` (80 and 443) reach them from the internet. Port 3000 is never public.

Items without a tag are required. ✅ marks a validation: don't move on until it passes.

## Variables

Paste these first, and again in every new terminal. Edit the values only here.

**Laptop (PowerShell)**
```powershell
$VPS_USER     = "mfarias"
$VPS_IP       = "your_server_ip"   # public IP from hPanel
$VPS_HOST     = "vps"              # Tailscale MagicDNS name (Phase 1)
$DOMAIN       = "yourdomain.com"
$PANEL_DOMAIN = $DOMAIN            # or "panel.$DOMAIN"
```

All VPS commands in this phase run as-is, with no variables.

---

## 2.0 Open the web ports

*Traefik needs 80 and 443 for visitors and for Let's Encrypt to issue certificates.* In hPanel > VPS > Security > Firewall. Changes take ~2 minutes.

- [ ] `vps-fw`: add Accept · TCP · ports 80 and 443 · source anywhere (port 3000 stays closed)

✅ `vps-fw` lists only TCP 80, TCP 443 and UDP 41641.

## 2.1 DNS

*The domain must point to the VPS before Dokploy can get HTTPS certificates. DNS changes can take minutes to hours to spread.* In hPanel > Domains > your domain > DNS / Nameservers.

- [ ] Delete the default A and CNAME records (they can point to Hostinger's parking page)
- [ ] A record: name `@` (or `panel`) → VPS public IP, for the Dokploy panel
- [ ] A record: name `app` → VPS public IP, for the app in Phase 3
- [ ] (recommended) A record: name `*` → VPS public IP (only needed for preview deployments)

✅ Both return the VPS IP:
```powershell
nslookup $PANEL_DOMAIN
nslookup "app.$DOMAIN"
```

## 2.2 Install Dokploy

*Dokploy installs and manages Docker and Traefik (the reverse proxy that handles HTTPS), and gives you deploys, databases and backups in one panel.* The script installs Docker: don't install it yourself.

```powershell
ssh "$VPS_USER@$VPS_HOST"
```

```bash
sudo ss -tulpn | grep -E ':(80|443|3000)\s'   # no output = ports free (the installer fails otherwise)
curl -sSL https://dokploy.com/install.sh | sudo sh   # wait for "Congratulations"
```

✅ Validate:
```bash
sudo docker service ls   # lists dokploy
```
```powershell
Test-NetConnection $VPS_IP -Port 3000   # fails, even though Dokploy publishes 3000
```

## 2.3 Admin account

*The first person to open the panel creates the owner account.* Port 3000 is closed to the internet, so open it over Tailscale, where your password travels encrypted.

```powershell
Start-Process "http://${VPS_HOST}:3000"   # or http://<tailscale-ip>:3000
```

- [ ] Create the admin account with your email and a strong password

✅ Log out and log back in.

## 2.4 Secure the panel

*The panel controls the whole server, so it must only be reachable over HTTPS.*

- [ ] Web Server settings: domain `$PANEL_DOMAIN`, your Let's Encrypt email, HTTPS on, provider Let's Encrypt, then Save

✅ After ~30 seconds the padlock shows and the login works:
```powershell
Start-Process "https://$PANEL_DOMAIN"
```

(recommended) Stop publishing port 3000. hPanel already blocks it; this is a backup in case `vps-fw` is ever detached. Use the Web Server setting that disables access by IP, or run the command below. From now on the panel is only at `https://$PANEL_DOMAIN`.
```bash
sudo docker service update --publish-rm "published=3000,target=3000,mode=host" dokploy
```

## 2.5 Project, Postgres and backups

*The database lives on Dokploy's internal Docker network. The app can reach it, nothing outside can.*

- [ ] Projects > Create project (for example `myapp`)
- [ ] Create Service > Database > Postgres. Leave Server empty (this VPS)
- [ ] Use a strong password from your password manager (the video used `password`)
- [ ] Leave the external port empty: the app uses the internal network, and a published port would be exposed if `vps-fw` were ever detached
- [ ] Click **Deploy** (creating it doesn't start it), then check the logs
- [ ] Settings > S3 Destinations: add an S3-compatible bucket, so backups live off the server
- [ ] Postgres > Backups: pick the destination and a schedule

✅ Run a backup manually and check the file shows up in the bucket.

(optional) Reach the database from the laptop without publishing the port:
```powershell
ssh "$VPS_USER@$VPS_HOST"
```
```bash
sudo docker ps --format '{{.Names}}' | grep postgres
sudo docker exec -it <container_name> psql -U postgres   # use the user set in Dokploy
```

## 2.6 Monitoring

*You find out about outages before your users do.*

- [ ] (recommended) Turn on Dokploy's monitoring for the server: CPU, RAM and disk history
- [ ] (recommended) UptimeRobot (free): HTTP monitor on `https://$PANEL_DOMAIN`, with email alerts

## 2.7 Close out

- [ ] (recommended) Take a snapshot in hPanel: a restore point with Dokploy configured

✅ Ports from the laptop:
```powershell
80, 443 | ForEach-Object { "$_ $(Test-NetConnection $VPS_IP -Port $_ -InformationLevel Quiet)" }                    # True
22, 3000, 5432, 2377, 7946 | ForEach-Object { "$_ $(Test-NetConnection $VPS_IP -Port $_ -InformationLevel Quiet)" }   # False
```

**Done when:**

| Check | Expected |
|---|---|
| `https://$PANEL_DOMAIN` | Panel loads with a valid certificate |
| Ports 80 and 443 | Answer |
| Ports 22, 3000, 5432, 2377 and 7946 | Fail (2377 and 7946 are Docker Swarm, which Dokploy uses) |
| `vps-fw` in hPanel | Only TCP 80, TCP 443 and UDP 41641 |
| Postgres | Deployed, and its backup file is in the bucket |
| `ssh "$VPS_USER@$VPS_HOST"` | Still works |

## If something breaks

Log in with `ssh "$VPS_USER@$VPS_HOST"`, or through hPanel > VPS > **Browser terminal**.

| Problem | Fix |
|---|---|
| Panel unreachable | `sudo docker service ls` and `sudo docker service logs dokploy` |
| HTTPS certificate not issued | Check the A record with `nslookup`, check `vps-fw` allows 80 and 443, then `sudo docker logs dokploy-traefik` |
| Deploys can't pull images | Check outgoing traffic with `sudo apt update`. If it fails, detach `vps-fw` and check its rules |
| You need port 3000 back | `sudo docker service update --publish-add "published=3000,target=3000,mode=host" dokploy` |
