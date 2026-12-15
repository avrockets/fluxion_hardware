# Fabrication files

`rev-1.0/` holds the exact files prepared for the JLCPCB order. Do not edit them. A new board revision gets a new folder.

| File | Contents |
|---|---|
| `TARC-FC-gerbers.zip` | Gerbers for 4 copper layers, mask, paste, silkscreen and outline, plus plated and non-plated drill files |
| `bom.csv` | Bill of materials: 45 lines, 98 parts, with LCSC part numbers |
| `cpl.csv` | Pick-and-place positions: 60 parts on top, 38 on the bottom |

File names inside the zip use the project's old working name, "TARC Flight Computer". Their geometry matches `kicad/fluxion.kicad_pcb`.

## Order settings

| Setting | Value |
|---|---|
| Size | 45 × 75 mm |
| Layers | 4, FR-4 |
| **Thickness** | **0.8 mm**. The KiCad file and gerber job file say 1.6 mm, so set this by hand and repeat it in the order remarks |
| Copper | 1 oz outer, 0.5 oz inner |
| Finish | ENIG recommended |
| Assembly | Standard PCBA, both sides |
| Edge rails | Needed: Standard assembly has a 70 × 70 mm minimum. Ask for about 12.5 mm on each long side, or a 2-up panel |
| Connector overhang | USB-C 0.6 mm, XT30 0.85 mm. Mention both |
| Not fitted | J7 and J8 |

Turn on placement confirmation. Check rotation and polarity of C7, the diodes, LEDs, ICs and connectors.

## Regenerating gerbers

Run from the repository root with KiCad 10:

```bash
kicad-cli pcb export gerbers kicad/fluxion.kicad_pcb --subtract-soldermask --layers F.Cu,In1.Cu,In2.Cu,B.Cu,F.Mask,B.Mask,F.Paste,B.Paste,F.SilkS,B.SilkS,Edge.Cuts -o build/
```

```bash
kicad-cli pcb export drill kicad/fluxion.kicad_pcb --excellon-separate-th -o build/
```
