<p align="center">
  <img src="docs/img/ra1nbox-illustration.png" alt="Ra1nbox" width="220">
</p>

# Ra1nbox

**Jailbreak an iPhone or iPad without a computer, using a tiny box with a screen and three buttons.**

> [!IMPORTANT]
> **Ra1nbox is end-of-life (December 2026).** This repository is archived and no longer maintained.
> No support, no updates, no new releases. The code is published as-is, so anyone can learn from it, build it or fork it.
> The update server (`updates.ra1nbox.com`) is offline, and ra1nbox.com now redirects here.
>
> Looking for iOS 15+ support? Use **[palera1nbox](https://palera1nbox.s00r1.com/)**, a palera1n-based
> successor that runs on the same hardware.

![How Ra1nbox works](docs/img/howto.png)

## What is Ra1nbox?

Ra1nbox is a [checkra1n](https://checkra.in/) jailbreak box built from a FriendlyARM NanoPi NEO (or NEO2) with a NanoHat OLED
display and three buttons. Plug in your iOS device, follow the instructions on the screen, and Ra1nbox runs checkra1n for
you. It can also walk you from normal mode, through recovery mode, into DFU mode.

- Launched on 21 February 2020 on [r/jailbreak](https://www.reddit.com/r/jailbreak/comments/f79ou7/release_ra1nbox_jailbreak_without_a_pc_using_a/)
- Video tutorial: <https://www.youtube.com/watch?v=TUxA95flghs>
- Last official release: **2.3.1** (10 May 2021, checkra1n 0.12.3)
- **2.3.2** (this repository, December 2026) is the open-source end-of-life release. It is identical to 2.3.1, except that
  *Check for updates* now shows an end-of-life notice instead of contacting the (now offline) update server. The
  separate 32-bit (NEO) and 64-bit (NEO2) builds are merged into one file.

### Supported devices

Everything [checkra1n](https://checkra.in/) supports: A7 to A11 devices (iPhone 5s up to iPhone X) on iOS 12.0 to 14.8.1.
On A11 devices running iOS 14, the passcode must be disabled. iOS 15 and later are **not** supported. For those, see
[palera1nbox](https://palera1nbox.s00r1.com/).

## Hardware (about €55)

The easiest option is a FriendlyARM "NanoPi NEO/NEO2 starter kit" (AliExpress). It includes everything:

| Part | Notes |
|---|---|
| NanoPi **NEO2** (64-bit, Allwinner H5) or NanoPi **NEO** (32-bit, Allwinner H3) | 256 MB to 1 GB RAM, no noticeable difference. The NEO2 "Black" works too |
| FriendlyARM **NanoHat OLED** | 128×64 OLED with 3 buttons (F1, F2, F3) |
| NanoPi metal case + heatsink + foot pads, thermal pads | |
| Micro SD card, 16 GB or more, class 10 | |
| Micro-USB cable (power) + Lightning/USB cable to the iOS device | Cable quality matters: try another cable if the jailbreak loops |

Not sure which board you have? Look for "H5" (NEO2) or "H3" (NEO) on the CPU, or run `uname -m`:
`aarch64` means NEO2, `armv7l` means NEO.

## Installation (DIY)

These instructions are the original ones from ra1nbox.com, updated to use this repository. They were written for
**Armbian Buster** (Debian 10, Python 3.7). Newer OS versions are untested (see [Known limitations](#known-limitations)).

1. **Download Armbian Buster** for the [NanoPi NEO](https://www.armbian.com/nanopi-neo/) or the
   [NanoPi NEO2](https://www.armbian.com/nanopi-neo-2/) ("Archived versions" at the bottom of the page). Flash it to the SD card
   with [balenaEtcher](https://etcher.balena.io/).
2. **Boot and connect over SSH** (ethernet; find the IP address in your router). On first login, Armbian asks you to set a root
   password and create a user. Name that user **`ra1nbox`**. You can leave all other questions blank or at their defaults.
3. **Update and install packages**
   ```sh
   sudo apt-get update && sudo apt-get upgrade
   sudo apt-get install i2c-tools git python3-dev python3-pil python3-smbus python3-pip python3-serial \
        usbmuxd libimobiledevice-utils libusb-1.0-0 libplist3 libusbmuxd-tools
   sudo pip3 install --upgrade setuptools
   sudo pip3 install sh wheel psutil
   ```
4. **Enable I²C**: `sudo armbian-config` → System → Hardware → enable `i2c0` → save and reboot.
   (Alternative: add `i2c0` to the `overlays=` line in `/boot/armbianEnv.txt`.) Then check that `sudo i2cdetect -l` lists `i2c-0`.
5. **Get the Ra1nbox software**
   ```sh
   sudo git clone https://github.com/FedeltaMedia/ra1nbox /home/ra1nbox/ra1nbox
   sudo usermod -a -G root ra1nbox
   ```
6. **Download checkra1n 0.12.4** (Linux CLI) from <https://checkra.in/releases/0.12.4-beta> into the same folder. checkra1n is
   not included here, because it is closed-source software by the checkra1n team.
   ```sh
   cd /home/ra1nbox/ra1nbox
   # NanoPi NEO2 (aarch64):
   sudo wget -O checkra1n https://assets.checkra.in/downloads/linux/cli/arm64/43019a573ab1c866fe88edb1f2dd5bb38b0caf135533ee0d6e3ed720256b89d0/checkra1n
   # NanoPi NEO (armv7l):
   sudo wget -O checkra1n https://assets.checkra.in/downloads/linux/cli/arm/ff05dfb32834c03b88346509aec5ca9916db98de3019adf4201a2a6efe31e9f5/checkra1n
   sudo chmod 755 checkra1n
   ```
7. **irecovery** (only needed for the normal → recovery → DFU helper; manual DFU always works). Ra1nbox calls `./irecovery` in
   its own folder. On Debian Bullseye and later: `sudo apt-get install irecovery`. On Buster, build
   [libirecovery](https://github.com/libimobiledevice/libirecovery) from source. Then:
   ```sh
   sudo ln -s "$(command -v irecovery)" /home/ra1nbox/ra1nbox/irecovery
   ```
8. **Autostart**
   ```sh
   sudo install -m 755 /home/ra1nbox/ra1nbox/oled-start /usr/local/bin/oled-start
   sudo sed -i -e '$i \/usr/local/bin/oled-start\n' /etc/rc.local
   sudo reboot
   ```
   `oled-start` copies the right `NanoHatOLED` binary for your board (from `bin/arm64` or `bin/armhf`) next to `ra1nbox.py`
   and starts it. The first boot can take 1 to 2 minutes.

## Using Ra1nbox

The home screen says *Make it ra1n: Connect device*. Connect the iOS device:

- **Normal mode**: press **START** (F3). Ra1nbox puts the device in recovery mode (this needs libimobiledevice).
- **Recovery mode**: press **DFU** (F3) and follow the DFU button sequence on the device while the counter runs.
- **DFU mode**: checkra1n starts automatically and shows its progress on the screen.

**Options** (F2 on the home screen):

| Option | Meaning |
|---|---|
| Verbose mode | Boot the device with verbose logging (`checkra1n -V`). iPhone X needs this |
| Safe mode | Jailbroken, but tweaks are not loaded (`checkra1n -s`) |
| Auto shutdown | Shut Ra1nbox down after a jailbreak. Turn it off to jailbreak several devices in a row |
| System info | Ra1nbox and checkra1n version, architecture, temperature, IP address |
| Check for updates | Shows the end-of-life notice (2.3.2) |

**Force quit**: if checkra1n hangs, unplug the device and press **F3 three times**. Ra1nbox reboots.
**Always use the Exit/shutdown menu** before you pull the power. Pulling the power while it is running can corrupt the SD card.

## Troubleshooting

- **Black screen after installing or updating**: make sure the `ra1nbox` user is in the `root` group
  (`sudo usermod -a -G root ra1nbox`) and that `/usr/local/bin/oled-start` matches the one in this repo.
- **"Checkra1n rights error!" in System info**: the `checkra1n` file is missing or not executable:
  `sudo chmod 755 /home/ra1nbox/ra1nbox/checkra1n`.
- **The screen works, but the buttons do nothing**: the included `NanoHatOLED` binaries find the Python process by the name
  `python3.7`, which is the Python version on Armbian Buster. On another Python version, rebuild NanoHatOLED (see below).
- **The jailbreak loops or the device reboots to normal mode**: try a different cable.
- **No IP address, and both ethernet LEDs stay lit**: you flashed the NEO2 image on a NEO (or the other way around).
- **Black screen or only the logo after a power loss**: the SD card is probably corrupted. Run `git -C /home/ra1nbox/ra1nbox checkout .`
  over SSH, or reinstall from step 1.

## Repository contents

| Path | What |
|---|---|
| `ra1nbox.py` | The Ra1nbox application: OLED UI, device detection, recovery/DFU helper, checkra1n wrapper |
| `bakebit_128_64_oled.py` | FriendlyARM BakeBit OLED driver (MIT) |
| `bin/arm64/NanoHatOLED`, `bin/armhf/NanoHatOLED` | Button daemon for the NEO2 and the NEO. A modified build of FriendlyARM's [NanoHatOLED](https://github.com/friendlyarm/NanoHatOLED) that starts `ra1nbox.py` and sends it the button presses (F1/F2/F3 as SIGUSR1/SIGUSR2/SIGALRM) |
| `oled-start` | Boot script, started from `/etc/rc.local` |
| `logo.ppm`, `DejaVuSansMono.ttf` | Boot logo and font |
| `settings.conf`, `version.conf` | Default options and the version number |

### Rebuilding NanoHatOLED

The Ra1nbox build is upstream NanoHatOLED with three changes, made in `Source/daemonize.h` and `Source/main.c`:

```sh
git clone https://github.com/friendlyarm/NanoHatOLED && cd NanoHatOLED
PY=$(basename "$(readlink -f "$(command -v python3)")")                 # e.g. python3.7
sed -i "s/^#define PYTHON3_INTERP.*/#define PYTHON3_INTERP  \"$PY\"/"     Source/daemonize.h
sed -i 's/^#define PYTHON3_SCRIPT.*/#define PYTHON3_SCRIPT  "ra1nbox.py"/' Source/daemonize.h
sed -i 's#cd %s/BakeBit/Software/Python && python3#cd %s \&\& python3#'     Source/main.c
gcc Source/daemonize.c Source/main.c -lrt -lpthread -o NanoHatOLED
sudo cp NanoHatOLED /home/ra1nbox/ra1nbox/NanoHatOLED
```
(Untested recipe, reconstructed from the original binary.)

## Known limitations

Ra1nbox is provided as-is and is not updated for newer systems:

- It uses `distutils` (removed in Python 3.12) and Pillow's `ImageDraw.textsize` (removed in Pillow 10). Use the Python
  and Pillow versions that ship with Armbian Buster or Bullseye.
- checkra1n itself has not been updated since 0.12.4 (2021).
- iPhone X needs Verbose mode. After a jailbreak, checkra1n may print harmless `usbmux` warnings.

## Version history

| Version | Date | Changes |
|---|---|---|
| 2.3.2 | Dec 2026 | Open-source end-of-life release: MIT license, update check replaced by an EOL notice, one `ra1nbox.py` for NEO and NEO2 |
| 2.3.1 | 10 May 2021 | Fixed broken recovery mode (NEO2) |
| 2.3 | 1 May 2021 | iOS 14.5 support (checkra1n 0.12.3) |
| 2.2.2 | 10 Nov 2020 | Recovery mode bugfix (NEO2) |
| 2.2 | 9 Nov 2020 | iOS 14.1/14.2 (checkra1n 0.12.0), auto-reboot after force quit, architecture in System info, fix for booting without settings |
| 2.1 | 22 Sep 2020 | iOS 13.7 and partial iOS 14 (checkra1n 0.11.0) |
| 2.0 | 12 Jul 2020 | **Recovery mode** (normal → recovery → DFU), stability and resource improvements, thanks to [@MiscMisty](https://x.com/miscmisty) |
| 1.3 | 24 May 2020 | checkra1n 0.10.2 (iOS 13.5) |
| 1.2 | 9 Apr 2020 | checkra1n 0.10.1 (iOS 13.4/13.4.1), better error reporting in System info |
| 1.1 | 4 Mar 2020 | Force quit (F3 three times) |
| 1.0 | 21 Feb 2020 | Initial release (checkra1n 0.9.8) |

## Thank you

- **[@MiscMisty](https://x.com/miscmisty)** for the big 2.0 update that added recovery mode, and for the many code improvements.
- The **[checkra1n](https://checkra.in/) team** for checkra1n, which made all of this possible.
- **FriendlyARM** for the NanoPi, the NanoHat OLED and the BakeBit/NanoHatOLED code.
- **[palera1nbox](https://palera1nbox.s00r1.com/)**, which carries the idea on with palera1n.
- Everyone on [r/jailbreak](https://www.reddit.com/r/jailbreak/) who built, bought, tested or helped others with a Ra1nbox.

## License

Ra1nbox (`ra1nbox.py`, `oled-start`, logo and documentation) is released under the [MIT License](LICENSE),
© 2020-2026 Fedelta Media. Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**License history:** releases 1.0 to 2.3.1 (2020-2021) were distributed as closed freeware for personal use only
("do not redistribute and/or sell without written consent"). **Since 1 December 2026, Ra1nbox is open source under the
MIT License.** This applies to the code in this repository, which is the same code as 2.3.1 apart from the 2.3.2 changes
listed above.

Ra1nbox is not affiliated with Apple Inc. or the checkra1n team. Jailbreaking is at your own risk.
