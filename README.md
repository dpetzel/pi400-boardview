# Raspberry Pi 400 board reconstruction (work in progress)

A KiCad 10 reverse-engineering project for the Raspberry Pi 400 mainboard (part placement, part identification, nets
traced from the real board), published as an interactive boardview for repair work. So far it holds the photo
overlays, the standard connectors and the start of the PMIC area; the board outline, most parts and most nets have not
been traced yet.

> [!WARNING]
> **Unofficial, incomplete and possibly wrong.**
> * **Not official.** Not made, endorsed or checked by Raspberry Pi Ltd. Some part designators and
>   values come from the published [reduced schematic of the Raspberry Pi 4](https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-reduced-schematics.pdf).
>   The rest comes from photos, measurements and datasheets. "Raspberry Pi" is a trademark of Raspberry Pi Ltd;
>   this project is not affiliated with it.
> * **Made by a hobbyist.** Reverse engineered by an untrained hobbyist from photos and multimeter probing, not by an
>   electronics professional.
> * **Incomplete and possibly wrong.** Many parts are unidentified and most nets are untraced. Positions, values, part
>   numbers and connections may be wrong, and your board revision may differ.
> * **Use at your own risk.** Board-level repair can destroy hardware and can be dangerous. Check everything against
>   your own board, your own measurements and the manufacturers' datasheets before you solder or apply power. Provided
>   "as is" with no warranty of any kind; the authors and contributors accept no liability for any damage or injury.

* **View it:** <https://dpetzel.github.io/pi400-boardview/>, rebuilt from `main` on every push
* **Download:** [`pi400-boardview.html`](https://dpetzel.github.io/pi400-boardview/pi400-boardview.html)
  (self-contained, works offline) and [`pi400.brd`](https://dpetzel.github.io/pi400-boardview/pi400.brd) (for
  [OpenBoardView](https://github.com/OpenBoardView/OpenBoardView)), always the latest build

## Repository

| Path | What |
|---|---|
| `pi400.kicad_pcb`, `pi400.kicad_sch`, `pi400.kicad_pro` | The board and schematic (A3 sheet). Top and bottom photos are embedded as reference images: top on `Eco1.User`, bottom (mirrored) on `Eco2.User` |
| `pi400.pretty/` | Project footprints: the Pi 4 micro-HDMI footprint, the outline-only microSD body, and the Bourns SM51625L Ethernet transformer (not in the standard library; its pads are as built on the Pi, measured from the photo, not the datasheet's recommended land pattern), and the 24-ball 2.48x1.68 mm WLCSP for the DA9121 (outline from the datasheet; it gives no land pattern, so the 0.25 mm NSMD pads are a choice, not a spec). Everything else uses the standard KiCad libraries |
| `pi400.kicad_sym`, `sym-lib-table` | Project symbol library: the 40-pin GPIO header (symbol `pi400:Pi400_GPIO_J8`), the Bourns SM51625L (symbol `pi400:SM51625L`, footprint `pi400:Transformer_Ethernet_Bourns_SM51625L`) and the Renesas DA9121 core buck (symbol `pi400:DA9121`, footprint `pi400:Renesas_WLCSP-24_2.48x1.68mm_Layout6x4_P0.4mm`; to go at about (196.6, 146.1), long side vertical, balls A/B toward its two inductors). DA9121 not placed yet. Also the Richtek RT9742GGJ5 (`0F=`) 1 A power switch that feeds the GPIO 5 V pins (symbol `pi400:RT9742GGJ5`, copied from the stock `RT9742AGJ5F` because the stock library has no GGJ5; footprint is the stock `Package_TO_SOT_SMD:TSOT-23-5`). Not placed yet |
| `pmic.kicad_sch` | PMIC sheet (page 2, sheet block at the bottom left of the root). Parts take the Pi 4 rev 1.4 reduced-schematic designator wherever the match is one-to-one. The MaxLinear MxL7704 is U2 (symbol `pi400:MxL7704`, footprint `pi400:QFN-32-1EP_5x5mm_P0.5mm_EP3.8x3.8mm_MxL7704`, both copied from [pi4-boardview](https://github.com/dpetzel/pi4-boardview) `lib/pi4_common`), pin 1 bottom left as on the board. Its buck inductors L1-L4 use the Pi 4 values and ratings, with footprint `Inductor_SMD:L_1008_2520Metric` (about 2.0 x 2.5 mm, measured on the top photo): L1 top left (LX1, 3V3 path), L3 bottom left (1V1_DDR), L4 top right (VDD_CORE), L2 bottom right (1V8). The caps were matched by position and size on a PMIC close-up, with Pi 4 values: C12 10u 0603 5V_SYS (top left), C8 47u 0805 1V1_DDR (left of L3), C6 22u 0603 1V8 (right of L2), TP13 on 1V8. C9007-C9010 (4x 22u 0603 VIN input caps beside the chip) are some of the Pi 4's C3/C5/C7/C9, and C9012/C9013 (47u 0805 VDD_CORE, above VOUT4 and right of L4) are two of C10/C11/C14; which is which is not known, so they keep `9###` numbers. Also C13 100n 0201 on VDDIO (pin 1, 3V3), C2 4u7 0402 on LDO_OUT (pin 8, 3V3_AUD),, R38 between L1 and 3V3: 0805 marked R100 (0.1 Ohm; a 0R jumper on the Pi 4), and the VIN_LDO filter: R2 10R 0402 from 5V to pin 7 (the black 0402 below pins 5-8) and C1 10u 0603 to GND (in the schematic only; not yet found on the board) |
| `fp-lib-table` | Footprint library table |
| `boardview.toml` | Boardview settings: title, repo link, disclaimer |
| `.github/workflows/boardview.yml` | CI: builds the boardview with [kicad-boardview](https://github.com/dpetzel/kicad-boardview) and deploys it to Pages |

The photo-processing scripts and image working copies are not part of this repository.

## Parts

References use the unofficial `9###` numbering (`U9001`, `J9004`, ...) unless the real designator was read off the board, or the part maps one-to-one to a part in the Raspberry Pi 4 reduced schematic, in which case it takes that designator (`U2`, `L1`, `C8`, ...)
(`J6`, `J13`, `J1`, `J11`, `J8`). Nets are not named; let KiCad generate them.

| Ref | Part | Symbol | Footprint |
|---|---|---|---|
| `U9001` | RT9742SNGV HDMI 5 V load switch (`6V=`) | `Power_Management:RT9742SNGV` | `Package_TO_SOT_SMD:SOT-23-3` |
| `J13`, `J6` | micro HDMI | `Connector:HDMI_D_1.4` | Pi 4 library footprint (project), shell pads renamed `SH` |
| `J1` | USB-C power in | `Connector:USB_C_Receptacle_PowerOnly_6P` | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` (as the Pi 4 project; unverified) |
| `J9004` | USB-A, USB 2 | `Connector:USB_A` | `Connector_USB:USB_A_Molex_67643_Horizontal`: all pads checked against the bottom photo; real part not identified |
| `J11`, `J9006` | USB-A, USB 3 | `Connector:USB_A` | `Connector_USB:USB3_A_Molex_48393-001`: the nine pins match the photo, the shield pads do not; real part not identified |
| `J9007` | RJ45 | `Connector:RJ45_Shielded` | `Connector_RJ:RJ45_Amphenol_RJHSE538X`: the eight pins match the photo, the shield and mount pads do not; real part not identified |
| `J9008` | microSD slot | `Connector:Micro_SD_Card` | outline only: it is surface-mount, so the bottom photo has nothing to check a stock footprint against |
| `J8` | 40-pin GPIO header (designator from the Pi 400 pinout) | `pi400:Pi400_GPIO_J8` (pins named by BCM GPIO number and main alternate function) | `Connector_PinHeader_2.54mm:PinHeader_2x20_P2.54mm_Horizontal` |
| `H9001`, `H9002` | corner mounting holes | `Mechanical:MountingHole_Pad` | `MountingHole:MountingHole_2.7mm_M2.5_Pad` |
| `H9003`, `H9004` | inner mounting holes | `Mechanical:MountingHole_Pad` | `MountingHole:MountingHole_4.3mm_M4_Pad` (real ring is smaller) |

Not added yet: keyboard FFC connector, Wi-Fi module, Bourns magnetics, SoC and the rest.

## Overlays

One phone photo per side (no stitching), registered to the earlier overlay so the footprints line up (within about 0.3 mm). They are
embedded in colour as 256-colour indexed PNGs at 16 px/mm: close to full colour, and small on purpose. The project is on a NAS and KiCad
writes the board to it at about 1 MB/s, so every MB of board file costs about 1 s per save (the board file is about 4.5 MB; with
full-colour images it would be about 11 MB, with greyscale about 3.2 MB).

## Contributing

Edit the board in KiCad 10 and open a pull request. Part details go in footprint fields: `Function`, `Part`, `Notes`,
`Replacement`, and `Source` (`Source2`, `Source3`, … for more links). Fields holding a URL show as links in the
viewer. References ending in `**` or `?` (`REF**`, `R?`) are shown as unidentified parts.

Every pull request builds the boardview. Download the `boardview` artifact from the PR's workflow run to check
your change before it's merged.

### Building locally

The boardview is built by [kicad-boardview](https://github.com/dpetzel/kicad-boardview), which needs KiCad's `pcbnew`
Python module. Clone it next to this repo, then with Docker:

```sh
docker run --rm -v "$PWD/..":/w -w /w/pi400-boardview kicad/kicad:10.0 python3 ../kicad-boardview/boardview.py site
```

or with the Python bundled with KiCad (on Windows, `"C:\Program Files\KiCad\10.0\bin\python.exe"`):

```sh
python3 ../kicad-boardview/boardview.py site
```

Both write `_site/`, as CI builds it: `index.html` (the viewer), `pi400-boardview.html` and `pi400.brd`. KiCad exports
the last *saved* board, so save before building. Until the board outline is drawn on `Edge.Cuts`, the viewer uses the
box around the parts and photos.

The boardview files are build output and not committed.

## License

[CC-BY-SA-4.0](LICENSE): share and adapt with attribution, and publish adaptations under the same license.
The license's disclaimer of warranties and limitation of liability apply in full.
