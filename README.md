<div align="center">

# 🐧 The Linux Boot Process

### ⚡ From Power On to the Bash Prompt

<img src="boot-cartoon.svg" alt="Cartoon computer waking up and booting Linux" width="100%">

![RHEL](https://img.shields.io/badge/RHEL-10-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-6.12-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![GRUB](https://img.shields.io/badge/GRUB-2-4A90E2?style=for-the-badge)
![Updated](https://img.shields.io/badge/Updated-Dec_2026-2EA44F?style=for-the-badge)

**What really happens after you press the power button?** 🤔<br>
Follow the journey step by step, with commands you can try yourself.

</div>

---

## 📚 Contents

1. [The big picture](#%EF%B8%8F-the-big-picture)
2. [Firmware: UEFI or BIOS](#-1-firmware-uefi-or-bios)
3. [Boot loader: GRUB 2](#-2-boot-loader-grub-2)
4. [Kernel and initramfs](#-3-kernel-and-initramfs)
5. [systemd](#%EF%B8%8F-4-systemd-pid-1)
6. [Login to Bash](#-5-from-login-prompt-to-bash)
7. [Recovery and hardening](#%EF%B8%8F-6-recovery-and-hardening)
8. [Troubleshooting](#-7-troubleshooting)
9. [Old vs new](#-old-vs-new)

---

## 🗺️ The big picture

```mermaid
flowchart TD
    A([🔌 Power on]) --> B[🧩 Firmware: UEFI or BIOS]
    B --> C[🥾 Boot loader: GRUB 2]
    C --> D[🧠 Kernel + initramfs]
    D --> E[💾 Real root filesystem]
    E --> F[⚙️ systemd, PID 1]
    F --> G[🔑 Login: getty or display manager]
    G --> H([💻 Bash shell])
```

---

## 🔌 1. Firmware: UEFI or BIOS

At power on, the CPU starts running firmware stored on the motherboard. It tests and initializes the hardware (POST), then looks for something to boot, following the configured boot order.

| | Legacy BIOS | UEFI |
|---|---|---|
| Boot code | First sector of the disk (MBR) | `.efi` program on the EFI System Partition |
| Usual partition table | MBR | GPT |
| Secure Boot | No | Yes |

**UEFI** reads the FAT-formatted EFI System Partition (mounted at `/boot/efi`) and starts a boot program from it. With Secure Boot on, the chain is normally `shim` → GRUB → kernel, and signatures are verified along the way.

**Legacy BIOS** loads the first 512-byte sector of the boot disk into memory and runs it:

```text
| Boot code: 446 bytes | Partition table: 64 bytes | Signature 0x55AA: 2 bytes |
```

Check which mode your system used:

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

---

## 🥾 2. Boot loader: GRUB 2

The boot loader's job is to load the kernel and initramfs into memory and pass the kernel its command line.

On **BIOS** systems, the 446 bytes of boot code are too small to understand filesystems. GRUB therefore loads in steps:

1. `boot.img` in the MBR loads `core.img`.
2. `core.img` sits in the gap after the MBR (or in a BIOS boot partition on GPT). It contains enough drivers to read `/boot`.
3. GRUB then reads its configuration and shows the menu.

This solves the classic chicken-and-egg problem: you need a filesystem driver to read the files, so the driver is built into `core.img`.

On **UEFI** systems, the firmware loads GRUB directly as an `.efi` file.

Important files on RHEL:

| Path | Purpose |
|---|---|
| `/etc/default/grub` | Settings you edit |
| `/boot/grub2/grub.cfg` | Generated file, don't edit by hand |
| `/boot/loader/entries/` | One entry per installed kernel |

Useful commands:

```bash
# Show all boot entries
sudo grubby --info=ALL

# Add a kernel argument to every entry
sudo grubby --update-kernel=ALL --args="audit=1"

# Regenerate the config after editing /etc/default/grub
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## 🧠 3. Kernel and initramfs

The kernel decompresses itself, sets up memory management, CPUs and built-in drivers, and unpacks the **initramfs** into a temporary root filesystem in RAM.

The initramfs holds the drivers and tools needed to reach the real root filesystem, for example storage drivers, LVM, RAID or LUKS decryption. On RHEL it is built by **dracut**.

Inside it, `/init` (systemd on RHEL) finds the real root, mounts it and switches to it with `switch_root`.

```bash
# Look inside the initramfs
sudo lsinitrd | less

# Rebuild it for the running kernel
sudo dracut -f /boot/initramfs-$(uname -r).img $(uname -r)

# See the arguments the kernel booted with
cat /proc/cmdline
```

---

## ⚙️ 4. systemd (PID 1)

systemd is the first process on the real system. It starts services in parallel, based on their dependencies.

Instead of runlevels, it uses **targets**:

| Old runlevel | systemd target |
|---|---|
| 0 | `poweroff.target` |
| 1 | `rescue.target` |
| 3 | `multi-user.target` |
| 5 | `graphical.target` |
| 6 | `reboot.target` |

`/etc/inittab` is no longer used to configure this.

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl enable --now sshd
systemctl --failed
```

A minimal custom service, saved as `/etc/systemd/system/hello.service`:

```ini
[Unit]
Description=Log a hello message at boot

[Service]
Type=oneshot
ExecStart=/usr/bin/logger "Hello from boot"

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hello.service
```

`/etc/rc.d/rc.local` still works for compatibility if you make it executable, but a unit file is the better choice.

---

## 🔑 5. From login prompt to Bash

On a text console, `agetty` shows the login prompt and runs `login`. On a desktop, a display manager such as GDM does this job.

`login` authenticates you through **PAM** and starts your shell. For a Bash login shell, the usual order on RHEL is:

1. `/etc/profile`, which also runs the scripts in `/etc/profile.d/`
2. `~/.bash_profile`
3. `~/.bashrc` (called by `~/.bash_profile`)
4. `/etc/bashrc` (called by `~/.bashrc`)

`~/.bashrc` runs for each new interactive non-login shell. `~/.bash_logout` runs when a login shell exits. `/etc/inputrc` holds keyboard settings read by the Readline library.

---

## 🛠️ 6. Recovery and hardening

> [!WARNING]
> Practise these on a test VM first.

### Boot into rescue mode

At the GRUB menu press `e`, add this to the end of the `linux` line, then press `Ctrl+X`:

```text
systemd.unit=rescue.target
```

Rescue mode asks for the root password.

### Reset a forgotten root password (RHEL 10)

Add `init=/bin/bash` to the end of the `linux` line, press `Ctrl+X`, then run:

```bash
mount -o remount,rw /
passwd root
touch /.autorelabel      # fixes SELinux labels on the next boot
exec /usr/sbin/init
```

On RHEL 8 and 9, the usual method is `rd.break`, followed by `chroot /sysroot`.

### Protect the boot menu

```bash
sudo grub2-setpassword
```

This stops casual editing of boot entries. It does not protect the data if someone has physical access, so also use a firmware password and disk encryption (LUKS).

---

## 🚑 7. Troubleshooting

| Symptom | Where to look |
|---|---|
| No boot device found | Firmware boot order, EFI System Partition |
| `grub rescue>` prompt | GRUB installation or missing `/boot` files |
| Dropped to a `dracut` shell | Root device, LVM or missing storage driver |
| Kernel panic | Initramfs, kernel arguments, try an older kernel |
| Emergency mode | Errors in `/etc/fstab` |
| Slow boot | `systemd-analyze blame` |

```bash
journalctl -b          # logs from this boot
journalctl -b -1       # previous boot (needs a persistent journal)
dmesg -T               # kernel messages
systemd-analyze        # time spent in each boot stage
systemd-analyze critical-chain
```

---

## 🔄 Old vs new

| Older Linux (RHEL 5 era) | Today |
|---|---|
| BIOS + MBR | UEFI + GPT (BIOS still exists) |
| LILO or GRUB Legacy | GRUB 2 |
| `grub.conf` | `grub.cfg` and boot entry files |
| `initrd` + `linuxrc` | `initramfs` built by dracut |
| SysV `init` + `/etc/inittab` | systemd |
| Runlevels | Targets |
| `mingetty` | `agetty` |
| `chkconfig`, `service` | `systemctl` |

---

## 🎯 Quick self-test

1. Why can't the 446 bytes of MBR boot code read `/boot` on their own?
2. What is the initramfs for, and what happens if it lacks your storage driver?
3. Which target matches the old runlevel 3?
4. Which file would you check first if the system drops into emergency mode?

<details>
<summary><b>👉 Click to see the answers</b></summary>

1. 446 bytes is too small to hold filesystem drivers.
2. It provides what is needed to reach the real root. Without your storage driver, boot stops, often in a `dracut` shell.
3. `multi-user.target`
4. `/etc/fstab`

</details>

---

<div align="center">

⭐ **Found this useful? Give the repo a star!** ⭐

</div>
