# Notion database schema

Both databases live under the **Databases** page, with linked views on **All Products**.

## Products

| Property | Type | Notes |
|---|---|---|
| Product Name | Title | |
| SKU | Unique ID | Prefix `PROD` |
| Status | Status | Idea → In Development → Ready for Photos → **Ready for Catalog** → Listed → Retired |
| Description | Text | Customer-facing listing text |
| Category | Select | Pipe Vertical Systems, Pipe Horizontal Systems, Tools, Supplies, Desktop Hydroponic, Germination, College Pots, WaterBird Pots, Maker Pots, Display |
| Brand / Store | Select | OpenHarvest.io, Growvist.com |
| Photos | Files | |
| Cost | Number ($) | Materials + print/labor per unit |
| Base Price | Number ($) | Own website price; also Tindie |
| Marketplace Markup | Number (%) | Etsy/eBay markup; blank = 15% |
| Etsy Price / eBay Price / Tindie Price | Formula | See `formulas.md` |
| Margin | Formula | See `formulas.md` |
| Stripe Payment Link | URL | |
| Sales Channels | Multi-select | Website, Etsy, eBay, Tindie, Amazon Handmade, In Person |
| Website URL / Etsy Listing URL / eBay Listing URL / Tindie Listing URL | URL | Filled in once listed |
| Available Stock | Number | |
| Made to Order | Checkbox | |
| Weight (oz) | Number | Packed shipping weight |
| Dimensions | Text | Packed L × W × H |
| Listing Tags | Text | Comma-separated (Etsy allows 13) |
| Last Listed | Date | |
| Internal Notes | Text | |
| 3D Design | Relation → 3D Designs | Optional, one design per product |
| Material | Rollup | From the linked 3D Design |
| Print Label | Formula | See `formulas.md` |

Views on All Products: **All Products** (table), **Ready for Catalog** (filtered table, the listing queue), **Pipeline** (board by Status).

## 3D Designs

| Property | Type | Notes |
|---|---|---|
| Design Name | Title | |
| Design Status | Select | Concept, Prototyping, Final, Archived |
| Product | Relation → Products | Other side of 3D Design |
| Tinkercad Link / Thangs Link / Other Source Link | URL | |
| Design Files | Files | STL / 3MF / STEP |
| Material | Select | PLA, PETG, TPU, ASA, ABS, Resin |
| Print Time (hrs) | Number | |
| Filament (g) | Number | |
| Print Settings | Text | Layer height, infill, supports, orientation |
| License | Select | Private, CC BY, CC BY-SA, CC BY-NC, CC BY-NC-SA |
| Notes | Text | |
