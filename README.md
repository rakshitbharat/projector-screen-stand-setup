# 110" Modular Single-Cut PVC Screen & Projector Stand — 3D Physics & Inventory Studio

**Live 3D Studio (GitHub Pages):** https://rakshitbharat.github.io/projector-screen-stand-setup/

Zero-dependency interactive **WebGL 1.0 3D CAD, Statics & Inventory Studio** for building a freestanding, height-adjustable **110" (16:9) dual-projection (Front / Rear) PVC screen frame** and matching **braced PVC projector floor stand** using **100% single-SKU white PVC pipe (`18.0"` / `1.5 ft` universal cut length)**.

## Engineering & Physics Architecture

- **100% Single-SKU White PVC (`18.0"` Cut Length)**: Every pipe in the kit — outer screen frame, stackable bottom legs, feet, projector stand, and all 4 inner cloth-sleeve rods — uses the exact same PVC diameter (`1-1/4" Sch 40` recommended; `1"` and `1-1/2"` selectable) cut to `18.0"`.
- **Exact 8-Corner Zero-Slip Rope-Only Twin-Loop Corner Lock (Zero Metal Rings, Zero Drilling, Zero Center Thread)**:
  - **4 continuous nylon/paracord cords** pass straight **through the hollow inner bore** of the 4 cloth-sleeve PVC rods, emerging at all **8 open rod ends** (keeping dry-fit inner-rod couplings in axial compression).
  - **Rope-Only Twin-Loop Kinematic Bridle (Zero Metal Hardware!)**:
    - At each corner, tie **Loop A** (a snug fixed-size Bowline / non-slip loop around the horizontal outer bar right against the fitting socket lip at $a_{\min} \approx 2.5\text{"}$) and **Loop B** (a snug fixed-size Bowline loop around the vertical post right against the fitting socket lip at $b_{\min} \approx 2.5\text{"}$). Because each loop's diameter stays snugly around the `1.66"` pipe (strictly smaller than the `2.05"` fitting socket flange), neither loop can pass over the fitting lip.
    - Tie Loop A directly to Loop B with a **taut diagonal rope bridge** at fixed hypotenuse length $L_{AB} = \sqrt{a_{\min}^2 + b_{\min}^2}$, then tie the horizontal rod cord to Loop A and the vertical rod cord to Loop B.
    - **Proof of Zero Slip ($\mu_s = 0$ safe)**: Sliding Loop A inward ($\delta a > 0$) requires $\delta b < 0$ (blocked by the solid elbow/tee lip on the vertical leg). Sliding Loop B away ($\delta b > 0$) requires $\delta a < 0$ (blocked by the solid elbow/tee lip on the horizontal bar). Because both loops encircle the pipes `360°`, neither can roll off in `±Z`. Bridge tension satisfies $T_{AB} = \sqrt{2}\max(F_{Ax}, F_{By})$. Zero drilling, zero metal rings, zero eye-bolts!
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
| **Nylon / Paracord (All Cords + Bridles)** | 4 mm Braided Nylon | **4 long + 4 corner bridles** | 4 through-bore cloth cords + 4 rope-only twin-loop corner locks (zero metal rings/bolts!) |
| **Tabletop Board** | Free Size (≥ `20" × 20"`) | **1** | Rests on top of the `20" × 20"` projector frame |

### Cloth Sleeve Tailoring Spec (Coupling Clearance)

- **`1-1/4" Sch 40` PVC** (`coupling OD = 2.05"`): stitch sleeves to **`3.75"` (`9.5 cm`) flat width**
- **`1" Sch 40` PVC** (`coupling OD = 1.66"`): stitch sleeves to **`3.15"` (`8.0 cm`) flat width**
- Stop each border sleeve **`2.5"` short of all 4 corners** (notched corners) so the horizontal and vertical PVC rods clear each other with exposed hollow bores for the through-cords.
