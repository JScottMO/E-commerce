# E-commerce

Tools behind the product catalog for OpenHarvest.io and Growvist.com. Products are managed in Notion and listed on the website, Etsy, eBay and Tindie.

## What's here

| File | What it does |
|---|---|
| `index.html` | DYMO label page: product name, Code 128 barcode of the SKU, and the SKU. Opened from the **Print Label** link in Notion. |
| `notion/formulas.md` | The Notion formulas for Print Label, platform prices and margin. |
| `notion/schema.md` | The Products and 3D Designs database layouts. |

## Workflow

1. Develop the product and enter it in the Notion **Products** database, linking its **3D Design** if it has one.
2. Set **Status** to **Ready for Catalog**.
3. The product is listed on the website and on marketplaces. Etsy and eBay use the marked-up price; Tindie and the website use Base Price.
4. Record the listing URLs and set **Status** to **Listed**.

## Label printing

### Setup (one time)

1. In this repo go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save. After a minute the page is live at `https://<your-username>.github.io/E-commerce/`.
2. In Notion, add a Formula property called **Print Label** to Products and paste the formula from `notion/formulas.md`, using that address.

### Printing

Click **🖨️ Print Label** on a product row. The label page opens and shows the print dialog. Each time:

- **Printer:** your DYMO
- **Paper size:** the label loaded in the printer
- **Margins:** None

The menu at the top of the page switches label size and is remembered on that computer.

| Label | Size |
|---|---|
| 30252 Address (default) | 3½" × 1⅛" |
| 30336 Small Multipurpose | 2⅛" × 1" |
| 30334 Medium Multipurpose | 2¼" × 1¼" |
| 30321 Large Address | 3½" × 1.4" |
| 30256 Shipping | 4" × 2⅛" |

### Link parameters

| Parameter | Required | Example |
|---|---|---|
| `sku` | Yes | `PROD-25` |
| `name` | No | `Pipe Jig for 3 Inch PVC Pipes (Pair)` |
| `size` | No | `30336` |
| `print` | No | `0` to skip opening the print dialog |

Test link: `?sku=PROD-25&name=Test%20Product&print=0`
