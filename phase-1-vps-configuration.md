# Phase 1: VPS configuration

Hostinger KVM2 · Debian 12 · prepares the server for Dokploy (Phase 2)

Consolidated from 6 sources: the Dreams of Code "Production ready VPS", "Dokploy", "Belt and Braces (Tailscale)" and "Scorched Earth" videos, the DigitalOcean "Initial Server Setup" tutorial and the Hostinger "Como configurar um VPS em 6 etapas" tutorial. Adapted from Ubuntu 24.04 to Debian 12.

> **Firewall (not from the materials):** all 6 sources use ufw. This guide uses only Hostinger's firewall (hPanel). It filters traffic before it reaches the server, so Docker can't get around it. It drops everything you don't explicitly allow.

**Legend:** 🔴 Required · 🟡 Recommended · ⚪ Optional · 🐧 Debian specific · ✅ Validate

**Phases:** 1. VPS configuration · 2. Dokploy configuration · 3. Hello World CI/CD with GitHub Actions · 4. Scorched Earth

## 1.0 Prerequisites
*Make sure you have a way back in before changing anything that could lock you out.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 🐧 Confirm the OS | Keep Debian 12, or reinstall Ubuntu 24.04 now in hPanel | Debian 12 security support ends June 2028. Changing the OS later wipes all data |
| ☐ 🔴 Test the browser terminal | hPanel > VPS > Browser terminal, log in as root | Your only way in if SSH breaks. The firewall doesn't affect it |
| ☐ 🔴 Save the root password | Password manager | The browser terminal asks for it |
| ☐ 🔴 Create an SSH key (if you don't have one) | `ssh-keygen -t ed25519` in Windows Terminal. The public key is saved to `C:\Users\<you>\.ssh\id_ed25519.pub` | Log in with a key instead of a password, which bots try to guess |
| ☐ 🔴 Add the public key to the VPS | hPanel > VPS > Settings > SSH keys > Add SSH key | Lets you log in as root with the key in 1.1 |
| ☐ 🟡 Check snapshots are available | hPanel > VPS, snapshots section | You'll take a restore point in 1.7 |

## 1.1 First login, update and base tools
*A fresh image ships with outdated packages. Patch them and install what the next steps need.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Log in as root | `ssh root@your_server_ip`, accept the fingerprint | First access, with the key from 1.0 |
| ☐ 🔴 Update the system | `apt update && apt upgrade -y` | Patches known vulnerabilities in the image |
| ☐ 🔴 🐧 Install the base tools | `apt install -y sudo curl rsync` | Minimal Debian images often lack them: `sudo` for your user, `curl` for the installers, `rsync` to copy the key |
| ☐ ⚪ Install tmux | `apt install -y tmux` | Keeps your session running if SSH drops. Reconnect with `tmux attach` |
| ☐ 🔴 🐧 Reboot | `reboot`, reconnect after 1 to 2 minutes | Loads a new kernel if the update installed one. On Debian the reboot flag only works after 1.4 |
| ☐ ✅ Validate | After reconnecting: `sudo --version` and `curl --version` answer | The tools are installed |

## 1.2 Sudo user and SSH key
*Working as root means any mistake or stolen session has full control. A separate user lets you turn off root login in 1.3.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Check root has your key | `cat ~/.ssh/authorized_keys` | That's the key you'll copy |
| ☐ 🔴 Create your user | `adduser yourname`, then `id yourname`. Avoid admin, user or test | Avoid using root day to day. Bots try common names first |
| ☐ 🔴 Give it sudo | `usermod -aG sudo yourname` | Lets you run admin commands without being root |
| ☐ 🔴 Copy the key | `rsync --archive --chown=yourname:yourname ~/.ssh /home/yourname` (no slash after `~/.ssh`) | The same key logs in as the new user |
| ☐ 🔴 Check the permissions | `ls -la /home/yourname/.ssh/` shows `authorized_keys` as `-rw-------` | sshd ignores key files whose permissions are too open |
| ☐ 🔴 Keep the root session open | Don't close it until 1.3 is done | Your fallback if the key fails |
| ☐ ✅ Validate | New terminal: `ssh yourname@your_server_ip`, then `sudo whoami` prints `root` | Key login and sudo both work |

## 1.3 SSH hardening
*Closes the two most attacked ways in: password guessing and direct root login.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Turn off password and root login | `sudo nano /etc/ssh/sshd_config`: set `PasswordAuthentication no` and `PermitRootLogin no` (remove the `#`) | Only key logins are accepted, and never as root |
| ☐ 🔴 🐧 Check the drop-in files | `sudo grep -ri -e passwordauthentication -e permitrootlogin /etc/ssh/sshd_config.d/`. Fix or delete any `yes` | Debian reads this folder first, and the first value wins |
| ☐ ⚪ Disable PAM | In the same file: `UsePAM no` | In the video and your summary. Password login is already off without it. It also turns off the system's login session modules |
| ☐ 🔴 Check the syntax | `sudo sshd -t` (no output means OK) | A broken config stops sshd from starting |
| ☐ 🔴 Check the effective settings | Snippet 1.3a: all three must say `no` | Shows what sshd will really use after reading every file |
| ☐ 🔴 🐧 Apply | `sudo systemctl reload ssh` | On Debian the service is called `ssh` |
| ☐ ✅ Validate | New terminal: `ssh yourname@...` works. `ssh root@...` is refused. `ssh -o PubkeyAuthentication=no yourname@...` fails with `Permission denied (publickey)`. Then close the root session | Proves the key works and both password and root login are blocked |

**Snippet 1.3a**
```bash
sudo sshd -T | grep -Ei "passwordauthentication|permitrootlogin|kbdinteractiveauthentication"
```

## 1.4 Base hardening
*Keeps the system patched without you, keeps logs readable, and slows down password guessing while SSH is still public.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Turn on automatic security updates | `sudo apt install -y unattended-upgrades`, then `sudo dpkg-reconfigure -plow unattended-upgrades` and choose Yes | Security patches install automatically, and kernel updates get flagged for a reboot |
| ☐ 🟡 Set the timezone | `sudo timedatectl set-timezone America/Sao_Paulo` | Logs and backup schedules use your local time |
| ☐ 🟡 🐧 Install Fail2ban | Snippet 1.4a | Bans IPs after repeated failed logins until 1.6 closes public SSH. Debian 12 has no `auth.log`, so fail2ban must read the system journal (`backend = systemd`) |
| ☐ ✅ Validate | `cat /etc/apt/apt.conf.d/20auto-upgrades` shows `"1"` twice. `timedatectl` shows `America/Sao_Paulo`. `sudo fail2ban-client status sshd` answers | All three are active |

**Snippet 1.4a**
```bash
sudo apt install -y fail2ban python3-systemd
printf "[sshd]\nbackend = systemd\n" | sudo tee /etc/fail2ban/jail.local
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

## 1.5 Firewall (hPanel)
*Drops all incoming traffic you don't explicitly allow, before it reaches the server. Rule changes take effect within about two minutes.*

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Create the firewall group | hPanel > VPS > Security > Firewall > Add firewall, name it `vps-fw` | Hostinger's firewall sits outside the server, so Docker can't get around it |
| ☐ 🔴 Allow SSH for now | Rule: Accept, TCP, port 22, source anywhere | You still log in through the public IP until 1.6 |
| ☐ 🔴 Activate it on the server | Attach `vps-fw` to this VPS | Everything else is dropped |
| ☐ ✅ Validate SSH | Wait 2 minutes, then `ssh yourname@your_server_ip` from a new terminal | You still have access |
| ☐ ✅ Validate outgoing traffic | `sudo apt update` and `curl -I https://tailscale.com` | Hostinger's docs don't say whether replies to the server's own connections are allowed. If these fail, detach the group and check the rules |
| ☐ ✅ Validate IPv6 | In the group, check the rules apply to IPv6 too | Hostinger's firewall filters both. An open IPv6 path would skip your rules |

## 1.6 Tailscale and closing public SSH
*Takes SSH off the public internet. You connect through an encrypted private network that only your own devices join (your "tailnet"). hPanel only sees Tailscale's encrypted UDP traffic, so SSH keeps working inside it even with port 22 closed.*

**Setup**

| What to do | How | Motive |
|---|---|---|
| ☐ 🔴 Create a Tailscale account | tailscale.com, free Personal plan | It's free for up to 100 devices and 3 users |
| ☐ 🔴 Install it on the VPS | Snippet 1.6a, then open the login link it prints | Adds the VPS to your tailnet |
| ☐ 🔴 Install it on your laptop | Tailscale app, logged in to the same account | Your laptop joins the same tailnet |
| ☐ 🔴 Rename the VPS and turn on MagicDNS | Admin console: rename it to `vps`, check MagicDNS is on | You can use `vps` instead of an IP |
| ☐ 🔴 Disable key expiry | Admin console > the VPS's menu > Disable key expiry | Otherwise you lose access after about 180 days |
| ☐ 🔴 Note the Tailscale IPs | `tailscale ip -4` and `tailscale ip -6` | Needed for the first Dokploy login (Phase 2) and ListenAddress |
| ☐ ⚪ Add an SSH shortcut | `Host vps` entry in `~/.ssh/config` | Shorter commands |
| ☐ ✅ Validate | From your laptop: `ssh yourname@vps` | Must work before you close public SSH |

**Snippet 1.6a**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

**Lockdown** (only after the validation above passes, with the browser terminal open)

| What to do | How | Motive |
|---|---|---|
| ☐ 🟡 Allow Tailscale direct connections | `vps-fw`: Accept, UDP, port 41641, source anywhere | Tailscale connects directly instead of through its relay servers. It also keeps the group active, because a group needs at least one rule |
| ☐ 🔴 Close public SSH | `vps-fw`: delete the TCP 22 rule | Port 22 is no longer reachable from the internet |
| ☐ ✅ Validate | After 2 minutes: `ssh yourname@your_server_ip` times out, and `ssh yourname@vps` works | Public SSH is closed, tailnet SSH is open |
| ☐ ⚪ Validate the direct connection | From your laptop: `tailscale ping vps` | Replies come from the VPS's IP, not "via DERP" (a relay) |
| ☐ 🟡 Test after a reboot | `sudo reboot`, then `ssh yourname@vps` | Proves it survives a restart |
| ☐ ⚪ 🐧 Make sshd listen only on Tailscale | Add `ListenAddress <tailscale IPv4>` and `ListenAddress <tailscale IPv6>` to `sshd_config`, then `sudo sshd -t && sudo systemctl restart ssh`. Check that `systemctl is-enabled ssh.socket` says `disabled` | sshd doesn't listen on the public IP at all, even if the firewall group is ever detached. If it fails after a reboot (it started before Tailscale), remove the lines |

## 1.7 Close out Phase 1

| What to do | How | Motive |
|---|---|---|
| ☐ 🟡 Take a snapshot | hPanel > VPS, snapshots section | A clean, hardened restore point before Dokploy |

**Phase 1 is done when:**

| ✅ Check | Expected |
|---|---|
| ☐ `ssh yourname@vps` | Works |
| ☐ `ssh yourname@your_server_ip` (Windows: `Test-NetConnection your_server_ip -Port 22`) | Times out or fails |
| ☐ Root login and password login over SSH | Refused |
| ☐ hPanel firewall group `vps-fw` | Attached to the VPS, with only UDP 41641 allowed |
| ☐ `sudo apt update` | Works |
| ☐ `sudo fail2ban-client status sshd` | Answers |
| ☐ `cat /etc/apt/apt.conf.d/20auto-upgrades` | `"1"` twice |
| ☐ `timedatectl` | `America/Sao_Paulo` |
| ☐ Tailscale admin console | Key expiry disabled for `vps` |

## If you get locked out
Log in as root through hPanel > VPS > Browser terminal. The firewall doesn't affect it.

| Problem | Fix |
|---|---|
| Firewall blocked SSH | hPanel: add the TCP 22 rule back to `vps-fw`, or detach the group |
| `apt update` or Tailscale can't connect out | hPanel: detach `vps-fw` and check its rules |
| sshd won't start | `sshd -t`, `systemctl status ssh`, 🐧 `journalctl -u ssh -n 50` |
| Tailscale is down | `tailscale status`, then `tailscale up` |
| ListenAddress broke SSH | Comment out the lines, then `systemctl restart ssh` |
| Key is rejected | `chmod 700 /home/yourname/.ssh && chmod 600 /home/yourname/.ssh/authorized_keys` |

## 🐧 Debian 12 vs the materials (Ubuntu 24.04)

| Materials | Debian 12 |
|---|---|
| `sudo` and `curl` come installed | `apt install -y sudo curl rsync` |
| `/var/run/reboot-required` appears after kernel updates | Only after unattended-upgrades is installed, so reboot after the first upgrade |
| ListenAddress applied with `restart ssh.socket` | `systemctl restart ssh` (no socket activation) |
| Fail2ban works out of the box | Needs `backend = systemd` |
| `tail -f /var/log/auth.log` | `journalctl -u ssh -f` |
| Check `50-cloud-init.conf` | Check every file in `sshd_config.d/`, then confirm with `sshd -T` |
