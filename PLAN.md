# Universal Structural Element Weight Calculator (USEWC) - Implementation Plan

## Approach: Single HTML File with Built-in Spreadsheet UI

A single `index.html` file that works offline in any browser. No dependencies, no build tools, no server needed. Users open it and start calculating immediately.

---

## Architecture: 2-Tab Interface

### Tab 1: Weight Calculator (Main Input Sheet)
### Tab 2: Bill of Quantities (BoQ) - Auto-generated summary for quotations

---

## Tab 1: Weight Calculator

### Header Section
- Project Name, Client Name, Date, Engineer Name (editable fields)

### Steel Grade Selector (dropdown)
- Mild Steel (7,850 kg/m³)
- Stainless Steel 304 (8,000 kg/m³)
- Stainless Steel 316 (8,027 kg/m³)
- Aluminium (2,700 kg/m³)
- Custom (user inputs density)

### Main Table Columns
| # | Element Type | Profile/Size | Dimensions | Length (m) | Qty | Unit Weight (kg/m) | Total Weight (kg) | Cost/Unit (₹) | Total Cost (₹) | Remarks |
|---|-------------|-------------|------------|-----------|-----|--------------------|--------------------|---------------|----------------|---------|

### Supported Element Types (dropdown per row)
1. **I-Beam / H-Beam** → inputs: Height, Flange Width, Web Thickness, Flange Thickness
2. **Angle (L-Section)** → inputs: Leg A, Leg B, Thickness
3. **SHS (Square Hollow Section)** → inputs: Side, Wall Thickness
4. **RHS (Rectangular Hollow Section)** → inputs: Width, Height, Wall Thickness
5. **Pipe / CHS (Circular Hollow Section)** → inputs: Outer Diameter, Wall Thickness
6. **Flat Bar** → inputs: Width, Thickness
7. **Round Bar / Rebar** → inputs: Diameter
8. **Channel (C-Section)** → inputs: Height, Flange Width, Web Thickness, Flange Thickness
9. **Plate / Sheet** → inputs: Width, Length (as area), Thickness

### Weight Calculation Formulas
All based on: **Weight = Cross-Section Area × Length × Density × Quantity**

- **I-Beam**: A = 2×(bf×tf) + (h - 2×tf)×tw
- **Angle**: A = (a + b - t) × t
- **SHS**: A = 4 × t × (s - t)
- **RHS**: A = 2 × t × (w + h - 2t)
- **Pipe/CHS**: A = π × t × (D - t)
- **Flat Bar**: A = w × t
- **Round Bar/Rebar**: A = π × d² / 4
- **Channel**: A = 2×(bf×tf) + (h - 2×tf)×tw (same as I-beam formula)
- **Plate**: A = w × t (length handled separately)

### Pre-loaded Standard Profiles (optional quick-select)
- Common Indian Standard sections (ISMB, ISMC, ISA, etc.)
- User can still input custom dimensions

### Summary Footer
- **Total Weight (kg / tonnes)**
- **Total Cost**

---

## Tab 2: Bill of Quantities (BoQ)

Auto-generated from Tab 1 data, formatted for quotation purposes.

### Header
- Project Name, Client, Date, Reference No. (pulled from Tab 1)

### BoQ Table
| S.No | Description | Unit | Qty | Unit Weight (kg) | Total Weight (kg) | Rate (₹/kg or ₹/unit) | Amount (₹) |
|------|-------------|------|-----|-------------------|--------------------|------------------------|-------------|

### Groups items by element type, shows subtotals per group.

### Footer
- Subtotal
- GST % (configurable)
- Grand Total
- Terms & Conditions (editable text area)

---

## UI Design Principles
1. **Clean, minimal interface** - no clutter
2. **Dynamic rows** - Add/Remove rows with + / × buttons
3. **Instant calculation** - all values update on input change
4. **Color-coded sections** - steel blue header, light alternating rows
5. **Print-friendly** - CSS @media print for clean printout
6. **Export options** - "Export to CSV" and "Print" buttons
7. **Responsive** - works on tablet/desktop

---

## File Structure
```
SEWC/
├── index.html          # Single-file app (HTML + CSS + JS all inline)
├── README.md           # Usage instructions
└── PLAN.md             # This file
```

## Implementation Steps
1. Create `index.html` with full HTML structure (header, tabs, tables)
2. Add inline CSS for styling (spreadsheet look, print styles)
3. Add inline JavaScript for:
   - Tab switching
   - Dynamic row add/remove
   - Element type dropdown → dimension fields toggle
   - Weight calculation engine
   - BoQ auto-generation
   - CSV export
   - Print functionality
4. Add standard steel profile presets database
5. Add README with usage instructions
