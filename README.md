# 110" Modular Single-Cut PVC Screen & Projector Stand — 3D Physics & Inventory Studio

**Live 3D Studio (GitHub Pages):** https://rakshitbharat.github.io/projector-screen-stand-setup/

Zero-dependency interactive **WebGL 1.0 3D CAD, Statics & Inventory Studio** for building a freestanding, height-adjustable **110" (16:9) dual-projection (Front / Rear) PVC screen frame** and matching **braced PVC projector floor stand** using **100% single-SKU white PVC pipe (`18.0"` / `1.5 ft` universal cut length)**.

## Engineering & Physics Architecture

- **100% Single-SKU White PVC (`18.0"` Cut Length)**: Every pipe in the kit — outer screen frame, stackable bottom legs, feet, projector stand, and all 4 inner cloth-sleeve rods — uses the exact same PVC diameter (`1-1/4" Sch 40` recommended; `1"` and `1-1/2"` selectable) cut to `18.0"`.
- **Exact 8-Corner Zero-Slip Through-Bore Tension System (Zero Center Thread)**:
  - **4 continuous nylon/paracord cords** pass straight **through the hollow inner bore** of the 4 cloth-sleeve PVC rods, emerging at all **8 open rod ends**.
  - **True 3D Mechanical Capture (`4 × M6 / 1/4"` Stainless Closed Eye-Bolts)**: Wrapping a rope around a smooth PVC pipe slips in X/Y ($\cot\theta \gg \mu_s$), and wrapping a single loop over a rounded 90° elbow dome rolls off in `±Z`. The real mechanical solution is bolting **`4 × M6 (1/4") × 1"` stainless closed eye-bolts** (with washer + locknut) at `45°` directly through the inner crotch of the 4 corner fittings (2 Top 90° Elbows + 2 Bottom Tees). The nut sits inside the **empty fitting center cavity** (`G = 1.0"` clearance to all pipe stops), so **zero pipes are drilled**, all **58 white `18.0"` pipes stay 100% interchangeable**, and every cord is captured in a closed steel O-ring with `>250 lb` pull-out capacity (`d = 0` outer beam bending arm).
  - Running the cord through the hollow bore keeps dry-fit inner-rod couplings in **axial compression** so elastic tension cannot pull the unglued pipe sections apart.
- **First-Principles Statics (ASTM D1785 / D2466 + Roark)**:
  - **Outer Top Bar**: Self-weight $\frac{5wL^4}{384EI}$ + symmetric corner point loads $\frac{Pd(3L^2-4d^2)}{24EI}$ × P-Delta compression magnification $\frac{1}{1 - N_c / P_{\text{cr}}}$.
  - **Top Inner Rod**: Pin-pin beam under PVC self-weight + cloth weight + downward elastic stretch, stiffened by through-cord axial tension $\frac{1}{1 + N_t / P_{\text{cr,rod}}}$.
  - **Bottom Inner Rod**: Gravity downward ($w_{\text{pipe}}$) opposes cloth elastic pull upward ($q_y$), naturally balancing near zero deflection at moderate tension.
  - **Overturning & Wind Limit**: Exact weighted Center of Mass $y_{\text{CG}}$, static tipping angle $\arctan(b / y_{\text{CG}})$, dry sand ballast inside the 4 capped floor feet (`+6.2 lb`), and max safe breeze limit (`mph`) for the `35.9 sq ft` cloth sail.
- **Stackable Bottom Height Extensions**: Add or remove `18.0"` leg stages on both stands (`+2 pipes / +2 couplings` per screen stage; `+4 pipes / +4 couplings` per projector leg stage).
- **Free-Size Tabletop**: Any board ≥ `20" × 20"` rests cleanly on the projector stand's top perimeter frame.

## Quick Start

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/index.html` or use the live GitHub Pages deployment above.

## Default 1-SKU Shopping List (`1-1/4" Sch 40` White PVC — ALL Pipes `18.0"`)

| Item | Spec | Qty | Breakdown |
|---|---|---:|---|
| **White PVC Pipes (`18.0"` exact)** | `1-1/4" Sch 40` | **58** | `20` screen frame + `2` legs + `4` feet + `16` proj stand + `16` cloth rods |
| **Raw Sticks to Buy** | `10-ft (120")` or `6-m (236")` | **10 × 10'** or **5 × 6m** | `10×10'` → `60` pcs (`2` spares) · `5×6m` → `65` pcs (`7` spares) |
| **White PVC Couplings** | `1-1/4" Sch 40` | **32** | `16` screen frame + `4` proj legs + `12` cloth rods |
| **90° PVC Elbows** | `1-1/4" Sch 40` | **2** | Screen top corners |
| **PVC Tees** | `1-1/4" Sch 40` | **4** | Screen bottom-frame joints + floor feet |
| **3-Way Corner Elbows** | `1-1/4" Sch 40` | **8** | Projector stand top & bottom corners |
| **PVC End Caps** | `1-1/4" Sch 40` | **4** | Cap the 4 screen feet (fill with dry sand for `+6.2 lb` ballast) |
| **Anti-Sag Steel Core** *(optional)* | `1"` EMT Conduit (`109"`) | **1** | Slips inside the outer top bar (`0.15"` sag vs `1.6+"` bare dry-fit) |
| **Corner Eye-Bolts + Washers + Locknuts** | `M6 (1/4") × 1"` 304 SS | **4** | Bolted at `45°` in inner crotch of 4 corner fittings (zero slip, zero pipe drilling) |
| **Continuous Through-Bore Cords** | Nylon / Paracord | **4 cords** | Passes through hollow bore of each cloth rod → tied to the 4 corner eye-bolts |
| **Tabletop Board** | Free Size (≥ `20" × 20"`) | **1** | Rests on top of the `20" × 20"` projector frame |

### Cloth Sleeve Tailoring Spec (Coupling Clearance)

- **`1-1/4" Sch 40` PVC** (`coupling OD = 2.05"`): stitch sleeves to **`3.75"` (`9.5 cm`) flat width**
- **`1" Sch 40` PVC** (`coupling OD = 1.66"`): stitch sleeves to **`3.15"` (`8.0 cm`) flat width**
- Stop each border sleeve **`2.5"` short of all 4 corners** (notched corners) so the horizontal and vertical PVC rods clear each other with exposed hollow bores for the through-cords.
