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
- [ ] Open case, identify mainboard SoC/MCU part number
- [ ] Identify flash chip (if socketed/clippable)
- [ ] Find UART/debug header (look for 3-4 unpopulated pads near SoC)
- [ ] Get boot log via USB-TTL adapter
- [ ] Dump firmware (UART bootloader cmd, or flash clip read)
- [ ] Identify OS/RTOS running (binwalk/strings on dump)
- [ ] Find code-exec path (debug shell / JTAG / vuln update mechanism)
- [ ] Re-evaluate Doom feasibility once we know what's actually in there

## Findings

(nothing yet — waiting on mainboard photos)

## Risk notes
- Physical probing risk: bricking via bad flash write or wrong voltage on a
  pin is real. Confirm risk tolerance before any flash writes.
- This file is the running log — update it after every physical step so
  progress survives across sessions.
