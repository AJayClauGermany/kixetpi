---
title: Raspberry Pi OS VM trial
description: Results from running all four stages on the real Raspberry Pi OS Lite image in QEMU, and how to repeat the setup.
prev: false
next: false
---

On 24 December 2026 (UTC), an AI agent followed the four stages and the save-points page on the **real Raspberry Pi OS Lite image** in an emulator. This page records what passed, what had to be adapted, which mistakes in the guides it found, and how to build the same test setup.

:::caution[Not a hardware test]
An emulator cannot check Imager's screens, Wi-Fi, Bluetooth, power, temperature, speed, real card behavior, or the Pi's boot firmware. The [four stages](/kixetpi/#follow-the-four-stages) remain untested on a Raspberry Pi. The [older Lima trial](/kixetpi/reference/vm-test-run/) used generic Debian instead of Raspberry Pi OS.
:::

## What was tested

Two virtual machines ran at the same time because no single one covers everything:

| | Machine A: Pi kernel | Machine B: faster, generic board |
| --- | --- | --- |
| QEMU 8.2.2 board | `raspi3b`, 1 GB RAM | `virt` with a Cortex-A72, 2 GB RAM |
| Kernel | The image's own `6.18.65+rpt-rpi-v8` | Debian's `6.12.117+deb13-arm64` |
| Everything else | Unmodified 2026-12-24 Lite `arm64` image | The same image, plus Debian's kernel modules |
| Use it for | First boot, AppArmor, SSH, sudo, firewall | Long jobs: save points, packages, Nix |
| Do not use it for | Speed or USB conclusions | Any claim about the Pi kernel, including AppArmor |

First-boot settings were written to the boot partition in the format Imager 2.0.12 uses, taken from its source code. Imager itself was not run. A serial console stood in for a keyboard and display.

## Results

| Stage | Passed | Adapted or not tested |
| --- | --- | --- |
| [1. Base](/kixetpi/guides/raspberry-pi-os/) | Image checksum, first boot, card resize, hostname, user, key, password, and time zone; host fingerprint at the console matching SSH; `apt update`; baseline commands. On the older 2026-10-06 image, a real upgrade (98 packages upgraded, 11 added, 1 removed) and a reboot into the new Pi kernel. | Imager's screens and Wi-Fi. `rpi-eeprom-update.service` failed because an emulator has no Pi bootloader. The upgrade used `apt-get -y` instead of answering the prompt, with the packages copied in to avoid a slow emulated download; APT still checked them. |
| [Save points](/kixetpi/guides/save-points/) | Install, create (2.2 GB, then 23 MB), list, restore and reboot, delete, refusal of a wrong name. A card with its kernel and init system removed was restored from a second system over emulated USB, then booted. | The name prompt was answered through a pipe. |
| [2. Reduction](/kixetpi/guides/dietpi/) | Bluetooth stop, start, and disable; removal simulations; real removal and reinstallation of `rpi-connect-lite`; journal kept on disk and readable after a reboot; swap inspection. | Bluetooth was inactive because there is no controller. No workload was measured. |
| [3. Hardening](/kixetpi/guides/kicksecure/) | Both ways to require a sudo password, and `visudo` rejecting a broken rule; SSH policy, refused password login, and undo; UFW enabled at the console, kept after reboot, blocking other ports; a deliberate SSH lockout recovered with `ufw disable`; service isolation and its undo. AppArmor confirmed **off** on the stock kernel. | A small test web service stood in for your application. `unattended-upgrades` is not installed on Lite, so its check was skipped. |
| [4. Nix](/kixetpi/guides/nix/) | Nix 2.35.6 checksum and interactive install; lock, preview, build, and activation; package removal; rollback; garbage collection; reboot. Then the move from the 26.05 to the 26.11 branches, and a new configuration on 26.11. | The test network blocked `api.github.com`, so the inputs came from the official channel archive and a copy of the Home Manager branch, at the same revisions as the branches. Uninstalling Nix was not tested. |

## Problems found in the guides

These are now corrected in the linked sections.

| Problem | Effect | Where |
| --- | --- | --- |
| `ufw --dry-run enable` writes `ENABLED=yes`. | The firewall started at the next boot although it was never enabled. A later `ufw allow` failed and lost its IPv6 rule. | [Stage 3 §3](/kixetpi/guides/kicksecure/#3-add-a-firewall-for-a-simple-headless-pi) |
| `raspi-config`'s sudo question preselects the current state. | Pressing Enter on a passwordless system kept it passwordless. | [Stage 3 §1](/kixetpi/guides/kicksecure/#optional-require-a-sudo-password) |
| Raspberry Pi OS shares sudo logins between sessions. | `sudo -v` in a "fresh" session passed without a password. | [Stage 1 §4](/kixetpi/guides/raspberry-pi-os/#check-the-first-login), [Stage 3 §2](/kixetpi/guides/kicksecure/#2-verify-key-only-ssh-before-disabling-passwords) |
| The boot partition keeps the account password hash. | An unprivileged account could read it. | [Stage 1 §4](/kixetpi/guides/raspberry-pi-os/#protect-the-first-boot-files) |
| SSH works before first-boot setup ends. | The time zone was still wrong at the first login. | [Stage 1 §4](/kixetpi/guides/raspberry-pi-os/#check-the-first-login) |
| A healthy first boot reports `degraded done`. | The documented check looked like a failure. | [Stage 1 §4](/kixetpi/guides/raspberry-pi-os/#check-the-first-login) |
| `/etc/rpi/swap.conf.d/` does not exist by default. | The inspection command printed an unexplained error. | [Stage 2 §5](/kixetpi/guides/dietpi/#5-keep-the-stock-swap-setup-for-now) |
| Links in `llms.txt` pointed to a site address that no longer exists. | An agent starting there reached only 404 pages. | Site configuration |

## Repeat the setup

You need a Linux computer with QEMU 8.2 or later, `mtools`, and about 40 GB of free disk space. Ask before creating the machines, and keep them on a private virtual network. Without hardware virtualization for ARM, expect boots of one to two minutes and several minutes for a save point or a Nix build.

1. Download the Lite `arm64` image, check its published SHA-256, unpack it, and enlarge the file to 16 GB with `truncate -s 16G`.
2. Write `user-data`, `meta-data`, and `network-config` to the image's boot partition, and add `ds=nocloud;i=INSTANCE_ID` to the end of the line in `cmdline.txt`. With `mtools`, address the partition as `-i IMAGE@@8M`.
3. Copy `kernel8.img`, `initramfs8`, `cmdline.txt`, and `bcm2710-rpi-3-b.dtb` out of the boot partition. QEMU does not run the Pi firmware, so pass these files with `-kernel`, `-initrd`, `-append`, and `-dtb`. Copy them out again **before every boot**, because first-boot setup and kernel updates change them.
4. Start machine A:

```sh title="Linux test computer: start the Pi kernel machine"
qemu-system-aarch64 -M raspi3b -no-reboot -display none \
  -kernel kernel8.img -initrd initramfs8 -dtb bcm2710-rpi-3-b.dtb \
  -append "$(cat cmdline-adapted.txt)" \
  -drive file=card.img,if=sd,format=raw \
  -serial null -serial mon:stdio \
  -netdev tap,id=n0,ifname=tap0,script=no,downscript=no \
  -device usb-net,netdev=n0
```

`cmdline-adapted.txt` is the image's line with `console=serial0,115200 console=tty1` replaced by `console=tty1 console=ttyS0,115200`, `8250.nr_uarts=1` added, and these emulator-only settings appended. **Never copy them to a real Pi:**

| Setting | Why the emulator needs it |
| --- | --- |
| `initcall_blacklist=bcm2835_wdt_driver_init` | QEMU's watchdog resets the machine as soon as Linux starts it. |
| `systemd.mask=fstrim.service` | Trimming the emulated card writes all 16 GB and stalls the first boot. |
| `dwc_otg.fiq_enable=0 dwc_otg.fiq_fsm_enable=0 dwc_otg.lpm_enable=0` | Without them, the emulated USB network adapter receives nothing. |
| `module_blacklist=cdc_subset` | Two drivers compete for the emulated adapter. If this one wins, the adapter is named `usb0` instead of `eth0` and saved network settings no longer apply. |

Machine A also needs these adjustments:

- NetworkManager gave the emulated adapter only a link-local address. At the console, add a normal profile with `sudo nmcli connection add type ethernet ifname eth0 con-name lan ipv4.method auto`.
- A reboot ends with `Reboot failed -- System halted`, and a power-off ends in a kernel panic. Both are harmless here once `reboot.target` or `poweroff.target` was reached. Stop QEMU and start it again.

Machine B boots Debian's ARM64 kernel with virtio disk and network devices. Two points matter:

- Put the virtio and `ext4` modules in the initramfs, and the full module tree in the image's root filesystem.
- **Provide `/dev/hwrng` before the root filesystem is mounted**, by adding `-device virtio-rng-pci` and its module to the initramfs. Without it, Raspberry Pi OS's `set_partuuid` script stops halfway and leaves the root filesystem writable. systemd then enables extra services, such as `nftables` and `systemd-networkd`, that are off on a real image. If that happened, compare `systemctl list-unit-files --state=enabled` with machine A and disable the extras before testing.

## Notes for an agent running this trial

- Give each machine its own launcher, and confirm that the old QEMU process is gone before you start another on the same card.
- Run anything that can take more than a minute as a detached job in the guest, with a log file. Several times during this trial a client timeout ended while `apt-get` or `home-manager` kept running, and the next command then collided with it.
- Answer the console, not SSH, for the UFW step. Over SSH, `ufw enable` asks for confirmation. Without a terminal it prints `Aborted` and still returns status 0.
- Before you blame the guide for a result, reproduce it on machine A. The extra services described above first looked like a real firewall conflict.

## Sources

- [Raspberry Pi OS Lite release notes](https://downloads.raspberrypi.com/raspios_lite_arm64/release_notes.txt) and [Raspberry Pi Imager 2.0.12 source](https://github.com/raspberrypi/rpi-imager/tree/v2.0.12).
- [QEMU Raspberry Pi boards](https://www.qemu.org/docs/master/system/arm/raspi.html) and [`virt` board](https://www.qemu.org/docs/master/system/arm/virt.html).
- [cloud-init NoCloud data source](https://docs.cloud-init.io/en/latest/reference/datasources/nocloud.html).
- [`ufw` 0.36.2 in Debian Trixie](https://packages.debian.org/trixie/ufw). The dry-run behavior is in `set_enabled()` in its `frontend.py`.
