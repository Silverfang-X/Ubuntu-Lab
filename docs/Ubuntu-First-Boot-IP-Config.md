# Ubuntu First Boot and Wifi Config (HP G62)

**Date:** 18/12/2026
**System:** Ubuntu LTS Server (text console on tty1, no desktop at first)
**Goal:** Get the HP online over wifi
**Result:** Wifi connected

---

## 1. First boot and the login problem

Ubuntu Server has no graphical login screen. The console shows `hostname login:`.

- At `login:` I type my lowercase username, not my display name.
- At `Password:` nothing appears while I type, not even dots. That's normal on Linux.

### Problem: password rejected
- **Symptom:** `login` and `sudo` kept saying the password was wrong, and it took many attempts before it worked. Plugging in an external keyboard didn't help.
- **Part of the cause:** right after boot the system is still starting services in the background, and on this old laptop the login prompt shows up before it has settled. Waiting a minute or two before typing helps.
- **What fixed it:** I reset my password from GRUB recovery mode.
  1. Reboot and hold **Shift** right after the HP logo. If it boots in UEFI, tap **Esc** repeatedly instead. This opens the GRUB menu.
  2. Choose **Advanced options for Ubuntu**, then the entry ending in **(recovery mode)**.
  3. Choose **root** (Drop to root shell prompt) and press Enter.
  4. Run these one at a time:
     ```
     mount -o remount,rw /
     ls /home
     passwd username
     ```
     Use the name that `ls /home` prints in place of `username`. It asks for the new password twice, and nothing shows while I type.
  5. Run `reboot`.

### Reading it later
`systemd-analyze` and `systemd-analyze blame | head` show how long boot takes and which services are slowest. I haven't looked at these yet.

---

## 2. Finding the network interfaces

```
ip -br a
```

| Interface | What it is | How to tell |
|---|---|---|
| `lo` | Loopback | Always there, ignore it |
| `enp3s0` | **Ethernet** port | `en` prefix means Ethernet |
| `wlo1` | **Wifi** adapter | `wl` prefix means wireless |

I had assumed `enp3s0` was the wifi. It's the Ethernet port, and `wlo1` is the wifi. Seeing `wlo1` also meant the wifi driver loaded by itself.

---

## 3. Configuring wifi with netplan

Ubuntu Server has no network icon. Networking is set in a YAML file in `/etc/netplan/`.

### Open the file
```
ls /etc/netplan/
sudo nano /etc/netplan/<the-file>.yaml
```
`sudo` asks for my own account password, the same one I log in with.

### What the installer's default file looked like
```yaml
network:
  ethernets:
    enp3s0:
      match:
        macaddress: xx:xx:xx:xx:xx:xx
      set-name: enp3s0
  version: 2
  wifis: {}
```
`wifis: {}` is an empty placeholder. In YAML, `{}` means "empty", which is why no wifi was set up yet.

### What I changed
I deleted the ` {}` after `wifis:` and added the wifi block underneath. **No braces anywhere** once the block is filled in.

```yaml
network:
  ethernets:
    enp3s0:
      match:
        macaddress: xx:xx:xx:xx:xx:xx
      set-name: enp3s0
  version: 2
  wifis:
    wlo1:
      dhcp4: true
      access-points:
        "YourNetworkName":
          password: "YourPassword"
```

- `wlo1` is the wifi interface name from `ip -br a`.
- `dhcp4: true` lets the router hand out the IP address.
- The network name and password go inside the quotes. The name is case-sensitive.
- I left the real MAC address on the `macaddress:` line as it was.

I nearly wrapped the block in `{ }` by mistake. That's wrong here, because braces are YAML's shorthand for compact or empty data.

### Saving in nano
**Ctrl+O**, **Enter**, then **Ctrl+X**.

---

## 4. Why the indentation matters

In YAML there are no end markers or brackets for sections, so **the indentation is the structure**. The number of leading spaces tells netplan which line belongs to which.

- **Spaces only, never Tab.**
- **A child is indented further than its parent.** `wlo1:` is inside `wifis:`, so it has more spaces.
- **Siblings line up exactly.** `ethernets:`, `version:` and `wifis:` are all children of `network:`, so they start at the same column.
- Two spaces per level is the usual convention. One space per level also works, as long as it's consistent.

My file, with two spaces per level:

| Line | Spaces |
|---|---|
| `network:` | 0 |
| `ethernets:`, `version:`, `wifis:` | 2 |
| `enp3s0:`, `wlo1:` | 4 |
| `match:`, `set-name:`, `dhcp4:`, `access-points:` | 6 |
| `macaddress:`, `"YourNetworkName":` | 8 |
| `password:` | 10 |

If `wifis:` isn't lined up with `ethernets:`, netplan treats it as part of the wrong section and rejects the file.

---

## 5. Applying it and checking

```
sudo chmod 600 /etc/netplan/<the-file>.yaml
sudo netplan try
```

- `chmod 600` locks the file to root, because the wifi password is stored in plain text in it.
- `netplan try` applies the config temporarily and rolls back by itself if the network breaks. I press **Enter** to keep it.

Then:
```
ip -br a
ping -c 3 archive.ubuntu.com
```
`wlo1` showed an address and the wifi worked.

---

## 6. Updating the system

### `apt upgrade` waiting for a lock
After `sudo apt update` worked, `sudo apt upgrade` printed:

```
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 2831 (unattended-upgr)
```

- **What it means:** Ubuntu's automatic updater (`unattended-upgrades`) started as soon as the laptop got online, and only one package tool can run at a time. `apt` just waits its turn.
- **What I did:** waited. I didn't kill the process and didn't touch the lock files. It cleared after a while and the upgrade carried on.

### Kernel message after the upgrade
The upgrade ended with:
- the running kernel isn't the expected one (7.0.0-48-generic)
- restarting to load the new kernel won't be handled automatically
- service restarts are being deferred

This is normal after a kernel update. The new kernel only loads after a reboot. I installed `git` and `neovim` first, then rebooted.

---

## 7. Set up so far

- i3 installed, started with `startx` (`~/.xinitrc` contains `exec i3`)
- i3's screen lock kicked in while I was away and said my password was wrong (see the password problem in section 1)
- xterm set up with the Iosevka font and my own colorscheme
- `git` configured and connected to my GitHub account
- `neovim` set up with language servers and coc.nvim

---

## 8. Quick reference

| Problem | What I check |
|---|---|
| Password rejected | Wait a minute or two after boot, then type slowly. If it still fails, reset it from GRUB recovery mode (section 1) |
| Not sure which interface is wifi | `ip -br a`: `wl*` is wifi, `en*` is Ethernet |
| netplan parse error | Indentation, a stray tab, leftover braces, missing quotes |
| Wifi won't connect | Network name case, password, `networkctl status wlo1` |
| `apt` waiting for a lock | Let `unattended-upgrades` finish, don't delete lock files |
| Kernel update message | Reboot when the upgrade is done |
