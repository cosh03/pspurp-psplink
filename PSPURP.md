<p align="center"><a href="https://github.com/cosh03/pspurp"><img src="https://raw.githubusercontent.com/cosh03/pspurp/main/assets/brand/pspurp-logo-horizontal-2x.png" width="568" alt="PSPURP – PSP Ultimate Revival Project"></a></p>

# PSPURP – PSPLink fork

**PSPLink USB debugging for PSPURP.** A small fork of [PSPLink (psplinkusb)](https://github.com/pspdev/psplinkusb)
from the pspdev project, used by PSPURP to run and debug PSP homebrew over USB on a custom firmware PSP:
start EBOOTs from the PC, read their output, get crash addresses, and let the PSPURP app talk to the PSP
("Connect to PC") while the launcher or a game is running.

This file documents the `pspurp` branch of [cosh03/pspurp-psplink](https://github.com/cosh03/pspurp-psplink/tree/pspurp).
Everything else is upstream PSPLink: see [README.md](README.md), the
[pspdev debugging guide](https://pspdev.github.io/debugging.html) and the manual
([psplink_manual.pdf](psplink_manual.pdf), upstream's).

## Part of PSPURP

PSPURP (PSP Ultimate Revival Project) turns a custom-firmware PSP into a pocket player for indie and
homebrew game engines. The desktop app imports games (folders, zips, itch.io downloads), converts them
for the PSP and syncs them to the Memory Stick; on the PSP a cover launcher starts each game in the right
player and comes back when you quit. Website: **https://pspurp.quire-studio.com**

| Component | Repo |
|---|---|
| Desktop app (Windows/Linux) | [cosh03/pspurp](https://github.com/cosh03/pspurp) |
| PSP cover launcher | [cosh03/pspurp-launcher](https://github.com/cosh03/pspurp-launcher) |
| HOME-menu plugin (PRO/ARK) | [cosh03/pspurp-menu](https://github.com/cosh03/pspurp-menu) |
| RPG Maker 2000/2003 (EasyRPG Player fork) | [cosh03/pspurp-easyrpg, branch psp-pspurp](https://github.com/cosh03/pspurp-easyrpg/tree/psp-pspurp) |
| PICO-8 (FAKE-08 fork) | [cosh03/pspurp-pico8, branch psp](https://github.com/cosh03/pspurp-pico8/tree/psp) |
| TIC-80 | [cosh03/pspurp-tic80](https://github.com/cosh03/pspurp-tic80) |
| LÖVE (love2d) | [cosh03/pspurp-love](https://github.com/cosh03/pspurp-love) |
| Bitsy | [cosh03/pspurp-bitsy](https://github.com/cosh03/pspurp-bitsy) |
| Adventure Game Studio (AGS fork) | [cosh03/pspurp-ags, branch psp](https://github.com/cosh03/pspurp-ags/tree/psp) |
| GBA/GB/GBC/NES via RetroArch | [cosh03/pspurp-retro](https://github.com/cosh03/pspurp-retro) |
| PSPLink fork (USB debugging) | [cosh03/pspurp-psplink, branch pspurp](https://github.com/cosh03/pspurp-psplink/tree/pspurp) |
| Community backend | [cosh03/pspurp-community](https://github.com/cosh03/pspurp-community) |

Most people never build this repo: the PSPURP app ships a tested build and installs it on the Memory
Stick for you. Download the app from the [PSPURP releases](https://github.com/cosh03/pspurp/releases).

The PSPURP launcher and HOME-menu plugin load PSPLink's modules in developer mode; the PSPURP players
are tested on hardware through it.

## Status

Two small changes on top of upstream `master` (merge of pspdev PR #81), used daily with the PSPURP
launcher on a PSP Street E1000 with PRO CFW. Everything else behaves exactly like upstream.

## What this fork changes

- **`usbhostfs`: keep the async channels across a driver restart** (`usbhostfs/main.c`). The PSPURP
  "Connect to PC" link restarts the USB driver (for example around sleep/wake); before this the async
  channels (shell, stdout) were lost after a restart.
- **`psplink`: `argv[2] == "pspurp"` means "loaded by the PSPURP launcher/plugin"** (`psplink/main.c`):
  PSPLink then does not hook `sceKernelExitGame`, so the players' normal exit path (return to the
  launcher or to the XMB) still works while PSPLink is resident.

## Building

Needs the [pspdev](https://github.com/pspdev/pspdev) toolchain (PSPSDK) on a Linux build host, plus
libusb and readline development packages for the PC tools:

```sh
make all          # PSP modules (psplink, usbhostfs, ...) and the PC tools (usbhostfs_pc, pspsh)
```

Output is in `release/`. See upstream's [README.md](README.md) for details.

## Testing on hardware

1. Copy the PSP side from `release/` to the Memory Stick (or let the PSPURP launcher's developer mode
   load it).
2. On the PC run `usbhostfs_pc` (as a user with access to the PSP USB device; a udev rule helps), then
   `pspsh` in another terminal.
3. From `pspsh`, run an EBOOT or PRX on the PSP (`./EBOOT.PBP`), watch its output, and on a crash note the
   exception address; resolve it with `psp-addr2line -e <unstripped elf> <address>`.

## Based on / credits

- **[PSPLink / psplinkusb](https://github.com/pspdev/psplinkusb)** by TyRaNiD (James F), Julian T,
  Rasmus B, John_K and the [pspdev](https://github.com/pspdev) project, which maintains it today.
  All of PSPLink is theirs; this fork only adds the two changes above.

## License

BSD, the same as upstream: see [LICENSE](LICENSE). The PSPURP changes are Copyright (c) 2026
PSPURP contributors, under the same licence; upstream copyright notices are unchanged.
