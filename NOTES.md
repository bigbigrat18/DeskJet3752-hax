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
- **Debug header FOUND:** `J11`, an 8-pin (2x4) header footprint located
  immediately next to the main board's USB-B connector. CORRECTION: pads are
  flush/unpopulated (not raised pins as first thought) — this is an
  unpopulated header footprint, same situation as the reference device (which
  also needed a header soldered on). Soldering paused for now per user
  preference ("not soldering today"). 8 pins is more than the reference
  device's minimal 4-pin UART header — likely a combined debug header
  carrying UART plus extra lines (JTAG subset, reset, boot-mode select, or
  power). Pin functions not yet identified — no silkscreen labels visible.
  Next step when ready: identify GND/TX/RX (and whatever else) safely via
  continuity + voltage checks with a multimeter (point-contact, no solder
  needed just to probe), then solder + USB-TTL adapter to catch boot-time
  output at 115200 8N1 (per reference device's known baud rate — not yet
  confirmed to apply here).

## Firmware file analysis (2026-12-08)

Downloaded HP's official firmware installer for this exact printer from
support.hp.com (`DJ3700_2218A.exe`, HP Webpack 7z-SFX, 4.47MB). Extracted with
7z — contains `EnterpriseDU.exe`/`EnterpriseDUUI.dll` (HP's firmware push tool,
"Enterprise Download/Update") plus 3 firmware variants for different
DeskJet 3700-series sub-models, each as a `.ful` file:
- `Firmware_LFM1FN2218A/...LFM1FN2218AR...ful` (2.2MB) — version LFM1FN2218AR
- `Firmware_LYM2FN2218A/...LYM2FN2218AR...ful` (2.8MB)
- `Firmware_LYP2FN2218A/...LYP2FN2218AR...ful` (2.8MB)
Each `Firmware_*/EnterpriseDU.ini` lists a `DownloadID` table (hash blobs used
to match current device version -> eligible update), and top-level
`EnterpriseDU.ini` has `VerifyDownloadID=1` (can apparently be set to 0 per a
public HP downgrade-kit guide, to bypass the installer's own device-matching
check — NOT a firmware signature bypass, just an installer-side check).

### File format: `.ful` (PJL FWUPDATE)
- Header is plaintext: UEL (`ESC %-12345X`) + `@PJL COMMENT (null)` +
  `@PJL ENTER LANGUAGE=FWUPDATE` + `ESC E` (PCL reset) + a human-readable
  fallback string `"This device does not support FWUPDATE!\r\n"` — this
  fallback text is what would literally print if sent to a printer that
  doesn't understand the FWUPDATE PJL personality (graceful degradation
  instead of crashing). CONFIRMS the 3752 genuinely implements a PJL
  `FWUPDATE` personality, not just raster-only printing.
- Followed by some PCL-raster-looking escape codes (`ESC*rt16384sA`,
  `ESC*b16538Y`, `ESC*b+0Y`, `ESC*b2m16223V`) then an `0x0F` (SI) byte, then
  the actual payload.
- Payload LOOKS superficially like a custom non-standard Motorola-S-record
  variant (saw tokens like `S31`, `SA2`, `SW5`, `SBD`, `SME`, `SID` etc.) but
  **entropy analysis shows this is a red herring** — measured ~7.1 bits/byte
  Shannon entropy on the raw payload (max is 8), consistent with compressed
  and/or encrypted data, not an open/plaintext record format. Only ~16% of
  payload bytes are even hex-digit ASCII (close to the ~6% expected by pure
  chance in random binary, so only slightly structured) — the apparent
  S-record-like tokens are mostly coincidental noise in protected binary data.
- **Conclusion: this `.ful` format needs the same kind of static-analysis
  crack as `.ful2` (see below), just against an older/different scheme.** Not
  a quick win — real reverse engineering of `EnterpriseDU.exe` needed.

### MAJOR REFERENCE: `.ful2` format already fully broken (different/newer HP
format, but same vendor family, extremely useful methodology + partial code
reuse potential)
Blog: https://romern.me/blog/hp-printer-backup-decryption/
(scripts: author's GitHub, linked from that post — not yet fetched)

- `.ful2` adds an XML manifest after the PJL header (ours, plain `.ful`, has
  no XML manifest — confirms it's an older/simpler generation of the format).
  Manifest contains per-blob SHA256 digests, a signature block, and compressed
  + uncompressed sizes for named blobs (`LBI_blob`, `rootfs_blob`).
- Author dumped the SPI/NAND flash of a *different but same-format* printer
  (HP Envy Photo 6232 — desoldered the flash chip, read with an XGecu T56
  programmer) specifically because they couldn't get the exact target model's
  chip. Found via `binwalk` that it's a full embedded-Linux UBI/UBIFS
  filesystem with a device tree blob — i.e. that whole HP printer sub-family
  (OfficeJet/Envy, "manhattan"/"palmin" codenames) runs real embedded Linux,
  NOT bare-metal like our Marvell 88PAAX01 (per the Elektroda writeup, our
  chip family is bare-metal ARM946E-S, no Linux, no filesystem — a materially
  different and much more constrained platform. This .ful2 methodology is a
  model for HOW to reverse engineer the crypto, not a direct firmware match).
- Found the decrypt routine by grepping the extracted rootfs for manifest
  strings, landing on a binary called `fwupd`, disassembled in Ghidra.
  Key function: `fwupd_install` -> `fwupdCodec::read` (decryption) using
  OpenSSL-style `AES_cbc_encrypt`, keyed via `fwupdCodec::configure` ->
  `AES_set_decrypt_key`.
- **Key derivation (for `.ful2`, NOT directly applicable to our `.ful`, but
  shows the pattern HP's firmware tooling tends to use):**
  `aes_key = SHA256(("@* WebFWUpdate" + fw_model.lower()[:6]).encode() + blob_digest_uncompressed_bytes)[:16]`
  IV is all-zero. `"@* WebFWUpdate"` is a trivial XOR-obfuscated string
  recovered directly from the binary (a simple incrementing-key XOR over a
  16-byte array — genuinely weak obfuscation, not real crypto). `fw_model` is
  taken from the signed XML manifest's `updated_revision` field (first 6
  lowercase chars) — e.g. "PALMIN", "MANHHI". The per-blob digest comes
  straight out of the (signed but unencrypted) manifest, so the whole key is
  reconstructable from data already inside the firmware file itself, no
  secret device-specific material needed. Author got stuck on an edge case
  (needed lowercase + truncate to 6 chars) and said Claude helped spot it.
  Payload after decrypt is zlib raw-deflate (`wbits=-15`).
- Author's working decrypt script (paraphrased/restructured) parses the XML
  manifest out of the file, computes the key per-blob as above, AES-CBC
  decrypts each blob (size given as a hex string + newline prefix before each
  blob's ciphertext), then zlib-decompresses. Decrypted rootfs_blob verified
  via `binwalk` as a UBI filesystem image.

### Next steps / open questions
- Need to actually disassemble `EnterpriseDU.exe` (have the PE32 binary
  already, in `fw_analysis/extracted/`) to find the equivalent decrypt/decode
  routine for our plain `.ful` format — likely a different, probably older/
  simpler scheme (maybe just a checksum/signature, maybe a simpler XOR or key
  derivation — unknown until we look). This needs a disassembler (Ghidra or
  similar) — not yet set up in this environment.
- `EnterpriseDU.exe`/`.dll` strings already show HP's internal class names
  (`CFWUpdateConfig`, `CWebFWUpdateLedmConfig`, etc. — MSVC C++ RTTI mangled
  names) and VeriSign/Symantec code-signing certs (irrelevant — just the
  installer's own Authenticode signature, not firmware signing).
- **RESOLVED: EnterpriseDU.exe does NOT contain the decode logic.** Checked
  its import table — only generic Windows `CRYPT32.dll` calls
  (`CryptCreateHash`/`CryptHashData`/`CryptGetHashParam`, basic hashing, no
  AES/bcrypt/CNG). No AES S-box, SHA round-constant, or other crypto-constant
  byte signatures found anywhere in either `EnterpriseDU.exe` or
  `EnterpriseDUUI.dll`. Conclusion: the Windows tool just computes a simple
  hash for the DownloadID version-match check and then streams the `.ful`
  file's bytes as-is to the printer over USB/print-channel (PJL job). **The
  actual decode/verify/flash logic runs entirely on the printer's own CPU**,
  using secrets baked into its own firmware — which we don't have, because we
  don't have a flash dump. This mirrors Romern's `.ful2` case exactly: they
  also had to get the decode logic from the *device's own* filesystem
  (`fwupd` binary), not from the PC-side installer.
- **Implication: pure software/PC-side analysis has hit its natural limit for
  now.** Cracking this format for real requires bytes off the chip —
  either a successful SPI flash dump, or UART/bootloader interaction. Capturing
  USB traffic during a legit firmware update would NOT help with this specific
  problem (the PC side just relays opaque bytes unchanged; the interesting
  work happens invisibly on-device). USB capture is still useful for other
  reasons (understanding ink-level/status queries, the "HP Services"
  interface in general) but won't reveal the firmware decode key.
- **Bottom line: back to needing physical access for the next real
  breakthrough** — either get the EZP2023+/SPI-clip reading reliably, or
  get the J11 UART header soldered and probe the bootloader directly.

## Risk notes
- Physical probing risk: bricking via bad flash write or wrong voltage on a
  pin is real. Confirm risk tolerance before any flash writes.
- This file is the running log — update it after every physical step so
  progress survives across sessions.
