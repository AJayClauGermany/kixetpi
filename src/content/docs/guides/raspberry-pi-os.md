---
title: 1. Start with Raspberry Pi OS Lite
description: Choose the base image, establish recoverable access, update it, and record an unchanged Raspberry Pi OS baseline.
---

Start with the official Raspberry Pi OS Lite image. Lite has no desktop environment, so there is no desktop stack to remove before you begin. Keep its kernel, firmware, hardware integration, and package repositories throughout the guide.

:::caution[Untested walkthrough]
This is a proposed procedure for a separate test Pi. We have not tested the full procedure on hardware yet. Commands below run on the Pi unless their title explicitly names the administration computer.
:::

## At a glance

- **Goal:** A booted, updated Raspberry Pi OS Lite installation with key-based SSH, a recorded baseline, and a known-good spare card.
- **Runs on:** Administration computer (imaging, SSH key), then the Pi over SSH and at its local console.
- **You need:** The hardware listed in [Before you start](/kixetpi/#before-you-start). No earlier stage.
- **Ends with:** The [checkpoint](#checkpoint-and-troubleshooting): reboot-tested SSH and sudo, clean APT updates, a baseline, and a known-good card.

## What changes and how to recover

| Action | Recovery limit |
| --- | --- |
| Flash an image | Erases the selected storage. Only a separate backup preserves its old contents. |
| Create an SSH key | Adds local key files. An overwritten private key or forgotten passphrase cannot be recovered from the public key. |
| Update packages | Changes system files and may run migration scripts. There is no general one-command undo; use a pre-update full-card backup or rebuild the test card. |
| Inspect the baseline | Reads system state; no configuration rollback is needed. |

## 1. Choose the hardware and image

The initial target is Raspberry Pi OS Lite based on Debian 13, Trixie. The newest Lite image when this page was reviewed was released on 24 December 2026. Use the current Trixie Lite image that Raspberry Pi Imager offers when you run the guide.

Do not choose an image labelled **Raspberry Pi OS (Legacy)**: that is the previous release, Bookworm. If you already have an older installation, start from a fresh image rather than editing the release names in its APT source files.

A Pi 4 with at least 2 GB of RAM and the 64-bit Lite image is the proposed first test target, not an upstream minimum requirement. Earlier or smaller boards are still relevant, but need their own results. Use a reliable power supply, adequate cooling, and a healthy card. Resource tuning will not fix undervoltage or failing storage.

The table below uses *userspace* to mean the programs and libraries outside the kernel. A Pi can run a 64-bit kernel with a 32-bit userspace, so check both; [step 5](#5-confirm-the-release-and-update-normally) shows how.

| Hardware or installation | Route through this guide |
| --- | --- |
| Pi 1 or original Pi Zero / Zero W | Use the compatible 32-bit Lite image offered by Imager. Test stages 1 to 3. Skip this guide's Nix path. |
| Pi 2 | Select the exact model in Imager. Imager currently offers only 32-bit images for this model, so follow the 32-bit path and skip Nix. |
| Pi Zero 2 W or another small-memory 64-bit-capable Pi | Select a compatible image. A 64-bit CPU does not remove the RAM and storage costs of Nix. Begin with the APT-only path. |
| Compatible Pi with a 64-bit Lite installation | Test stages 1 to 3 first. Stage 4 is optional and requires a 64-bit userspace as well as a suitable kernel. |
| 32-bit userspace on a 64-bit kernel | Treat it as the 32-bit path. `uname -m` alone does not establish Nix compatibility. |

Raspberry Pi OS's 32-bit and 64-bit editions do not have interchangeable package archives. The 32-bit edition uses Raspbian packages; the 64-bit edition uses Debian packages. Both retain Raspberry Pi's own packages. Do not add generic Debian ARM repositories to the 32-bit image to obtain missing software.

Use [Raspberry Pi OS downloads](https://www.raspberrypi.com/software/operating-systems/) and [the official getting-started guide](https://www.raspberrypi.com/documentation/computers/getting-started.html). Record the chosen image's name, architecture, release date, and published checksum if you download an image manually. Use the upstream checksum verification instructions rather than a checksum from an unrelated mirror.

## 2. Prepare recovery before first boot

Have these ready:

- A test microSD card or other supported boot medium that can be erased. Keep valuable data elsewhere.
- Another computer for imaging and SSH, with access to the same trusted local network.
- A keyboard and display, or an already working serial console, for recovery when networking fails.
- A second card to keep as your known-good card, and a place outside the Pi to keep a full-card backup and your walkthrough notes.

Do not forward SSH from the internet or expose a fresh test installation publicly. An ordinary home-network trial is the scope of this guide.

### Keep a working card aside

This guide uses two recovery terms throughout:

- A **known-good card** is a bootable card you set aside unchanged, so you can swap it in when the test card fails.
- A **full-card backup** is an image file of a whole card, stored on another computer, that you can write back to a card.

1. Complete this base guide on the first card and confirm it boots and accepts SSH.
2. Shut down, remove it, and label it as the known-good card. Keep it unchanged.
3. Repeat the base setup on the second card and use that one for later experiments.
4. If the test system stops booting, power off and boot the known-good card.

Verify each card's SSH host fingerprint when switching; do not run two devices with the same hostname at once. That spare restores a working base, not later application data or configuration. Keep important files and notes outside the test card.

### If you need an exact snapshot

Raspberry Pi Imager writes and verifies images. It does not back up a card. Use a tool that reads a whole card into an image file on your administration computer, such as `dd` on Linux or macOS, or the **Read** function of Win32 Disk Imager on Windows, and follow that tool's own documentation. `dd` writes to whichever device you name, so a mistyped device can erase the wrong disk. Back up the card while the Pi is shut down, then test restoration onto a spare. We have not tested this backup procedure yet.

## 3. Flash Lite with Raspberry Pi Imager

Perform this step on the administration computer, following [Raspberry Pi's installation documentation](https://www.raspberrypi.com/documentation/computers/getting-started.html#install).

### Prepare an SSH key first

SSH (Secure Shell) gives you a remote terminal on the Pi. Instead of typing a password, you log in with a *key pair*: a private key that stays on the administration computer, and a matching public key that you give to the Pi.

Skip key creation if you already have a suitable key. This example uses a macOS or Linux terminal with OpenSSH. On Windows, follow the [Windows OpenSSH user-key generation instructions](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement#user-key-generation), then return to Imager below. Do not configure a Windows SSH server for this guide.

Before running the command, choose a passphrase you can store securely. If either `~/.ssh/kixetpi_ed25519` or its `.pub` file exists, use a different filename or the existing key. **Do not overwrite an existing key.** You could permanently lose access to systems that use it.

```sh title="Administration computer (macOS/Linux): create a key if needed"
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/kixetpi_ed25519
```

`ssh-keygen` asks for the passphrase, which protects the private key file. The `.pub` file is the public key for Imager. The file without `.pub` is private and stays on the administration computer. If you lose the private key or passphrase, create a new key. You will need another way to access the Pi, such as the console, to authorize that key.

**Reference:** [Raspberry Pi SSH keys](https://www.raspberrypi.com/documentation/computers/remote-access.html#configure-ssh-without-a-password) and [OpenSSH key generation and fingerprints](https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html).

### Select and write the image

**Writing the image erases the selected storage.** You cannot recover its old contents without a backup. Keep Imager's **Exclude system drives** option enabled and check the device and capacity before confirming.

1. Select the actual Pi model, then the compatible Raspberry Pi OS Lite edition. Do not select the desktop, DietPi, or Kicksecure image.
2. Select the intended removable storage. Imaging erases it. Confirm the device and capacity before writing.
3. Set a unique hostname and create your own username. This guide does not assume a default `pi` user or password.
4. Set a strong local account password for console and sudo recovery. Leave **Enable passwordless sudo** unchecked; stage 3 relies on sudo asking for this password. If you supply only an SSH key without a password, Imager locks the account password and you lose password-based console recovery.
5. In the localisation step, choose the capital city nearest to you. Imager uses it to set the time zone, keyboard layout, and Wi-Fi regulatory domain, so pick one in the country where the Pi operates.
6. For a headless Pi, enable SSH and select public-key authentication. Imager pre-fills only `~/.ssh/id_rsa.pub`; browse to or paste `~/.ssh/kixetpi_ed25519.pub` (or your existing public key) instead. Provide only the public key. Keep the private key on the administration computer.
7. Configure Wi-Fi if needed, or use Ethernet for the first boot. Check your model's supported Wi-Fi bands.
8. Write the image, allow verification to complete, and eject the card safely.

Use Imager's current customization interface rather than older tutorials that copy `wpa_supplicant.conf` into the boot partition. Current Trixie images apply these settings at first boot with cloud-init, a standard first-boot setup tool, reading the `user-data`, `network-config`, and `meta-data` files Imager writes to the boot partition. Legacy Bookworm images use a different first-run script, so instructions for one do not apply to the other.

## 4. Boot and prove access

Insert the card and power on the Pi. Allow first-boot setup to finish. Find its address in your router's client list or at the local console. A hostname such as `kixetpi.local` may work when your network supports multicast DNS (mDNS, which lets devices announce `.local` names without a DNS server), but it is not guaranteed.

### Verify the Pi's identity

At the Pi's local console, record its Ed25519 host-key fingerprint before connecting remotely:

```sh title="Pi local console: show the server host-key fingerprint"
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

A host-key fingerprint identifies the SSH server, not your login key. This command only reads the server's public key.

Replace `YOUR_USER` and `YOUR_PI` with your account and the Pi's hostname or IP address. If you used an existing key, substitute its actual path. Compare the displayed fingerprint with the console result **before accepting it**. If SSH displays a different key type, inspect that host public key at the console instead.

Do not bypass a changed-host-key warning. Re-imaging changes host keys, but so can connecting to the wrong device or interception. Verify the new fingerprint before removing an old known-hosts entry.

```sh title="Administration computer: connect with your key"
ssh -S none -i ~/.ssh/kixetpi_ed25519 YOUR_USER@YOUR_PI
```

`-i` selects the login key. `-S none` makes SSH open a fresh connection instead of reusing one already open to the same Pi (connection sharing), so the login is genuinely tested.

**Reference:** [OpenSSH connection and host-key checks](https://manpages.debian.org/trixie/openssh-client/ssh.1.en.html) and [fingerprint display with `ssh-keygen -l`](https://manpages.debian.org/trixie/openssh-client/ssh-keygen.1.en.html).

### Check the first login

SSH can accept your login before first-boot setup has finished, so settings such as the time zone may still be wrong. In the SSH session, wait for setup to end:

```sh title="Pi: wait for first-boot setup to finish"
cloud-init status --wait
```

Expect `status: done`. On the images tested in a virtual machine, a healthy setup also returned exit status 2, and `cloud-init status --long` reported `degraded done` with one warning, `Could not find module named cc_netplan_nm_patch`. That warning alone is not a failure. Investigate `status: error` or any other message.

Then check the account, network, clock, and administrator access:

```sh title="Pi: check the first login"
whoami
hostnamectl
ip -br address
ip route
timedatectl status
sudo -k
sudo -v
```

What to expect:

- `whoami` prints the username you created in Imager.
- `hostnamectl` shows your chosen hostname as the *Static hostname*.
- `ip -br address` lists network interfaces. Your Ethernet (usually `eth0`) or Wi-Fi (usually `wlan0`) interface should be `UP` with an address on your network. `lo` is the loopback interface, which only the Pi itself uses.
- `ip route` includes a line starting `default via` followed by your router's address.
- `timedatectl status` shows `System clock synchronized: yes` and your time zone. Synchronization can take a minute after boot.
- `sudo -k` forgets any earlier sudo login, so `sudo -v` must ask for your account password. It prints nothing on success. Raspberry Pi OS shares one sudo login across all your sessions (`timestamp_type=global`), so without `sudo -k` a recent login at the console can hide a password problem.

If your hostname, user, key, or Wi-Fi settings did not apply, run `cloud-init status --long` at the console and compare it with `/boot/firmware/user-data`; do not hand-edit the first-boot files on a running system. Correct a wrong clock, missing network route, or failed sudo access before continuing. Keep time synchronization enabled because package verification, secure (TLS) web connections, and log timestamps depend on a correct clock. If SSH fails, use the console to check the username, address, and `systemctl status ssh`; do not weaken authentication to guess at a fix.

### Protect the first-boot files

The `user-data` file on the boot partition contains the hash of your account password, and `network-config` contains any Wi-Fi credentials you gave Imager. Every local account and service can read both files, and so can anyone who holds the card. A hash can be attacked offline, which is one more reason to choose a strong password.

Only after key login, console login, and sudo all work, you can delete the password line. This is the one first-boot edit in this guide:

```sh title="Pi: optionally remove the password hash from the boot partition"
sudo sed -i '/^ *passwd:/d' /boot/firmware/user-data
grep -nE '^ *passwd:' /boot/firmware/user-data
```

The second command should print nothing. Your password keeps working because Linux stores its own copy, readable only by root. In the [virtual-machine trial](/kixetpi/reference/pi-os-vm-trial/), console login, SSH, and sudo still worked after this edit and a reboot. Leave the other lines and `meta-data` alone: changing the `instance-id` can make first-boot setup run again. Removing Wi-Fi credentials from `network-config` has not been tested, so this guide does not suggest it.

## 5. Confirm the release and update normally

Record the actual installation, including the difference between kernel and userspace architecture:

```sh title="Pi: identify the installed base"
cat /etc/os-release
cat /proc/device-tree/model
uname -m
uname -r
dpkg --print-architecture
getconf LONG_BIT
apt-cache policy
```

For the proposed 64-bit path, expect `arm64` from `dpkg`, `64` from `getconf`, and `aarch64` from `uname -m`.

Remember that userspace architecture can differ from the kernel's. A 32-bit installation commonly reports `armhf` from `dpkg`.

If the release is not Trixie, stop and reconcile version-specific instructions before making changes.

**Reference:** [Raspberry Pi OS editions and architecture](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/rpi-os-introduction.adoc) and [model identification](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#check-raspberry-pi-model-and-cpu-across-distributions).

Review the image's files in `/etc/apt/sources.list.d/` and any `/etc/apt/sources.list`. Current Raspberry Pi documentation describes `debian.sources` for 64-bit or `raspbian.sources` for 32-bit, plus `raspi.sources`. Older images may use `.list` files. Record what is present; do not rename files or rewrite origins to match an example.

### Refresh and review

Refresh the package list before reviewing the upgrade:

```sh title="Pi: refresh package metadata"
sudo apt update
```

This refreshes package metadata; it does not upgrade installed packages. If APT reports that it could not get a lock, the system's own daily APT job is probably running, which is common shortly after boot. Wait for it to finish and try again; do not delete lock files. Resolve any signature, repository, clock, or network errors before continuing. Do not disable signature checks or change distributions to work around an error.

```sh title="Pi: review the upgrade before applying it"
apt list --upgradable
sudo apt-get -s dist-upgrade
```

The `-s` option simulates the upgrade without changing packages. APT calls this operation `dist-upgrade` in `apt-get` and `full-upgrade` in `apt`; neither command changes the configured OS release. Review removals as well as new packages.

**Reference:** [Raspberry Pi updates](https://www.raspberrypi.com/documentation/computers/os.html#update-software), [APT listing](https://manpages.debian.org/trixie/apt/apt.8.en.html), and [APT simulation](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

### Apply and reboot

Stop if the plan unexpectedly removes boot, networking, or remote-access components. Check that available disk space meets APT's estimate.

Updates have no general undo command. Preserve needed data and a known-good card or full-card backup before applying them. On a fresh test card, recovery may mean re-imaging and repeating setup.

```sh title="Pi: apply the reviewed update"
sudo apt full-upgrade
```

Wait for successful completion. Save other work before rebooting, which disconnects SSH. Do not reboot while APT is still running:

```sh title="Pi: reboot after a successful update"
sudo reboot
```

Reconnect, confirm `uname -r`, and check `systemctl --failed`. Raspberry Pi's APT updates include its kernel and stable firmware. Do not use `rpi-update` as a routine updater. For a major OS release change, [Raspberry Pi recommends a clean install](https://www.raspberrypi.com/documentation/computers/os.html#upgrade): use a fresh image and restore your data rather than editing release names in repository files.

**Reference:** [Raspberry Pi update procedure](https://www.raspberrypi.com/documentation/computers/os.html#update-software) and [command-line shutdown and reboot](https://www.raspberrypi.com/documentation/computers/getting-started.html#cmd-shutdown).

## 6. Record an unchanged baseline

Before any DietPi-inspired changes, collect the following output and keep a copy with your [walkthrough record](/kixetpi/reference/walkthrough-record/) outside the card:

### Resources and boot

```sh title="Pi: capture resource use and boot status"
free -h
swapon --show
df -h / /boot/firmware
systemd-analyze
systemctl --failed
```

The current image normally mounts boot files at `/boot/firmware`. If that path is absent, record the actual mount layout and investigate the image version rather than creating the directory. A missing swap device is an observation, not a command to add one immediately. If `systemd-analyze` reports `Bootup is not yet finished`, wait a minute and repeat it.

### Services, logs, and packages

```sh title="Pi: capture the service and package inventory"
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service --state=enabled
systemctl list-timers --all
sudo ss -lntup
sudo journalctl --disk-usage
sudo journalctl -b -p warning --no-pager
apt-mark showmanual
dpkg-query -W -f='${binary:Package}\t${Version}\n'
```

The stock journal is kept in RAM, so `journalctl` shows only the current boot; [stage 2](/kixetpi/guides/dietpi/#4-decide-whether-logs-survive-a-reboot) covers keeping logs across reboots. Lite includes some services you may not expect, such as Avahi for `.local` names, Bluetooth support, and `rpi-connect-lite` for Raspberry Pi Connect. Record them as found; stage 2 decides whether your workload needs them. Some warnings are normal for unused hardware. Record explanations instead of requiring an empty journal.

In the `ss` port list, identify every listening service and who can reach it. The *Local Address* column shows where each one listens: `127.0.0.1` or `[::1]` is loopback, which accepts connections only from the Pi itself; `0.0.0.0`, `[::]`, `*`, or a network address means other devices can try to connect.

**Reference:** [`dpkg-query` output formats](https://manpages.debian.org/trixie/dpkg/dpkg-query.1.en.html). These are inspection commands, not cleanup commands.

Run the workload you intend to keep, and note its memory use and responsiveness. If you do not have an application yet, record that this is only an idle baseline. Do not compare an idle measurement with a later loaded system.

## Checkpoint and troubleshooting

Before the next stage, confirm all of the following:

- The Pi boots and accepts a new SSH key login after a reboot.
- The normal account has working sudo and local-console access.
- APT updates complete without repository or signature errors.
- Networking, DNS, and time synchronization work.
- The baseline identifies the image, architecture, running services, and listening ports.
- You have a known-good card or a full-card backup whose restore you have checked.

| Symptom | What to check first |
| --- | --- |
| No boot or repeated resets. | Power supply, card integrity, model/image compatibility, and console messages. Do not start removing services. |
| `.local` cannot be resolved. | Use the router's recorded IP address, then investigate multicast DNS support. |
| SSH refuses the key. | Username, selected public key, private key path, and `sudo journalctl -u ssh -b` from the console. |
| Hostname, user, or Wi-Fi settings from Imager are missing. | `cloud-init status --long` at the console and the image type (Trixie, not Legacy). Re-image rather than editing first-boot files by hand. |
| Package downloads fail. | Clock, route, DNS, free space, and the original image's repository configuration. |
| Unexpected release or architecture. | Re-image with the intended compatible Lite image. Do not convert the running userspace in place. |
| An upgrade no longer boots. | Boot the known-good card and preserve logs or data from the failed card before re-imaging. |

Keep the known-good card or a restore-tested full-card backup after these checks. This is a good moment to add optional [local save points](/kixetpi/guides/save-points/), which let you return to this working state without re-flashing. Then continue on the separate test card to [DietPi-inspired reduction](/kixetpi/guides/dietpi/).

## Sources and review status

Content and primary installation/update sources reviewed on 22 November 2026, against the 6 October 2026 Lite image, Raspberry Pi Imager 2.0.12, and the Raspberry Pi documentation source as of 18 November 2026 (previously reviewed on 28 September 2026). On 24 December 2026 this stage's Pi-side commands were run on the 24 December 2026 Lite image in a [virtual machine](/kixetpi/reference/pi-os-vm-trial/); the first-boot wait, sudo, and password-hash notes come from that trial. The published raspberrypi.com pages refuse some automated clients; their AsciiDoc sources were checked instead. Upstream documents the individual operations; the combined KixetPi walkthrough remains untested. Installed manual pages describe the diagnostic commands for your actual package versions; Debian's [manual index](https://manpages.debian.org/trixie/index.html) is an online alternative.

- [Official Raspberry Pi OS images](https://www.raspberrypi.com/software/operating-systems/).
- [Raspberry Pi installation and first boot](https://www.raspberrypi.com/documentation/computers/getting-started.html).
- [Raspberry Pi OS documentation and updates](https://www.raspberrypi.com/documentation/computers/os.html).
- [Raspberry Pi SSH and public-key access](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh).
- [Upstream Imager instructions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/install.adoc) and [SSH instructions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/ssh.adoc) are readable alternatives if the documentation site is unavailable.
- [Raspberry Pi model identification](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#check-raspberry-pi-model-and-cpu-across-distributions) and [upgrade guidance](https://www.raspberrypi.com/documentation/computers/os.html#upgrade).
- [Lite image release notes](https://downloads.raspberrypi.com/raspios_lite_arm64/release_notes.txt) and the [Imager source](https://github.com/raspberrypi/rpi-imager) for its customization options.
- [Upstream OS introduction source](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/rpi-os-introduction.adoc), [package source definitions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/software-sources.adoc), and [update instructions](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/os/updating.adoc).
