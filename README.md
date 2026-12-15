# 110" Modular Single-Cut PVC Screen & Projector Stand — 3D Engineering Studio

**Live 3D Studio (GitHub Pages):** https://rakshitbharat.github.io/projector-screen-stand-setup/

Zero-dependency interactive **WebGL 1.0 3D CAD & Inventory Studio** for building a freestanding, height-adjustable **110" (16:9) dual-projection (Front / Rear) PVC screen frame** and matching **braced PVC projector floor stand** using **one single universal PVC pipe size and cut length (`18.0"` / `1.5 ft`)**.

## Key Engineering Features

- **100% Single-SKU Modular Pipe Architecture**: Every structural pipe — outer screen frame, adjustable screen legs, outrigger feet, projector stand, and all 4 inner cloth-sleeve rods — is cut to **`18.0"` (`1.5 ft`)** using the exact same PVC diameter (`1-1/4" Sch 40` recommended; `1"` and `1-1/2"` selectable).
- **Clear-Span Front & Rear Projection**: Zero center vertical rod behind the screen, enabling shadow-free **Rear Projection** through translucent white stretchable cloth as well as **Front Projection**.
- **4-Rod Sleeve & 8-Corner Tension System**: Translucent white stretchable cloth (`95.9" × 53.9"` viewable) with 4 sewn border pocket sleeves, 4 full-size inner PVC rods (`5 × 18"` horizontal, `3 × 18"` vertical), and 8 knotted corner tension cords (+2 optional center top/bottom tie loops).
- **Stackable Height Extensions**: Add or remove `18.0"` bottom pipe modules on both stands interactively (`+2 pipes / +2 couplings` per screen stage; `+4 pipes / +4 couplings` per projector leg stage).
- **Free-Size Tabletop**: Supports any wooden/acrylic tabletop board ≥ `20" × 20"` resting directly on the projector stand's top perimeter frame.
- **Live Euler-Bernoulli Deflection & Exact BOM**: Calculates real-time clear-span beam sag, fitting socket-stop dimensions, required `10-ft` / `6-m` PVC sticks, and exact cloth sleeve flat widths (accounting for coupling OD).

## Quick Start

No build step or external dependencies required — `index.html` is a standalone pure WebGL + HTML5 Canvas application.

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/index.html` in any browser.

## Default 1-SKU Shopping List (`1-1/4" Sch 40` White PVC — ALL Pipes Cut to `18.0"`)

*Default setup: 110" screen with 1 bottom leg stage (`95.5"` / `8.0 ft` total height) + 2-stage projector stand (`39.2"` top, lens `~43"`).*

| Item | Spec | Qty | Breakdown |
|---|---|---:|---|
| **PVC Pipes (`18.0"` exact)** | `1-1/4" Sch 40` | **58** | `20` screen frame + `2` legs + `4` feet + `16` proj stand + `16` cloth rods |
| **Raw Sticks to Buy** | `10-ft (120")` or `6-m (236")` | **10 × 10'** or **5 × 6m** | `10×10'` → `60` pcs (`2` spares) · `5×6m` → `65` pcs (`7` spares) |
| **PVC Couplings** | `1-1/4" Sch 40` | **32** | `16` screen frame + `4` proj legs + `12` cloth rods |
| **90° PVC Elbows** | `1-1/4" Sch 40` | **2** | Screen top corners |
| **PVC Tees** | `1-1/4" Sch 40` | **4** | Screen bottom-frame joints + floor feet |
| **3-Way Corner Elbows** | `1-1/4" Sch 40` | **8** | Projector stand top & bottom corners |
| **PVC End Caps** | `1-1/4" Sch 40` | **4** | Screen outrigger feet (fill with dry sand for ballast) |
| **Anti-Sag Steel Core** *(optional)* | `1"` EMT Conduit (`109"`) | **2** | Slips inside top & bottom outer bars (keeps sag to `0.22"`) |
| **Tension Cords** | Nylon / Paracord | **8** *(+2 mid loops)* | 8 corner knots (+2 center top/bottom loops) |
| **Tabletop Board** | Free Size (≥ `20" × 20"`) | **1** | Rests on top of the `20" × 20"` projector frame |

### Cloth Sleeve Tailoring Spec (Coupling Clearance)

- **`1-1/4" Sch 40` PVC** (`coupling OD = 2.05"`): stitch sleeves to **`3.75"` (`9.5 cm`) flat width**
- **`1" Sch 40` PVC** (`coupling OD = 1.66"`): stitch sleeves to **`3.15"` (`8.0 cm`) flat width**
- Stop each border sleeve **`2.5"` short of all 4 corners** (notched corners) so the horizontal and vertical PVC rods clear each other with exposed ends for knotting.
