# Ubuntu Server Install on the HP G62

**Date:** 18/12/2026
**Machine:** HP G62
**What I did:** Replaced OpenBSD with Ubuntu LTS 26.04.01 (Server)
**Install media:** USB stick written with Rufus

---

## 1. Before I started

- Ubuntu ISO downloaded and written to a USB with Rufus
- Laptop on the charger
- Decided to install **offline**, with no network setup in the installer
- Decided to **replace OpenBSD**, so wiping the disk was fine

## 2. Booting from the USB

1. Power on and tap **Esc** to open the HP Startup Menu.
2. Press **F9** for the boot device options.
3. Pick the USB drive and press Enter.

## 3. What went wrong

### First attempt (17/12, evening)
- The live USB booted very slowly.
- The installer froze while it was scanning for wifi networks during the wireless setup, and I couldn't get out of it, so I shut the laptop down.
- **Fix for next time:** don't set up wifi in the installer. Skip the network step and sort out wifi after the first boot.

### Second attempt (18/12): storage error
- **Error:** `Sorry, there was a problem examining the storage devices on this system.`
- **Cause:** the old OpenBSD partition layout on the internal disk was confusing the installer.
- **What I did:**
  1. Chose to switch to the shell when it asked.
  2. Ran `lsblk` and saw `sda`, `sdb`, `sdc`, some `loop` devices and `sr0`. The `loop` devices are the live system itself, `sr0` is the empty DVD drive, and the USB stick is the one mounted at `/cdrom`.
  3. Wiped the old signatures from the internal disk:
     ```
     sudo wipefs -a /dev/sda
     ```
     This erases the partition table, so I checked the device name with `lsblk` first. It must never be run on the USB stick.
  4. Went back to the installer, which now saw a blank disk.

## 4. What I chose in the installer

| Screen | Choice |
|---|---|
| Network | Skipped (offline install) |
| Guided storage | **Use an entire disk** only |
| LVM | Off |
| Encryption | Off |
| Hostname | _(fill in)_ |
| Username | Short, lowercase, one word |
| Ubuntu Pro | Skipped (not needed) |
| OpenSSH server | Ticked, so I can SSH into this machine from my other laptops |

## 5. Finishing the install

- The progress bar sat for long stretches on "Installing system", which is normal on this laptop.
- I walked off to find my phone before it finished. When I came back the screen said to remove the installation medium and press Enter, and the laptop had shut off.
- Pressing Enter at that screen just triggers the reboot.

## 6. After the install: "No bootable device"

- The laptop wouldn't turn on at first. When it did, there was a battery error at boot and then **No bootable device**.
- My guess is that I knocked the USB when I moved the laptop onto the table.
- I didn't change anything in the BIOS (F10) and I didn't reinstall. On a later power-on it booted into Ubuntu.
- I don't know the exact cause of the battery error. The HP has a weak battery, so I'm keeping it plugged into the charger whenever I'm doing anything important with it.

## 7. Notes to self

- A live USB boots much slower than an installed system, so I shouldn't judge the machine by how the live session feels.
- Skip the wifi step in the installer.
- Leftover partitions from another OS (OpenBSD here) can break the installer's storage check. `wipefs` on the internal disk fixed it.
- Stay at the laptop for the last "remove the installation medium" screen.

---

_Next: `ubuntu-first-boot-ip-config.md`_
