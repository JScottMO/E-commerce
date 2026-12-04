# Notion formulas

Paste these into **Formula** properties in the **Products** database.

## Print Label

Opens the label page for the product. Replace `YOUR-SITE-URL` with the GitHub Pages address, for example `https://jscottmo.github.io/E-commerce/`.

`SKU` is a Unique ID property with the prefix `PROD`. In a formula, a Unique ID gives only its number, so the formula adds the prefix back. If you change the prefix in Notion, change it here too.

```
link("🖨️ Print Label",
  "https://YOUR-SITE-URL/?sku=PROD-" + format(prop("SKU")) + "&name=" +
  replaceAll(replaceAll(replaceAll(replaceAll(replaceAll(replaceAll(
    prop("Product Name"), "%", "%25"), " ", "%20"), "&", "%26"), "#", "%23"), "\+", "%2B"), "\"", "%22"))
```

The `replaceAll` calls encode characters that would otherwise break the link (`%`, spaces, `&`, `#`, `+`, `"`). Without the space one, the name can be cut off at its first space.

Optional: add `+ "&size=30336"` before the closing parenthesis of `link(...)` to force a label size. Otherwise the page uses the last size picked on that computer (default 30252).

## Etsy Price / eBay Price

Base Price plus Marketplace Markup (15% if blank), rounded up to the next whole dollar, minus one cent ($14 → $16.99).

```
if(empty(prop("Base Price")), toNumber(""),
  ceil(prop("Base Price") * (1 + if(empty(prop("Marketplace Markup")), 0.15, prop("Marketplace Markup")))) - 0.01)
```

## Tindie Price

```
prop("Base Price")
```

## Margin

Shown as a fraction (0.42 = 42%). Set the formula's number format to Percent in Notion.

```
if(empty(prop("Base Price")) or empty(prop("Cost")), toNumber(""),
  round((prop("Base Price") - prop("Cost")) / prop("Base Price") * 100) / 100)
```
