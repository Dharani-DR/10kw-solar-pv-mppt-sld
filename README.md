# 10 kW Rooftop Solar PV System Design (MPPT + AutoCAD SLD)

## Hardware Locked
- **PV Module:** Waaree `Bi-55-550` (550 Wp, Dual-Glass Bifacial, Mono PERC)
  - STC: `Vmp = 42.03 V`, `Imp = 13.08 A`, `Voc = 49.91 V`, `Isc = 13.96 A`, Efficiency `21.36%`
  - Thermal: `NOCT = 43 ± 2 °C`, `α(Isc) = +0.05 %/°C`, `β(Voc) = -0.25 %/°C`, `γ(Pm) = -0.34 %/°C`
  - Ratings: Max system voltage `1500 V`, max series fuse `25 A`, cable `4 mm² / 500 mm`, `2272 × 1133 × 35 mm`, `32.5 kg`
- **Inverter:** GoodWe `GW10K-SDT-30` (10 kW nominal AC, 3-phase, 2 MPPTs, 1 string/MPPT)
  - DC Input: Max `1100 V`, MPPT range `140–1000 V`, Start-up `160 V`, Nominal `600 V`
  - Current: Max input `22 A / MPPT`, Max `Isc = 27.5 A / MPPT`
  - Integrated: DC Switch, Type III DC & AC SPDs (Type II optional)

## Completed Sizing Calculations (Day 1)
1. **Calc #1 — Array Sizing:** `20` panels (`2 strings × 10 panels`) = **`11.00 kWp`** (`DC/AC = 1.10`)
2. **Calc #2 — String Voltage:**
   - STC: `Vmp = 420.3 V`, `Voc = 499.1 V`
   - Conservative cold-morning margin (`15 °C` cell): `Voc = 511.6 V/string` (safe vs. `1000 V` MPPT / `1100 V` max DC)
3. **Calc #3 — String Current & Fuse:**
   - Headroom: `Imp = 13.08 A` vs. `22 A` (`8.92 A` margin); `Isc = 13.96 A` vs. `27.5 A` (`13.54 A` margin)
   - `gPV` Fuse check: `1.25 × Isc = 17.45 A` | `1.40 × Isc = 19.54 A` | `1.56 × Isc = 21.78 A`
   - Current pick (IEC basis): **`20 A`, `1000 V DC`, `gPV`** fuse inside `2-in-2-out` DCDB (`25 A` if `1.56×` rule or rear-side bifacial gain pushes over `20 A`)

## Pending
- [ ] Upload official datasheet PDFs into `01_datasheets/`
- [ ] Calc #4: DC/AC cable sizing, voltage drop, and AC MCB
- [ ] Simulink MPPT simulation (normal vs. partial shading)
- [ ] AutoCAD 2D SLD + protection/earthing layout
