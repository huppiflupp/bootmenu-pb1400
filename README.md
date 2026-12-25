# Graphical boot menu for the PowerBook 1400

Starts Mac OS, NetBSD, BeOS, Rhapsody, AROS, Windows NT or OS/2 from one internal disk of an Apple PowerBook 1400. It replaces the
text menu from [netbsd-pb1400](https://github.com/huppiflupp/netbsd-pb1400/tree/main/boot), which has to be on the disk first.

<img src="screenshot.png" width="480" alt="Boot menu with seven pictograms and a countdown">

It runs before Mac OS, from the unused part of the HFS boot blocks. Choose with the arrow keys and Return or with the number; after the
countdown the default starts. Hold Option at start for the old text menu. Only systems whose boot file is on the disk are shown.

**No operating system is included.** The pictograms are our own drawings, no logos. A 96x84 picture `private/KEY.png` replaces one on your
own machine.

| File | Content |
|---|---|
| `stage1.s` | 68k code in the boot blocks (620 of 624 bytes): loads the file "PB1400 Menu"; text menu if that fails |
| `head.s`, `menu.c`, `menu.ld` | the menu (68k), 8 or 16 bits per pixel, 800x600 |
| `stage2.s` | PowerPC code in front of each kernel; shows its register values below the pictograms (key D: for 10 s) |
| `gfx.py`, `font.py` | draw the pictograms; turn Open Sans into bitmaps at build time |
| `install.py` | puts the menu and boot files into a disk **image** that already has the text menu |
| `aros-partition.py`, `os2-partition.py` | add a partition for AROS or OS/2 to an image |

## On the real machine

<p>
<img src="photos/menu.jpg" width="330" alt="The boot menu on a PowerBook 1400cs/133, NetBSD starts in 6 seconds">
<img src="photos/starting-os2.jpg" width="330" alt="Starting OS/2 Warp: stage 2 shows its register values below the pictograms">
</p>

The photos show the owner's private set of pictograms. The logos in them belong to their owners and are not part of this repository;
what you build here looks like the screenshot at the top.

## Building

Needs Podman, Python 3 with Pillow, the Open Sans fonts, hfsutils, and a container image with `powerpc-linux-gnu` binutils:

```sh
PPC_IMAGE=your-image ./build.sh     # MONO_FONT=/path/font.ttf if JetBrains Mono is not installed
python3 install.py disk.img 2 10    # default: key 2, after 10 seconds
```

`6=kernel.elf` on the command line of `install.py` also installs a boot file for key 6; the same works for 4, 5 and 7.

## Status

Tested on a real PowerBook 1400cs/133 on 25 December 2026. Menu and keys work, also with an external ADB keyboard. From this version
Mac OS, NetBSD and BeOS came up to the desktop or login (BeOS froze about two minutes later, cause unknown); OS/2 starts but stops
after its logo. AROS came up to its desktop from a slightly older build the same day. Rhapsody and Windows NT have been started from it
only in the emulator so far.

## Two things we learned

- **Sector 0 must not end in 55 AA.** The ROM crashes at start if a disk with an Apple partition map has a PC boot signature.
- **The backlight can stay off until a system switches it on.** The menu therefore sets the brightness itself through `_PMgrOp` (PMU
  command 0x41; the scale is inverted, low values are bright).

## The PowerBook 1400 projects

| Repository | What it is |
|---|---|
| **bootmenu-pb1400** (this one) | graphical boot menu that starts all of them |
| [netbsd-pb1400](https://github.com/huppiflupp/netbsd-pb1400) | NetBSD, and the MAME driver for the PowerBook 1400 |
| [beos-pb1400](https://github.com/huppiflupp/beos-pb1400) | BeOS R5 |
| [rhapsody-pb1400](https://github.com/huppiflupp/rhapsody-pb1400) | Apple Rhapsody DR2 |
| [winnt-pb1400](https://github.com/huppiflupp/winnt-pb1400) | Windows NT 4.0 |
| [aros-pb1400](https://github.com/huppiflupp/aros-pb1400) | AROS |
| [os2-pb1400](https://github.com/huppiflupp/os2-pb1400) | OS/2 Warp (PowerPC Edition) |
| [adb-pico](https://github.com/huppiflupp/adb-pico) | Raspberry Pi Pico as an ADB keyboard, for remote control |

## How this was made

By its owner together with AI coding assistants (mainly Anthropic Claude), who wrote most of the code and the texts.

## License

BSD-2-Clause, see [LICENSE](LICENSE). No Apple code or font files are included; `font.py` reads the fonts installed on your computer.
System names are trademarks of their owners. Not affiliated with any of them.
