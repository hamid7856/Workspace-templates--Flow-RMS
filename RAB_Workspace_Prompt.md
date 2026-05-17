# RAB Lighting - Product Data Extraction Prompt for Flow Workspaces

## Overview
Extract RAB Lighting product catalog data with pricing (Tier 1), technical specifications, and reference materials. Output a clean, upload-ready CSV file.

## Input Files
- **Primary:** RAB PRODUCT DATA - DECEMBER 2025 - IMAP+TIER1.xlsx (Sheet: "product")
- **Reference:** RAB UPLOAD file (for validation and part number matching)

---

## Extraction Rules

### 1. **Product Identifier**
- **Field:** Part Number / Product Name
- **Source:** Column "name" from RAB PRODUCT DATA
- **Rule:** Use as-is; this is the unique product identifier
- **Example:** "A15-5-E26-922/30-F-C-WGD"

### 2. **Description**
- **Field:** Product Description
- **Source:** Column "description"
- **Rule:** Clean and use as-is; include full technical description
- **Example:** "A-LINE BULBS 450 LUMENS A15 5W BASE E26 90CRI 2200/3000K SELECT FILAMENT CLEAR DIM TO WARM"

### 3. **Pricing - Tier 1 (Distributor Net)**
- **Field:** Unit Price
- **Source:** Column "Tier1"
- **Rule:** 
  - If value is numeric → use as-is (e.g., 3.3, 151, 216)
  - If value is "Unpublished" or blank → convert to **0**
  - Never use IMAP column; it is reference data only
- **Examples:** 
  - 3.3 → 3.3 ✓
  - "Unpublished" → 0 ✓
  - 0 → 0 ✓

### 4. **UPC (Universal Product Code)**
- **Field:** UPC
- **Source:** Column "UPC"
- **Rule:** 
  - If numeric → use as-is (strip leading zeros if present)
  - If blank or NaN → leave blank
  - If "NaN" text → leave blank
- **Example:** "192552005432"

### 5. **Product Group / Category**
- **Field:** Product Group
- **Source:** Column "productGroup"
- **Rule:** Extract primary category (first comma-separated value if multiple)
- **Example:** "A_LINE_BULBS" or "AREA_LIGHTS"

### 6. **Specification Sheet Link**
- **Field:** Spec Sheet URL
- **Source:** Column "SpecSheet"
- **Rule:** Extract full URL if present
- **Example:** "https://www.rablighting.com/specs/A15-5-E26-922/30-F-C-WGD.pdf"

### 7. **Product Image URL**
- **Field:** Product Image
- **Source:** Column "image"
- **Rule:** Extract full URL if present; verify it starts with "https://"
- **Example:** "https://www.rablighting.com/images/product/largePhoto/a15-5-e26-922-30-f-c-wgd.png"

### 8. **Product Line Drawing / Schematic**
- **Field:** Line Drawing URL
- **Source:** Column "lineDrawing"
- **Rule:** Extract full URL if present
- **Example:** "https://www.rablighting.com/images/product/largeLine/a15-5-e26-922-30-f-c-wgd-draw.png"

### 9. **Feature / Marketing Page**
- **Field:** Feature Page URL
- **Source:** Column "feature_page"
- **Rule:** Extract full URL if present
- **Example:** "https://www.rablighting.com/feature/decorative-filament-lamps"

### 10. **Technical Specifications**

Extract the following technical fields (leave blank if not applicable):

| Field | Source Column | Format | Notes |
|-------|---------------|--------|-------|
| Watts | `watts` | Numeric | Power consumption (e.g., 5, 100, 200) |
| Lamp Type | `lampInfo` | Text | LED, Incandescent, etc. |
| Driver Type | `driverInfo` | Text | Constant Current, Dimmable, etc. |
| Lumens | `lampLumens` | Numeric | Light output (e.g., 450, 10000) |
| Efficacy | `efficacy` | Numeric | Lumens per watt (e.g., 90) |
| Lamp Hours | `lampHours` | Numeric | Rated life in hours (e.g., 15000) |
| Finish | `finish` | Text | Color/surface (e.g., Bronze, Clear) |
| DLC Certified | `dlcType` | Text | Yes if dlcType has value, No if blank |
| DLC ID | `dlcId` | Text | Design Lights Consortium ID if available |
| Luna Certified | `lunaType` | Text | Yes if lunaType has value, No if blank |

### 11. **Voltage / Amperage Options**

Extract available voltage options (create separate rows if product supports multiple):

| Field | Source Column | Rule |
|-------|---------------|------|
| Voltage 120V Amps | `amps120` | Extract if not NaN |
| Voltage 208V Amps | `amps208` | Extract if not NaN |
| Voltage 240V Amps | `amps240` | Extract if not NaN |
| Voltage 277V Amps | `amps277` | Extract if not NaN |
| Voltage 347V Amps | `amps347` | Extract if not NaN |
| Input Watts | `inputWatts` | Nominal wattage |
| Input Voltage | `inputVoltage` | Nominal voltage (e.g., 120V, 120-277V) |

### 12. **Packaging Information**

| Field | Source Column | Format |
|-------|---------------|--------|
| Single Unit Qty | `Single_Qty` | Number per carton |
| Case Qty | `Case_Qty` | Units per case |
| Pallet Qty | `Pallet_Qty` | Total units per pallet |
| Weight (lbs) | `Single_Weight` | Numeric, decimals allowed |

### 13. **Commission Rate**
- **Field:** Commission Rate
- **Source:** RAB UPLOAD file, column "Commission Rate"
- **Rule:** Use 0.0 (no commissions for RAB)
- **Default:** 0.0

---

## Data Cleaning Rules

### General Cleaning:
1. **NaN, "NaN", blank values** → Leave as blank (empty cell), EXCEPT:
   - Tier1 "Unpublished" → Convert to **0**
   - Commission Rate blank → **0.0**

2. **URLs:** Verify all URLs start with "https://" and are complete

3. **Numeric fields:** Remove commas, keep decimals (e.g., 405.90 not 405,90)

4. **Text fields:** Trim leading/trailing spaces; preserve original capitalization

5. **Duplicate handling:** Each product name should appear once; if duplicates exist, keep first occurrence with pricing

---

## Output CSV Format

Create a single CSV file with the following columns (in order):

```
factoryPartNumber,
manufacturer,
description,
unitPrice,
commissionRate,
upc,
productGroup,
specSheetUrl,
productImageUrl,
lineDrawingUrl,
featurePageUrl,
watts,
lampType,
driverType,
lumensOutput,
efficacy,
lampHours,
finish,
dlcCertified,
dlcId,
lunaCertified,
voltage120vAmps,
voltage208vAmps,
voltage240vAmps,
voltage277vAmps,
voltage347vAmps,
inputWatts,
inputVoltage,
singleUnitQty,
caseQty,
palletQty,
weight
```

---

## Validation Before Output

1. **Row count:** Total rows should be 14,978 (matching RAB PRODUCT DATA sheet)
2. **Price validation:** No negative prices; "Unpublished" → 0
3. **URL validation:** All URLs complete and start with https://
4. **Unique products:** No duplicate factoryPartNumber values
5. **Tier1 coverage:** 
   - Published prices: ~10,966 products with numeric values
   - Unpublished: ~4,012 products with value 0
   - Total: 14,978

---

## Manufacturer Info
- **Manufacturer Name:** RAB Lighting
- **Data Period:** December 2025
- **Pricing Tier:** Tier 1 (Distributor Net)
- **Commission:** None (0%)

---

## Special Notes

- **IMAP Column (Reference Only):** Do NOT use IMAP (Manufacturer's Suggested Retail) as the primary price. Use Tier1 only.
- **Unpublished Strategy:** Products marked "Unpublished" represent variants under development or with pending pricing. Mark as 0 and include in upload.
- **Voltage Variants:** Some products support multiple voltage inputs (120V, 208V, 240V, 277V, 347V). If separate amperage is listed for each voltage, create a note or use the applicable voltage combination for that SKU.
- **Related Links:** All URLs (spec sheets, images, drawings) should be preserved to enable Flow document linking and auto-population of product specs.

---

## Example Output Row

```
A15-5-E26-922/30-F-C-WGD,RAB Lighting,"A-LINE BULBS 450 LUMENS A15 5W BASE E26 90CRI 2200/3000K SELECT FILAMENT CLEAR DIM TO WARM",3.3,0.0,192552005432,A_LINE_BULBS,https://www.rablighting.com/specs/A15-5-E26-922/30-F-C-WGD.pdf,https://www.rablighting.com/images/product/largePhoto/a15-5-e26-922-30-f-c-wgd.png,https://www.rablighting.com/images/product/largeLine/a15-5-e26-922-30-f-c-wgd-draw.png,,5,LED,Constant Current,450,90,15000,Clear,No,,,0.06A,,,,,5,120V,1.0,12.0,1620.0,0.1
```

---

## Process Summary

1. Read "RAB PRODUCT DATA - DECEMBER 2025 - IMAP+TIER1.xlsx" (sheet: "product")
2. Extract all columns per rules above
3. Convert "Unpublished" → 0 in Tier1 column
4. Clean and validate data
5. Output single CSV file with 14,978 rows + header
6. Verify row counts and pricing coverage before delivery
