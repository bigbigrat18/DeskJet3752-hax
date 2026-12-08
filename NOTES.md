# HP DeskJet 3752 — Hardware Hacking Log

Goal: get arbitrary code execution on the printer's own hardware, see how far
we can push it (stretch goal: Doom).

## Known facts
- HP datasheet: 360 MHz processor (vendor/model unnamed in public specs), 64MB
  integrated DDR1 RAM.
- Print engine: HP Thermal Inkjet. **No PostScript interpreter** — unlike the
  classic "Doom on a LaserJet" stunts, there's no Turing-complete language
  exposed via print jobs here. Any code exec has to come from the hardware
  itself (UART/JTAG/flash), not the print path.
- No public teardowns, firmware dumps, CVEs with public exploits, or jailbreak
  projects found for this model as of 2026-12-07. We're working from scratch.
- Known CVEs (no public exploit code): CVE-2020-28419 (driver-install arbitrary
  code exec, affects many HP products broadly) and an LLMNR buffer overflow
  advisory covering a wide range of HP print products.

## Status
- [ ] Open case, identify mainboard SoC/MCU part number — confirm it matches lead below
- [ ] Confirm flash chip part number (Winbond W25Q128JVSQ expected)
- [ ] Find UART header — unpopulated 4-pin header near USB socket (per sibling-device RE)
- [ ] Get boot log via USB-TTL adapter @ 115200 8N1
- [ ] Dump firmware (flash clip + CH341A/Bus Pirate + flashrom, 16MB)
- [ ] Set up arm-none-eabi-gcc bare-metal toolchain (-mbig-endian -mcpu=arm946e-s)
- [ ] Get custom code running on-chip (OpenBeken port as reference/base)
- [ ] Decide Doom output path: UART ASCII-art stream vs Wi-Fi-streamed framebuffer to browser
- [ ] Port doomgeneric (or similarly minimal portable Doom engine) with chosen I/O backend

## Findings

### MAJOR LEAD (2026-12-08): sibling device already reverse-engineered
A near-identical HP DeskJet (2620, same chassis-era family as the 3752) has been
publicly reverse-engineered on Elektroda:
"An old printer as an Arduino? Reverse engineering and custom firmware for a
Wi-Fi printer" — https://www.elektroda.com/news/news4187098.html
(Polish original: https://www.elektroda.pl/news/news4187098.html)

Key facts from that writeup, to verify/replicate on the 3752:
- **SoC:** Marvell 88PAAX01-BPK2 — ARM946E-S core, big-endian mode, 16KB I-cache,
  8KB D-cache, 8KB ITCM. No public datasheet exists; chip is undocumented by
  Marvell publicly. Factory firmware self-identifies as "AXON RevA .0 fab0 Marvel".
  Matches our 3752's datasheet spec of 360MHz exactly — very likely the same or
  a closely related chip revision.
- **RAM:** 64MB DDR (matches 3752 datasheet).
- **Flash:** 16MB SPI NOR, Winbond W25Q128JVSQ — a standard, well-documented part.
- **Wi-Fi:** Broadcom BCM43143 module, enabled via GPIO12 (WL_REG_ON pin).
- **UART:** unpopulated 4-pin header next to the USB socket. No soldering to
  random pads needed — just populate/probe that header. 115200 baud, 8N1.
  Factory firmware dumps a lot of boot/debug info over this UART.
- **Firmware dump method:** flash chip is clippable/standard SPI, dumpable with
  typical flashrom-compatible hardware (CH341A, Bus Pirate, etc). Older Bus
  Pirate firmware caps SPI speed at 2MHz — use firmware 6.2+ if going that route.
- **Toolchain:** `arm-none-eabi-gcc -mbig-endian -mcpu=arm946e-s`, no standard
  library — pure bare-metal.
- **Result achieved:** full custom firmware running on the chip, ported to the
  OpenBeken framework (open-source multi-platform IoT firmware). Custom image
  ~391KB vs ~5.1MB stock. Supports OTA reflash over UART, USB CDC, or Wi-Fi.
  This proves arbitrary code execution is achievable on this chip family —
  the hard part of this whole project has a working precedent.
- **No display found/mentioned** on their unit — consistent with the 3752
  having no screen, just status LEDs/buttons. Any Doom output has to leave
  the chip via UART (text/ASCII framebuffer to a terminal) or Wi-Fi (stream
  framebuffer to a browser on another device). Still counts as running on
  the printer's own silicon, same spirit as every other "Doom on tiny
  hardware" stunt — just no built-in screen to show it on directly.

### Open questions before we commit to a build plan
- ~~Does the 3752 board actually carry the 88PAAX01 + W25Q128JVSQ combo?~~
  CONFIRMED 2026-12-08 via mainboard photos (see below).
- Does the 3752's UART header exist in the same unpopulated-near-USB spot?
  (not yet checked)
- Any firmware-level differences between 2620 and 3752 that'd change the
  memory map / boot process OpenBeken's port relies on?

### CONFIRMED on actual 3752 board (2026-12-08, from photos)
- **SoC:** Marvell `88PAAX01-BPK2` — chip marking read directly off the board,
  exact match to the 2620 writeup. Also marked `1825-0441 N21KS70.7JW 1824 AOE TW`.
- **Wi-Fi:** Broadcom `BCM943143EDSBP` module, HP part `SDGOB-1392`
  (HP PN: 1150-7969) — exact match to reference device's BCM43143/GPIO12 setup.
- **RAM:** Zentel `A3S56D40GTP-50` (DDR).
- **Flash:** Macronix `MX25L12833F` (marked "MXIC 25L1283... M21-10G"), 16MB
  SPI NOR — same capacity as reference device's Winbond W25Q128JVSQ, different
  vendor, but pin-compatible/standard SPI NOR. flashrom supports this part
  directly (`MX25L12835F`/`MX25L12833F` family).
- **Debug header FOUND:** `J11`, an 8-pin (2x4) through-hole header located
  immediately next to the main board's USB-B connector. Pins are physically
  populated (visible copper pins), not just bare pads. 8 pins is more than the
  reference device's minimal 4-pin UART header — likely a combined debug
  header carrying UART plus extra lines (JTAG subset, reset, boot-mode select,
  or power). Pin functions not yet identified — no silkscreen labels visible.
  Next step: identify GND/TX/RX (and whatever else) safely before connecting
  anything, via continuity + voltage checks with a multimeter, then a
  USB-TTL adapter to catch boot-time output at 115200 8N1 (per reference
  device's known baud rate — not yet confirmed to apply here).

## Risk notes
- Physical probing risk: bricking via bad flash write or wrong voltage on a
  pin is real. Confirm risk tolerance before any flash writes.
- This file is the running log — update it after every physical step so
  progress survives across sessions.
