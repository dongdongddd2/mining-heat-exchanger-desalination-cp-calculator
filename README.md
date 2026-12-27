# Mining Clarifier/Thickener, Shell-&-Tube Heat Exchanger Waterbox & Desalination Brine Sacrificial Anode Sizing Calculator

[![Live Industrial CP Calculator](https://img.shields.io/badge/Live_Calculator-Mining_HX_%26_Desalination_CP-0284c7)](https://dongdongddd2.github.io/mining-heat-exchanger-desalination-cp-calculator/)
[![Static App Mirror](https://img.shields.io/badge/Mirror-Hugging_Face_Static_Space-0f172a)](https://cathpro-mining-desalination-cp-calculator.static.hf.space/index.html)
[![DNV Alloy Certificate](https://img.shields.io/badge/DNV_TAS0000505-HYAL_Alloy_Material_Only-0369a1)](https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505)
[![Direct Foundry WhatsApp](https://img.shields.io/badge/WhatsApp_MTO_Desk-%2B86_159_7878_1890-15803d)](https://wa.me/8615978781890)

Zero-dependency, browser-native industrial corrosion engineering calculator and 36-SKU specification dataset for **mining concentrator thickeners and clarifiers, refinery/power shell-and-tube heat exchanger channel waterboxes, SWRO seawater desalination intake screens and brine blowdown sumps, and buried mining slurry/process-water steel pipelines**.

- **Live Web Calculator (GitHub Pages)**: <https://dongdongddd2.github.io/mining-heat-exchanger-desalination-cp-calculator/>
- **Static App Mirror (Hugging Face Space)**: <https://cathpro-mining-desalination-cp-calculator.static.hf.space/index.html>
- **Machine-Readable 36-SKU Industrial Dataset**: [`./industrial_mining_hx_skus.json`](./industrial_mining_hx_skus.json)

---

## 1. DNV Type Approval Scope Notice (`TAS0000505`)

> **Mandatory Scope Qualification**: DNV Type Approval Certificate **`TAS0000505`** (valid `2025-09-19` to `2030-09-18`, verifiable at <https://approvalfinder.dnv.com/api/approval/document?id=TAS0000505>) covers the **CathPro HYAL Al-Zn-In sacrificial-anode alloy material only**. Finished-anode geometry, waterbox stud hardware, and plant equipment installation are assessed separately per **ISO 15589-1**, **ISO 15589-2**, **DNV-RP-B401**, **ASTM B418**, and **ASTM B843**.

---

## 2. Governing Industrial Corrosion & Sizing Equations

### 2.1 Mining Concentrator Thickener / Clarifier Tank & Rotating Rake Arms

Mineral slurry solids continuously scour passive films from lower rake arms, truss members, and center torque cages, raising bare-steel polarization current density to $i_{\text{rake}} = 35\text{–}85\;\text{mA/m}^2$ compared with $i_{\text{tank}} = 20\text{–}55\;\text{mA/m}^2$ on static sidewalls:

$$A_{\text{tank}} = \pi D_{\text{tank}} H_{\text{wall}} + k_{\text{cone}} \frac{\pi}{4} D_{\text{tank}}^2, \qquad I(t) = \frac{A_{\text{tank}}\, f_{c,\text{tank}}(t)\, i_{\text{tank}} + A_{\text{rake}}\, f_{c,\text{rake}}(t)\, i_{\text{rake}}}{1000}$$

Alloy compatibility is screened simultaneously across electrolyte resistivity $\rho$ ($30\text{–}1,200\;\Omega\cdot\text{cm}$), chloride concentration $[\text{Cl}^-]$, temperature $T$, and slurry $\text{pH}$:
- **`ASTM B843` Trapezoid Magnesium (`MG14-009`, `HY-MG-S22-01`, `MG-32S5`, `MG-48S5`)**: Preferred in fresh-to-brackish process water ($\rho = 120\text{–}1,200\;\Omega\cdot\text{cm}$, $[\text{Cl}^-] < 2,500\;\text{ppm}$) and lime-dosed alkaline flotation thickeners ($\text{pH } 8.5\text{–}11.0$) where aluminum is subject to amphoteric alkaline attack.
- **`ASTM B418` Cast Zinc (`ZHS-23`, `ZHS-42`, `ZN23-001`)**: Suitable in conductive brackish circuits ($\rho \le 250\;\Omega\cdot\text{cm}$) at temperatures $\le 50^\circ\text{C}$.
- **`HYAL Al-Zn-In` Flush/Stand-Off Aluminum (`CP-AF-21`, `CP-AF-18`, `CP-AS-22`)**: Optimal in saline borefield or seawater-fed concentrators ($[\text{Cl}^-] \ge 3,000\;\text{ppm}$, $\text{pH } 5.5\text{–}9.0$).

### 2.2 Shell-and-Tube Heat Exchanger Channel / Condenser Waterbox

Inside seawater or brackish cooling waterboxes, a bimetallic galvanic couple forms between the noble tube sheet + tube inlet ends (`90-10 Cu-Ni`, `Naval Brass`, `Titanium Gr.2`, or `Super Duplex`) and the carbon-steel or cast-iron channel head:

$$A_{\text{ts,eff}} = N_{\text{boxes}} \cdot \left(\frac{\pi}{4} D_{\text{box}}^2\right) \cdot k_{\text{tube}}, \qquad I_{\text{total}}(t) = A_{\text{ts,eff}} \frac{i_{\text{galv}}}{1000} + A_{\text{box}} \, f_{c,\text{box}}(t) \frac{i_{\text{box}}}{1000}$$

where $i_{\text{galv}} = 350\text{–}650\;\text{mA/m}^2$ and $k_{\text{tube}} \approx 1.30\text{–}1.50$ accounts for galvanic current penetration $2\text{–}3$ tube diameters into the tube inlets. Bolt-on circular disc and partition slab anodes (`CP-AD-11`, `CP-AD-9`, `CP-AD-7`, `AL4-012`, `CP-AD-4`, `CP-AD-3`, `ZEP Style B Ø102–Ø279`, `ZEP Style A/C`) are verified at end-of-outage depletion ($u = 0.80$) via McCoy's disc resistance formula:

$$R_{\text{disc},f} = \frac{0.315 \cdot \rho_{\Omega\cdot\text{m}}}{\sqrt{A_{\text{disc},f}}}, \qquad I_{a,f} = \frac{\Delta E}{R_{\text{disc},f}}, \qquad N_{\text{final}} = \text{roundUpToCompartments}\!\left(\max\!\big(N_{\text{mass}},\, N_{\text{current},f}\big),\; N_{\text{boxes}} \cdot N_{\text{pass}}\right)$$

### 2.3 SWRO Desalination Intake Screen, Brine Blowdown Sump & Pump Column

Integrates coated carbon-steel intake screens/sumps, vertical pump caissons, and electrically continuous Duplex / `SS316L` / `Ni-Al-Bronze` internals in $35,000\text{–}68,000\;\text{ppm}$ warm brine ($25\text{–}45^\circ\text{C}$), applying DNV-RP-B401 thermal electrochemical efficiency derating above $30^\circ\text{C}$ ($\varepsilon_{\text{Al}}(T) = 2000 - 12(T - 30)\;\text{Ah/kg}$).

### 2.4 Mining Slurry & Process Water Buried Steel Pipeline

Applies dual Faraday capacity and H.B. Dwight vertical groundbed / horizontal ribbon earth resistance checks across `ASTM B843` prepackaged magnesium anodes (`PKG-HP-17D3`, `PKG-HP-32D5`, `PKG-HP-48D5`, `AZ63B-17D3`) and `ASTM B418 Type II` diamond zinc ribbon coils (`ZR-02`).

---

## 3. Public Weight, Export Packaging & Trade Terms

- **Gross Weight & Crate Basis**: Every specification table and BOM reports ONLY **Unit Assembly Gross Weight (`kg`)**, **Nominal Unit Capacity (`kAh`)**, **Dimensions (`mm`)**, **Total Shipment Gross Weight (`kg`)**, and **Fumigation-Free Plywood Crates (`<= 1,500 kg` gross per crate)**.
- **US Magnesium Trade Basis**: Magnesium anode shipments to United States destinations are supplied strictly under **`FOB Qingdao`** or **`EXW Jiaozuo`** Incoterms only (US anti-dumping / countervailing duties are for the US importer of record's account).

## 4. Verified Official CathPro Product Specifications & Direct Foundry Desk

- **Aluminum Anode Specifications**: <https://www.cathprocp.com/aluminum-anode-specifications.html>
- **AL4-012 Circular Disc Heat-Exchanger Aluminum Anode**: <https://www.cathprocp.com/models/al4-012-disc-heat-exchanger-aluminum-anode.html>
- **Zinc Anode Specifications**: <https://www.cathprocp.com/zinc-anode-specifications.html>
- **Magnesium Anode Specifications**: <https://www.cathprocp.com/magnesium-anode-specifications.html>
- **Direct Foundry WhatsApp MTO Desk**: [+86 159 7878 1890](https://wa.me/8615978781890)
- **Engineering RFQ Email**: [sales@cathprocp.com](mailto:sales@cathprocp.com)
