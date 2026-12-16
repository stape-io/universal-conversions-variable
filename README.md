# Universal Conversions Variable for Google Tag Manager Web Container

The **Universal Conversions Variable for Google Tag Manager Web container** turns an array of products into the parameters that each advertising or analytics platform expects, such as the product array, the list of Product IDs, the total value or the number of items.

It currently supports the following platforms:

- Meta Pixel / Conversions API
- Google Analytics 4
- TikTok Pixel / Events API
- X (Twitter) Pixel / Conversion API
- Microsoft Advertising UET
- Klaviyo Onsite Tracking
- Snapchat Pixel
- Google Ads Offline Conversions
- Pinterest Tag
- Rakuten Advertising
- Criteo OneTag
- Reddit Pixel
- OpenAI (ChatGPT Ads) Measurement Pixel
- Generic, for any other destination (returns the items with the rebuilt Product ID, or an array of Product IDs)

## How to use

1. Choose the **Platform** and the **Parameter to return**. Each variable returns one parameter, so create one variable per parameter.
2. Fill the **Input Array** with an array of product objects, such as a Data Layer Variable that reads `ecommerce.items`. If the site pushes GA4 ecommerce events, check **Use GA4 ecommerce items from the Data Layer** instead.
3. In **Input Array Keys**, enter the name of each key in the product objects, e.g. `item_id` or `price`. Only the keys that the chosen parameter needs are shown.
4. Use the variable in the matching field of the platform's tag.

Total values are the sum of price × quantity. Discounts are not included, so calculated totals are not recommended for purchase events. In total values and item counts, an item with no quantity counts as 1.

### GA4 items

**Use GA4 ecommerce items from the Data Layer** reads `ecommerce.items` instead of the Input Array. It uses the keys `item_id`, `item_name`, `price`, `quantity` and `item_category`, so the fields for those keys are hidden. If the output needs a currency, it is taken from the item's `currency` or from `ecommerce.currency`.

**Ignore recursive merges (Data Layer Version 1)** controls how the Data Layer is read:

- **On (default)**: the variable reads `ecommerce` from the latest push that included it. Items from earlier pushes are never mixed in.
- **Off**: the variable reads the merged Data Layer (Version 2), as a Data Layer Variable does by default. Push `{ecommerce: null}` before each ecommerce event, or items from an earlier event can be mixed into the current one.

### Other options

- **Use an additional Product ID Key** reads the Product ID from a second key first. The Product ID Key is used when the item has no value there.
- **Format Product ID in Shopify Product Feed format** returns `shopify_{Market Code}_{Product ID}_{Variant ID}` when the item has both IDs. For stores with several markets, or for other formats, use the [Item ID Builder](#item-id-builder) instead.
- **Additional/Optional Parameters** adds other item keys, such as a brand or a variant, to each output item. The section is shown only for the parameters that support it.
- **Return stringified JSON**, in **Output Formatting Options**, returns the output as a JSON string.

## Item ID Builder

The Item ID Builder replaces the Product ID of each item with text built from a pattern. Use it when the IDs in the ecommerce data differ from the IDs in a product feed. For example, Shopify feeds in Google Merchant Center use the format `shopify_<market>_<product>_<variant>`.

It works with every platform, and its section is shown only for the parameters that contain Product IDs.

### Setup

1. In the **Item ID Builder** section, check **Build Product ID from a pattern**.
2. Write the **ID Pattern**. A name in curly braces is a token, e.g. `{item_id}`. All other text is copied as written.
3. If needed, define tokens in **Pattern Variables**, or fill one token from a hostname lookup table.
4. Choose what happens when a token has no value.

### Token values

The name of a token decides where its value comes from. The first match in this list is used:

1. `{id}` is the original Product ID, read with the Product ID Key (or the Additional Product ID Key, if enabled). The name `id` is reserved, so Pattern Variables don't accept it.
2. The **Token Name** of the hostname lookup gives the value found in the lookup table.
3. A **Pattern Variables** row with the same Token Name gives the text or GTM variable in its Value column when the Source is **Value**. When the Source is **Item key**, the Value column holds the name of the item key to read.
4. Any other name is read as an item key. A dot reads a nested key: `{dimensions.size}` reads `size` inside `dimensions`.

If the matching source has no value, the token counts as missing, and the rest of the list is not tried. A pattern with no tokens is treated the same way. The rebuilt ID is always a string.

### Options

- **Fill a token from a hostname lookup table** is for stores with one domain per market.
  - The hostname of the current page is looked up. To use another one, enter a hostname or a URL in **Hostname (optional)**.
  - Upper and lower case, and a leading `www.`, make no difference.
  - **Default Value** is used when no row matches, or when the matching row has no Token Value.
- **Strip Shopify GID prefixes**, on by default, turns `gid://shopify/ProductVariant/9002` into `9002`. It also applies to an original Product ID that is kept because a token is missing.
- **If a token is missing or empty** either keeps the original Product ID or tries a **Fallback ID Pattern**. If the fallback pattern also has a missing token, the original Product ID is kept.

### Example

A Shopify store sells in France on `www.example.fr` and in Italy on `example.it`. Its Merchant Center feeds use IDs like `shopify_FR_501_9002`. The variable has these settings:

| Field | Value |
| --- | --- |
| Use GA4 ecommerce items from the Data Layer | checked |
| ID Pattern | `shopify_{market}_{item_id}_{variant}` |
| Pattern Variables | Token Name `variant`, Source **Item key**, Value `item_variant` |
| Hostname lookup | Token Name `market`, rows `example.fr` = `FR` and `example.it` = `IT` |
| If a token is missing or empty | **Use a fallback pattern**: `shopify_{market}_{item_id}` |

A purchase on `https://www.example.fr/checkout` has these items:

```json
[
  { "item_id": "501", "item_variant": "gid://shopify/ProductVariant/9002", "price": 25 },
  { "item_id": "502", "price": 40 }
]
```

The second item has no `item_variant`, so the fallback pattern builds its ID. The output depends on the parameter to return:

- **Generic**, **items** returns the same items, with `item_id` set to `shopify_FR_501_9002` and `shopify_FR_502`.
- **Generic**, **ids** and **Meta**, **content_ids** return `["shopify_FR_501_9002", "shopify_FR_502"]`.

### Recipes

- **GA4 items with feed IDs.** Choose **Generic**, return **items** and check **Use GA4 ecommerce items from the Data Layer**. Then send the variable as the `items` parameter of the GA4 event tag.
- **Same prefix for every ID.** The pattern `EU-{id}` turns `501` into `EU-501`. No Pattern Variables are needed.
- **Market pushed to the Data Layer.** Instead of the hostname lookup, add a Pattern Variables row with Token Name `market`, Source **Value** and Value `{{DLV - market}}`.
- **Meta catalog matching.** Choose **Meta** and return **content_ids** or **contents**, with the same builder settings in both variables.

## Credits

The Item ID Builder is based on an idea by **Viktor Sennton**, Senior Paid Media & Measurement Specialist at AdRelevance. It was one of the winning ideas of the Stape Relay 2026 GTM Templates Competition.

## Open Source

The **Universal Conversions Variable for Web GTM** is developed and maintained by [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🟢 [Listed](https://tagmanager.google.com/gallery/#/owners/stape-io/templates/universal-conversions-variable)
