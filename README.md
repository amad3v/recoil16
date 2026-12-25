# recoil16

Linux kernel drivers for the **PCSpecialist Recoil 16 AMD**, a rebadged
**TUXEDO Stellaris 16 Gen7 AMD** (Uniwill `X6FR5` platform).

| Feature                                                                    | Module                                         | Interface                                                   |
| -------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------- |
| Keyboard backlight (monochrome white, colour-corrected)                    | `ite8291-mono`                                 | `/sys/class/leds/ite8291:white:kbd_backlight`               |
| RGB lightbar                                                               | `ite8233-lightbar`                             | `/sys/class/leds/rgb:lightbar`                              |
| Fn+F6 / Fn+F7 backlight keys with desktop OSD                              | `uniwill-laptop`                               | `KEY_KBDILLUMDOWN` / `KEY_KBDILLUMUP`                       |
| Sc key (next to F12): rotate the screen 180°                               | `uniwill-laptop` + `recoil16ctl screen rotate` | `KEY_ROTATE_DISPLAY`                                        |
| Copilot key back to Right Ctrl                                             | `copilot-rctrl`                                | built-in keyboard (no virtual device)                       |
| Power modes (office / balance / turbo) with mode button and desktop slider | `uniwill-laptop`                               | `/sys/firmware/acpi/platform_profile`                       |
| Battery charge modes (full / ~93% / ~90%), true battery health            | `uniwill-laptop`                               | `/sys/class/power_supply/BAT0/charge_types`                 |
| Fn lock, Super key lock, fan/temperature sensors, NVIDIA cTGP              | `uniwill-laptop`                               | `/sys/bus/platform/devices/INOU0000:00/`                    |

All of it can be controlled with **`recoil16ctl`** (see [below](#recoil16ctl)).

> [!WARNING]
> **Use at your own risk.** Everything in this README was thoroughly tested,
> physically, on a PCSpecialist Recoil 16 AMD (see
> [Tested on](#tested-on)). Nothing was tested on other models, including the
> TUXEDO Stellaris 16 Gen7 it is based on. These drivers talk to the laptop's
> embedded controller and change how the battery charges. The author takes no
> responsibility for any damage to your laptop, its battery or your data. The
> software comes with no warranty (GPL-2.0, sections 11 and 12).

## Why this is needed

Mainline Linux ships `uniwill-laptop`, and since 7.4 it recognises the Recoil 16
(DMI `PCSpecialist` / `X6FR57TY`) and its Sc key. It still has no power modes
and doesn't report the battery's real health on this laptop. Before 7.4 it only
matches the TUXEDO Stellaris 16 Gen7 (`TUXEDO` / `X6FR5xxY`), so nothing loads.
TUXEDO's own `tuxedo-drivers` matches on the TUXEDO strings too.

The keyboard uses an ITE 8291 (rev 0.03) per-key RGB controller
(`048d:600b`). Without a driver it's bound to `hid-generic` and nothing on the
desktop can control it.

## How it works

- **`uniwill-laptop-pcs/`**: the mainline
  `drivers/platform/x86/uniwill` driver (v7.4) with three changes, all in
  [`patches/`](uniwill-laptop-pcs/patches) as an upstream-style series:
  1. `platform_profile` support for the firmware power modes, including the
     mode button (**experimental**: not upstream, see [Power modes](#power-modes));
  2. the battery's learned capacity and cycle count from the EC
     (`state_of_health`, `battery_cycle_count`, `battery_full_capacity`);
  3. a small fallback so the 7.4 code also builds on 7.2 and 7.3.

  The Recoil 16's DMI entry and the Sc key (WMI event `0xd0` →
  `KEY_ROTATE_DISPLAY`) were patches here too; they are upstream since 7.4.

  As with any DKMS module that shares a name with an in-tree one, DKMS moves
  the stock `uniwill-laptop.ko` to `/var/lib/dkms/recoil16/original_module/`
  while installed and puts it back on uninstall. Expect `pacman -Qkk linux`
  to report it missing.
- **`ite8291-mono/`**: a small HID driver based on
  [hid-ite8291r3](https://github.com/pobrn/hid-ite8291r3):
  - It switches the controller to static mode and paints every key with a
    single white, using the colour correction from
    [tuxedo-drivers](https://gitlab.com/tuxedocomputers/development/packages/tuxedo-drivers)
    (R 170, G 255, B 125) so the keys look white instead of pink.
  - It registers one LED named `*::kbd_backlight` with a fixed name, so
    UPower, KDE, GNOME and `systemd-backlight` all find it and restore it.
  - It re-applies the colour after suspend and after a USB reset.

- **`copilot-rctrl/`**: an i8042 filter that turns the Copilot key into
  Right Ctrl. See [Copilot key](#copilot-key).
- **`ite8233-lightbar/`**: a HID driver for the ITE 8233 lightbar controller
  (`048d:7001`), using the static-colour command from tuxedo-drivers'
  `ite_8291_lb`. It registers a multicolor LED named `rgb:lightbar` (the name
  tuxedo-drivers uses).

The Fn keys produce Uniwill WMI events (`0xb1` / `0xb2`). `uniwill-laptop`
translates them into standard backlight keys. The desktop (through UPower)
then changes the LED brightness and shows its own on-screen indicator. No
desktop-specific code is involved.

## Requirements

- Kernel 7.2 or newer for everything. `uniwill-laptop` is the 7.4
  driver and needs 7.2 APIs. On older kernels (e.g. 6.18 LTS), DKMS builds only
  the keyboard backlight, lightbar and Copilot modules. The Fn keys, power
  profiles, charge modes and Sc key need `uniwill-laptop`.
- Kernel headers and `dkms` (Arch: `pacman -S linux-headers dkms`)

## Kernel updates

DKMS rebuilds the modules for every new kernel. Nothing in the modules or in
`recoil16ctl` is tied to a specific kernel release; the only version check is
the 7.2 minimum for `uniwill-laptop`:

| New kernel                             | Result                                                                                                                       |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 7.2.x, 7.3, 7.4, 8.x, …                | All four modules rebuilt; `recoil16ctl check` expects them all                                                               |
| Older than 7.2 (e.g. 6.19.x, 6.18 LTS) | Only the keyboard backlight, lightbar and Copilot modules; `check` reports the missing `uniwill-laptop` features as warnings |

`uniwill-laptop-pcs/` is a copy of the 7.4 driver. A later kernel that
changes an internal API can break its DKMS build. `recoil16ctl check` then
reports `dkms: … not installed for <kernel>`, and the stock kernel keeps
working until the copy is updated from that kernel's
`drivers/platform/x86/uniwill/`: from 7.4 on without the power modes and the
real battery health, before 7.4 without any `uniwill-laptop` feature. The
lasting fix is upstreaming the rest of [`patches/`](uniwill-laptop-pcs/patches).

## Install

All four modules are packaged as a single DKMS package, `recoil16`, which is
rebuilt automatically on kernel updates. See [docs/INSTALL.md](docs/INSTALL.md)
for the full runbook. The short version:

```sh
# Arch Linux (AUR): latest release, or recoil16-dkms-git for the latest commit
yay -S recoil16-dkms        # brings in recoil16ctl

# or, on any distribution with DKMS
cd recoil16 && sudo scripts/install.sh long-life   # charge mode: standard | long-life | trickle
```

Then reboot and run `recoil16ctl check`.

Upgrading from 1.3.0 or older: remove `recoil16-dkms` first (see
[INSTALL](docs/INSTALL.md)).

To try the modules for the current boot only, without installing anything:

```sh
sudo scripts/load-test.sh
```

## Battery charge modes

The EC has three charge modes. Instead of stopping at a percentage, each
one lowers the voltage the battery is charged to, which is what actually
slows battery wear. They're exposed as the standard `charge_types`
attribute:

| Mode        | `charge_types` | Charges to               | Share of a full charge |
| ----------- | -------------- | ------------------------ | ---------------------- |
| `standard`  | `Standard`     | 4.35 V per cell (17.4 V) | 100%                   |
| `long-life` | `Long_Life`    | 4.30 V per cell (17.2 V) | about 93%              |
| `trickle`   | `Trickle`      | 4.20 V per cell (16.8 V) | about 90%              |

Measured on the Recoil 16's 99 Wh battery (not the "~90% / ~80%" often quoted for
these modes). The lower voltage is what slows battery wear: `trickle` keeps the cells
0.15 V below full charge for about 10% less capacity.

```sh
cat /sys/class/power_supply/BAT0/charge_types
sudo recoil16ctl battery mode long-life         # now and at every boot
sudo recoil16ctl battery mode trickle --temp    # this boot only
```

The EC still reports **100% / Full** when a mode stops charging early: the
battery is "full" at the lower voltage. `current_now` drops to 0 when
charging stops. The EC forgets the mode when the driver releases control at
shutdown, so `recoil16ctl battery mode` also writes a udev rule that
re-applies it whenever the driver loads.

`recoil16ctl battery status` shows the battery's real health and cycle count. The
firmware reports the design capacity as "full" and 0 cycles to the OS until the
battery has done 50 cycles, so `charge_full` and `cycle_count` in sysfs (and
tools that read them) always show 100% and 0. The driver reads the learned
values from the embedded controller instead (`state_of_health`,
`battery_cycle_count`, `battery_full_capacity`).

### Why there's no percentage limit any more

1.0.0 used the EC's percentage limit (register `0x07B9`, `CGLM`). The driver's
maintainer warned that Uniwill treats it as a preview feature on models other
than Intel NUCs, and that it may permanently damage the battery. There is at
least one such report
([r/XMG_gg](https://www.reddit.com/r/XMG_gg/comments/ld9yyf/battery_limit_hidden_function_discovered_on/)).
1.1.0 removes it. The EC resets the register by itself at power-off, so there
is nothing to undo.

**Upgrading from 1.0.0:** the package removes the old limit rule. Choose a mode
with `sudo recoil16ctl battery mode long-life` (or `trickle`), and run
`recoil16ctl check`.

## Power modes

The firmware has three power modes, shown by the colour of the button next
to the power button. They're exposed as a standard platform profile, so
power-profiles-daemon, KDE's battery popup and GNOME's power menu control
them directly:

| Profile                   | Firmware mode | Button light | NVIDIA GPU power budget |
| ------------------------- | ------------- | ------------ | ----------------------- |
| `low-power` (power saver) | office        | green        | 55 W                    |
| `balanced`                | balance       | blue         | 55 W                    |
| `performance`             | turbo         | purple       | 105 W                   |

The mode button cycles `low-power → balanced → performance`, and the desktop
slider follows it. A mode set from the desktop takes effect in the embedded
controller straight away: it changes the light colour and the GPU power
limits itself.

This part is **experimental and not upstream**: the driver's maintainer wants
the fan control and platform profile support to get more work before it's
enabled in mainline, so it only exists in this package for now.

```sh
cat /sys/firmware/acpi/platform_profile
powerprofilesctl set performance
```

power-profiles-daemon restores the last profile chosen on the desktop at
login, so that profile takes priority over the one set in the BIOS.

How it works: the EC stores the mode in register `0x0751` (the ACPI tables
call bit 4 `TBME` and bit 7 `UFME`). The driver writes the same values the EC
uses itself. Once the OS has set a mode, the EC stops cycling on its own and
only reports the key press (WMI event `0xb0`). The driver then cycles the
profile itself.

## Keyboard backlight

```sh
L=/sys/class/leds/ite8291:white:kbd_backlight
cat $L/max_brightness             # 50
echo 30 | sudo tee $L/brightness
```

Fn+F6 / Fn+F7 only report key presses: the embedded controller doesn't change
this keyboard's light itself. **The driver handles them** (`key_step`, 10 by
default), so the keys work everywhere, including the login screen and text
consoles: the driver takes the two keys before any desktop sees them, steps the
brightness itself and reports it as a hardware change (`brightness_hw_changed`),
which UPower passes on to the desktop (tested: KDE Plasma shows its indicator
and moves the slider).

**Needs UPower 1.91.5 or newer.** UPower 1.91.4 stops watching
`brightness_hw_changed` at startup, so the desktop doesn't see the key changes
(no indicator, and the slider stays where it was, which can also make the
desktop restore a wrong brightness after idling). With an older UPower, set
`key_step=0`: the desktop then handles the keys itself (KDE's PowerDevil,
GNOME's settings daemon, …), in a session and on its lock screen only.

Writing `brightness` directly works too, but the desktop isn't told about it.

Module parameters (e.g. in `/etc/modprobe.d/ite8291-mono.conf`):

| Parameter                                | Default    | Description                                                              |
| ---------------------------------------- | ---------- | ------------------------------------------------------------------------ |
| `red_scale`, `green_scale`, `blue_scale` | auto (DMI) | White balance, 0-255 per channel                                         |
| `default_brightness`                     | 25         | Brightness at probe, before `systemd-backlight` restores the saved value |
| `key_step`                               | 10         | Brightness step for Fn+F6/F7, 0-50; 0 leaves the keys to the desktop     |

```
options ite8291-mono red_scale=160 blue_scale=120
options ite8291-mono key_step=0       # Fn+F6/F7 left to the desktop (see above)
```

## Lightbar

```sh
recoil16ctl lightbar                      # show state and the boot setting
sudo recoil16ctl lightbar blue            # colour; turns it on if it was off
sudo recoil16ctl lightbar ff8800 40       # colour (RRGGBB, #RRGGBB or "R G B") + brightness 0-100
sudo recoil16ctl lightbar 70              # brightness only
sudo recoil16ctl lightbar off             # off; "on" returns to the last brightness
recoil16ctl lightbar colours              # white red green blue cyan magenta purple yellow orange pink
```

Every change is saved to `/etc/modprobe.d/ite8233-lightbar.conf` and applied
at boot. Add `--temp` to change it for this boot only. Underneath, it writes
the standard LED files `/sys/class/leds/rgb:lightbar/{multi_intensity,brightness}`.

## recoil16ctl

The control tool lives in [amad3v/recoil16ctl](https://github.com/amad3v/recoil16ctl)
(AUR `recoil16ctl`); commands, usage examples and the hybrid-GPU power setup
are documented there.

## Keyboard keys

| Key           | Behaviour                                                | Handled by                                                    |
| ------------- | -------------------------------------------------------- | ------------------------------------------------------------- |
| Fn+F2         | Locks/unlocks the Super (Windows) key                    | EC; state in `INOU0000:00/super_key_enable`                   |
| Fn+F6 / Fn+F7 | Keyboard backlight down/up, with the desktop's indicator | `uniwill-laptop` → UPower                                     |
| Fn+Sc         | Camera on/off (the USB camera disappears from the bus)   | EC only, nothing reaches the OS                               |
| Sc            | Rotates the screen 180° (for the lay-flat hinge)         | `uniwill-laptop` (WMI `0xd0` → `KEY_ROTATE_DISPLAY`) + script |
| Mode button   | Cycles the power modes                                   | `uniwill-laptop`                                              |
| Copilot       | Right Ctrl                                               | `copilot-rctrl`                                               |

### Screen rotation (Sc)

`recoil16ctl screen rotate` toggles the built-in panel between normal and
inverted using `kscreen-doctor`, so it is KDE Plasma only. Run it as your
desktop user, not with sudo.

The `recoil16ctl` package installs a KDE default global shortcut for it
(`/usr/share/kglobalaccel/recoil16.desktop`, Sc = `Rotate Windows`), so Sc
works from the next login with no setup. It is listed as **Recoil 16 →
Rotate Screen 180°** in System Settings → Keyboard → Shortcuts, where it can
be changed or removed.

### Copilot key

The keyboard controller reports the Copilot key as a burst of three key
presses, Left Meta + Left Shift + F23 (`E0 5B 2A 6E`, about 3 ms apart), and
repeats the whole burst while the key is held. A remap in udev hwdb can't fix
that, because the fake Meta and Shift would still be held.

`copilot-rctrl` installs an i8042 filter, a hook on the raw bytes from the
built-in keyboard. It hides the fake modifiers and gives the keyboard driver
the real Right Ctrl codes (`E0 1D` / `E0 9D`). Key events still come from the
built-in keyboard, and no virtual input device is created, so key remapping
elsewhere (the Fn keys, UPower, the desktop) is unaffected.

- The Super key starts with the same `E0 5B` bytes, so a lone Super press is
  held back for at most 15 ms, until the next byte shows it's not a Copilot
  burst.
- The module loads only on the Recoil 16 (DMI match).
- Turn it off at runtime with
  `echo 0 | sudo tee /sys/module/copilot_rctrl/parameters/enabled`.
- The kernel allows only one i8042 filter at a time, so the module refuses to
  load if another driver already has one.

## Other controls

```sh
D=/sys/bus/platform/devices/INOU0000:00
cat $D/fn_lock $D/super_key_enable
echo 1 | sudo tee $D/ac_auto_boot          # boot when the charger is connected
echo 1 | sudo tee $D/usb_powershare_high   # USB ports stay powered while off or hibernating
sensors | grep -A5 uniwill
```

Don't turn on `ac_auto_boot` and `usb_powershare_high` together: the driver
doesn't support that. `recoil16ctl ac-auto-boot` and `recoil16ctl usb-powershare`
(1.6.0 or newer) refuse it.

`ac_auto_boot` stays set across a power-off. `usb_powershare_high` doesn't: the
firmware turns it off again, so set it before each shutdown that needs it.

## Uninstall

`sudo pacman -R recoil16-dkms recoil16ctl` (or the `-git` packages) for the Arch packages, or
`sudo scripts/uninstall.sh` (script install; remove `recoil16ctl` with its own
script), then reboot. Removing `recoil16ctl` removes the charge-mode boot rule,
and the EC is back to Standard after the reboot.

## Tested on

| Model                      | DMI board  | BIOS        | Kernel        |
| -------------------------- | ---------- | ----------- | ------------- |
| PCSpecialist Recoil 16 AMD | `X6FR57TY` | N.1.39PCS10 | 7.3.10-arch1-1 |

Other ITE 8291 rev 0.03 keyboards (`048d:6004/6006/600b/ce00`) should work
with `ite8291-mono` too. Unlisted boards get tuxedo-drivers' default white
balance.

## Credits

- `uniwill-laptop`: Armin Wolf and the mainline Linux contributors
- ITE 8291 protocol: Barnabás Pőcze,
  [hid-ite8291r3](https://github.com/pobrn/hid-ite8291r3)
- Colour correction and EC knowledge: TUXEDO Computers,
  [tuxedo-drivers](https://gitlab.com/tuxedocomputers/development/packages/tuxedo-drivers)

## Versioning

The drivers version independently in `dkms.conf`. Releases are tagged
`vX.Y.Z`, and the Arch package version is derived from the tag
(`1.0.0.r<commits since the tag>.g<hash>`). Changes per release are in
[CHANGELOG.md](CHANGELOG.md). `recoil16ctl` has its own versioning and
changelog since 1.4.0 (see [amad3v/recoil16ctl](https://github.com/amad3v/recoil16ctl)).

## License

GPL-2.0. `uniwill-laptop-pcs/` sources are GPL-2.0-or-later as in mainline.
See [LICENSE](LICENSE).
