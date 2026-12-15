# NFC reader power supply

Mains power for the `snapmaker-u1-drybox-nfc-reader` (ESP32-WROVER + PN532), filling the
`TODO : power supply` in that project's README.

## Module

SANMIM SM104-3.3V-**04** (4W variant): encapsulated isolated AC-DC module, 220 VAC in, 3.3 V DC out.
No official datasheet is published for the SM104 part number (it collides with the SM104 rectifier
diode on datasheet sites); specs below are from seller listings and the kirich.blog teardown of the
related SM-PLG06A series — treat as typical, and measure the actual unit.

| Parameter | Typical |
|---|---|
| Input | 85–265 VAC, 50/60 Hz |
| Output | 3.3 V DC, ~1.2 A continuous (4 W) |
| Ripple | ~100–150 mVp-p; low-frequency ripple grows near full load |
| Isolation | ~2500 VAC |
| Protections | Overload / short-circuit / overtemperature, auto-recovery; **no internal fuse** |
| Pins | L, N, +3.3V, GND |

One module per **two** readers is the plan (2 modules on hand, 2 reader pairs). Feasible because
average draw per reader is ~100–200 mA, but worst case (both ESP32s transmitting WiFi at once,
~400–500 mA each, plus PN532) reaches ~1.0–1.2 A — the module's limit. Mitigations below.

## Load

- ESP32-WROVER + PN532, both run at 3.3 V. Firmware leaves `WiFi.setTxPower` commented out
  (`src/main.cpp`), so default ~19.5 dBm TX applies and peaks are high. Uncommenting
  `WIFI_POWER_8_5dBm` roughly halves the TX peak and is plenty for a drybox-adjacent reader.
- Feed 3.3 V into the ESP32's **3V3 pin, not the 5V pin** — the onboard AMS1117 needs ~5 V;
  a 3.3 V-only module must bypass it. PN532 VCC goes to 3V3 as in the README wiring table.
- Each ESP32 already has a 100 nF ceramic at its 3V3 input.

## Circuit

```
220 VAC L ──[T1A 250V slow-blow fuse]──┬── screw terminal ──► SM104 L
220 VAC N ─────────────────────────────┴── screw terminal ──► SM104 N

SM104 +3.3V ──┬── 470–1000 µF electrolytic ──┬──► 3.3 V to reader 1 (3V3 pin)
              ├── 1–10 µF X7R ceramic (16–25 V)
              └── SMAJ5.0A TVS (optional, transient protection)
SM104 GND ────┴── common ground ───────────► GND to both readers
```

- **Input fuse is mandatory** — the module has no real internal fuse (SMD jumper on N in the
  PLG06A teardown). T1A 250 V slow-blow in series with L.
- **Output bulk cap (470–1000 µF)** supplies the WiFi TX peak currents and absorbs low-frequency
  ripple; the **1–10 µF ceramic** handles switching-frequency noise. Both go at the module output,
  in addition to the 100 nF at each ESP32 — wire inductance isolates the two readers at high
  frequency, so local decoupling stays.
- **Zener vs TVS:** don't use a zener for overvoltage clamping on a 3.3 V rail — the ESP32's
  absolute max is 3.6 V and zener tolerance would false-trigger near 3.3 V. A SMAJ5.0A TVS only
  conducts on real transients. Regulation in the module plus the input fuse is the main OVP story.
- 3.3 V runs to the readers: short, ≥ 22 AWG (0.3 mm²), 20 AWG if long; total budget ~1.2 A.

## Perfboard build notes

Perfboard/stripboard is suitable **if mains creepage/clearance is respected**:

- Mains zone (screw terminal + fuse holder) at one end of the board, 3.3 V zone at the other.
- Cut/remove copper strips between L and N and in the mains/LV gap — several empty rows
  (~6 mm+), never adjacent strips (2.54 mm pitch is not enough for 220 VAC).
- Mains-rated screw terminal block (5.08 mm pitch, 300 V+); **ferrules on the stranded mains leads**.
- Rated fuse holder (5×20 mm inline or 250 VAC clips), not a directly soldered fuse.
- Enclose fully in the printed case, strain-relieve the mains cable at entry, conformal-coat the
  board after testing. No touchable mains copper or terminals.

## References

- kirich.blog teardown of SANMIM SM-PLG06A (same manufacturer/construction; documents missing
  input fuse, output cap/TVS recommendations):
  https://www.kirich.blog/en/reviews/power-supplies/1045-sanmim-sm-plg06a-power-supplies-when-power-isnt-the-main-thing.html
- PLG06A series PDF: http://www.kosmodrom.com.ua/pdf/PLG06A-SERIES.pdf
- Reader hardware/wiring: `../snapmaker-u1-drybox-nfc-reader/README.md`
- source: vibe --resume 0fa2aba5
