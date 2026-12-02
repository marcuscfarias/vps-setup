# Phase 1: VPS configuration

Hostinger KVM2 · Debian 12 · prepares the server for Dokploy (Phase 2)

> **Firewall:** this guide uses only Hostinger's firewall (hPanel), not ufw. It filters traffic before it reaches the server, so Docker can't bypass it, and it drops everything you don't explicitly allow.

Items without a tag are required. ✅ marks a validation: don't move on until it passes.

## Variables

Paste these first, and again in every new terminal. Edit the values only here.

**Laptop (PowerShell)**
```powershell
$VPS_USER = "mfarias"
$VPS_IP   = "your_server_ip"   # public IP from hPanel
$VPS_HOST = "vps"              # Tailscale MagicDNS name (step 1.6)
```

**VPS (bash)**
```bash
VPS_USER="mfarias"
TIMEZONE="UTC"
```

---

## 1.0 Prerequisites

*Make sure you have a way back in before changing anything that could lock you out.*

- [ ] Confirm the OS: keep Debian 12, or reinstall Ubuntu 24.04 now in hPanel (reinstalling later wipes everything)
- [ ] Test hPanel > VPS > **Browser terminal** as root. It's your way in if SSH breaks, and the firewall doesn't affect it
- [ ] Save the root password in a password manager
- [ ] Create an SSH key (if you don't have one) and add the public key in hPanel > VPS > Settings > SSH keys
- [ ] (recommended) Check snapshots are available in hPanel

```powershell
ssh-keygen -t ed25519
Get-Content "$HOME\.ssh\id_ed25519.pub"
```

## 1.1 First login, update and base tools

*A fresh image ships with outdated packages. Patch them and install what the next steps need.*

```powershell
ssh "root@$VPS_IP"
```

```bash
apt update && apt upgrade -y
apt install -y sudo curl rsync tmux   # tmux is optional
reboot                                # loads a new kernel if one was installed
```

✅ After reconnecting: `sudo --version && curl --version`

## 1.2 Sudo user and SSH key

*A separate user lets you turn off root login in 1.3.* Run as root, and keep this session open until 1.3 is done.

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

*Closes the two most attacked ways in: password guessing and direct root login.*

```bash
sudo sed -i -E 's/^#?\s*(PasswordAuthentication|PermitRootLogin)\s.*/\1 no/' /etc/ssh/sshd_config
sudo grep -ri -e passwordauthentication -e permitrootlogin /etc/ssh/sshd_config.d/   # fix or delete any "yes" (first value wins)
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

*Keeps the system patched without you, keeps logs consistent, and slows down password guessing while SSH is still public.*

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
timedatectl                               # Time zone: UTC
sudo fail2ban-client status sshd          # answers
```

## 1.5 Firewall (hPanel)

*Drops all incoming traffic you don't explicitly allow, before it reaches the server.* In hPanel > VPS > Security > Firewall. Changes take ~2 minutes.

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

*Takes SSH off the public internet. You connect through a private encrypted network (your tailnet) that only your devices join.*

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
| `timedatectl` | `UTC` |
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

## Debian 12 vs the materials (Ubuntu 24.04)

| Materials | Debian 12 |
|---|---|
| `sudo` and `curl` come installed | `apt install -y sudo curl rsync` |
| `/var/run/reboot-required` appears after kernel updates | Only after unattended-upgrades is installed, so reboot after the first upgrade |
| ListenAddress applied with `restart ssh.socket` | `systemctl restart ssh` (no socket activation) |
| Fail2ban works out of the box | Needs `backend = systemd` |
| `tail -f /var/log/auth.log` | `journalctl -u ssh -f` |
| Check `50-cloud-init.conf` | Check every file in `sshd_config.d/`, then confirm with `sshd -T` |
