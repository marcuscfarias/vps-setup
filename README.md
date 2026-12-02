# vps-setup

My initial VPS setup: Hostinger KVM2 · Debian 12 · ready for Dokploy.

| Phase | Status |
|---|---|
| 1. VPS configuration | This README · full rationale in [phase-1-vps-configuration.md](phase-1-vps-configuration.md) |
| 2. Dokploy configuration | — |
| 3. Hello World CI/CD with GitHub Actions | — |
| 4. Scorched Earth | — |

> **Firewall:** this guide uses only Hostinger's firewall (hPanel), not ufw. It filters traffic before it reaches the server, so Docker can't bypass it.

## Variables

Paste these first, and again in every new terminal. Edit the values once here.

**Laptop (PowerShell)**
```powershell
$VPS_USER = "mfarias"
$VPS_IP   = "your_server_ip"   # public IP from hPanel
$VPS_HOST = "vps"              # Tailscale MagicDNS name (step 1.6)
```

**VPS (bash)**
```bash
VPS_USER="mfarias"
TIMEZONE="America/Sao_Paulo"
```

---

## 1.0 Prerequisites

Make sure you have a way back in before changing anything.

- [ ] Confirm the OS: keep Debian 12, or reinstall Ubuntu 24.04 now in hPanel (reinstalling later wipes everything)
- [ ] Test hPanel > VPS > **Browser terminal** as root. It's your way in if SSH breaks
- [ ] Save the root password in a password manager
- [ ] Create an SSH key (if you don't have one) and add the public key in hPanel > VPS > Settings > SSH keys
- [ ] (recommended) Check snapshots are available in hPanel

```powershell
ssh-keygen -t ed25519
Get-Content "$HOME\.ssh\id_ed25519.pub"
```

## 1.1 First login, update and base tools

```powershell
ssh "root@$VPS_IP"
```

```bash
apt update && apt upgrade -y
apt install -y sudo curl rsync tmux   # tmux is optional
reboot
```

✅ After reconnecting: `sudo --version && curl --version`

## 1.2 Sudo user and SSH key

As root. Keep this session open until 1.3 is done.

```bash
cat ~/.ssh/authorized_keys
adduser "$VPS_USER"
usermod -aG sudo "$VPS_USER"
rsync --archive --chown="$VPS_USER:$VPS_USER" ~/.ssh "/home/$VPS_USER"
ls -la "/home/$VPS_USER/.ssh/"   # authorized_keys must be -rw-------
```

✅ New terminal on the laptop:
```powershell
ssh "$VPS_USER@$VPS_IP"
sudo whoami   # root
```

## 1.3 SSH hardening

Turn off password and root login.

```bash
sudo sed -i -E 's/^#?\s*(PasswordAuthentication|PermitRootLogin)\s.*/\1 no/' /etc/ssh/sshd_config
sudo grep -ri -e passwordauthentication -e permitrootlogin /etc/ssh/sshd_config.d/   # fix or delete any "yes"
# optional: sudo sed -i -E 's/^#?\s*UsePAM\s.*/UsePAM no/' /etc/ssh/sshd_config
sudo sshd -t   # no output = OK
sudo sshd -T | grep -Ei "passwordauthentication|permitrootlogin|kbdinteractiveauthentication"   # all "no"
sudo systemctl reload ssh
```

✅ From the laptop, then close the root session:
```powershell
ssh "$VPS_USER@$VPS_IP"                              # works
ssh "root@$VPS_IP"                                   # refused
ssh -o PubkeyAuthentication=no "$VPS_USER@$VPS_IP"   # Permission denied (publickey)
```

## 1.4 Base hardening

```bash
# Automatic security updates (choose "Yes")
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# Timezone (recommended)
sudo timedatectl set-timezone "$TIMEZONE"

# Fail2ban (recommended). Debian 12 has no auth.log, so it reads the journal
sudo apt install -y fail2ban python3-systemd
printf "[sshd]\nbackend = systemd\n" | sudo tee /etc/fail2ban/jail.local
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

✅ Validate:
```bash
cat /etc/apt/apt.conf.d/20auto-upgrades   # "1" twice
timedatectl                               # America/Sao_Paulo
sudo fail2ban-client status sshd          # answers
```

## 1.5 Firewall (hPanel)

In hPanel > VPS > Security > Firewall. Changes take ~2 minutes.

- [ ] Create the group `vps-fw`
- [ ] Add rule: Accept · TCP · port 22 · source anywhere (temporary, until 1.6)
- [ ] Attach `vps-fw` to the VPS
- [ ] Check the rules also apply to IPv6

✅ After 2 minutes, from a new terminal:
```powershell
ssh "$VPS_USER@$VPS_IP"
```
```bash
sudo apt update && curl -I https://tailscale.com   # if this fails, detach the group and check the rules
```

## 1.6 Tailscale and closing public SSH

### Setup

- [ ] Create a free Tailscale account (Personal plan)
- [ ] Install the Tailscale app on the laptop, same account
- [ ] Install on the VPS and open the login link it prints:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale ip -4 && tailscale ip -6   # note these (Phase 2 needs them)
```

- [ ] Admin console: rename the machine to `vps` and check **MagicDNS** is on
- [ ] Admin console: the VPS's menu > **Disable key expiry** (otherwise access is lost after ~180 days)
- [ ] (optional) SSH shortcut on the laptop:

```powershell
Add-Content "$HOME\.ssh\config" "`nHost $VPS_HOST`n  HostName $VPS_HOST`n  User $VPS_USER"
```

✅ Must work before closing public SSH:
```powershell
ssh "$VPS_USER@$VPS_HOST"
```

### Lockdown

Only after the validation above passes, with the browser terminal open.

- [ ] (recommended) `vps-fw`: add Accept · UDP · port 41641 · source anywhere (direct connections, and keeps the group non-empty)
- [ ] `vps-fw`: delete the TCP 22 rule

✅ After 2 minutes:
```powershell
ssh "$VPS_USER@$VPS_IP"     # times out
ssh "$VPS_USER@$VPS_HOST"   # works
tailscale ping $VPS_HOST    # (optional) replies from the VPS IP, not "via DERP"
```

(recommended) Test after a reboot: `sudo reboot`, then `ssh "$VPS_USER@$VPS_HOST"`.

**(optional) sshd listens only on Tailscale.** If SSH fails after a reboot (sshd started before Tailscale), delete the file.
```bash
printf "ListenAddress %s\nListenAddress %s\n" "$(tailscale ip -4)" "$(tailscale ip -6)" \
  | sudo tee /etc/ssh/sshd_config.d/listen-tailscale.conf
sudo sshd -t && sudo systemctl restart ssh
systemctl is-enabled ssh.socket   # disabled
```

## 1.7 Close out

- [ ] (recommended) Take a snapshot in hPanel: a clean restore point before Dokploy

**Done when:**

| Check | Expected |
|---|---|
| `ssh "$VPS_USER@$VPS_HOST"` | Works |
| `Test-NetConnection $VPS_IP -Port 22` | Fails |
| Root and password login over SSH | Refused |
| `vps-fw` in hPanel | Attached, only UDP 41641 allowed |
| `sudo apt update` | Works |
| `sudo fail2ban-client status sshd` | Answers |
| `cat /etc/apt/apt.conf.d/20auto-upgrades` | `"1"` twice |
| `timedatectl` | `America/Sao_Paulo` |
| Tailscale admin console | Key expiry disabled for `vps` |

## If you get locked out

Log in as root via hPanel > VPS > **Browser terminal** (the firewall doesn't affect it).

| Problem | Fix |
|---|---|
| Firewall blocked SSH | hPanel: add TCP 22 back to `vps-fw`, or detach the group |
| `apt update` / Tailscale can't connect out | hPanel: detach `vps-fw` and check its rules |
| sshd won't start | `sshd -t`, `systemctl status ssh`, `journalctl -u ssh -n 50` |
| Tailscale is down | `tailscale status`, then `tailscale up` |
| ListenAddress broke SSH | `rm /etc/ssh/sshd_config.d/listen-tailscale.conf && systemctl restart ssh` |
| Key is rejected | `chmod 700 /home/$VPS_USER/.ssh && chmod 600 /home/$VPS_USER/.ssh/authorized_keys` |
