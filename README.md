# Universal Conversions Variable for Google Tag Manager Web Container

The **Universal Conversions Variable for Google Tag Manager Web container** allows you to map multiple parameters into the formats required by platform destinations (Meta, TikTok, GA4, Reddit, etc.), such as:
- **product** array
- **value**
- **item count**
- etc.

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
- Generic (returns the items with a rebuilt Product ID, or a flat ID array)

## Input Array and Keys

- **Input Array**: an array of product objects, such as a Data Layer Variable that reads `ecommerce.items`.
- **Use GA4 ecommerce items from the Data Layer**: reads `ecommerce.items` from the Data Layer instead of the Input Array and uses the GA4 item keys (`item_id`, `item_name`, `price`, `quantity` and `item_category`), so the key fields are hidden. The OpenAI outputs take the currency from the item's `currency` or from `ecommerce.currency`.
  - **Ignore recursive merges (Data Layer Version 1)**, on by default: reads `ecommerce` as set by the latest Data Layer push that included it, so items from an earlier event are never mixed into the current one. Turn it off to read the merged Data Layer (Version 2), like a Data Layer Variable does by default. With it off, push `{ecommerce: null}` before each ecommerce event, or the items of an earlier event can be mixed in.
- **Input Array Keys** shows only the keys that the selected output reads. For example, Meta **content_ids [ ]** needs only the Product ID Key, and **value** needs only the Price and Quantity Keys.
- **Output Formatting Options**: **Return stringified JSON** returns the output as a JSON string.

TikTok **content_ids [ ]** returns the Product IDs as strings and leaves out items without an ID. TikTok **contents [ { } ]** also accepts **Additional/Optional Parameters**.

## Microsoft Advertising UET

Pick **Microsoft Advertising UET** as the Platform to fill the Event Parameters of the [Microsoft UET Pixel tag by Stape](https://github.com/stape-io/microsoft-uet-pixel-tag) or of the native UET tag:

- **items [ { } ]**: an array of `{ id, name, price, quantity }`. The `id` and `name` are strings, `price` is a number and `quantity` is an integer (1 when the item has no quantity). Use it for the **Items** parameter.
- **ecomm_prodid [ ]**: an array of Product IDs as strings (items without an ID are left out), for the **Ecomm Product ID(s)** parameter (dynamic remarketing).
- **revenue_value / ecomm_totalvalue**: the sum of price × quantity, for the **Revenue Value** and **Ecomm Total Value** parameters.

To send other item keys, such as `brand`, `category` or `variant`, add them in **Additional/Optional Parameters**. The Item ID Builder also applies to the Microsoft outputs.

## Item ID Builder

The Item ID Builder replaces the Product ID of each item with text built from a pattern, before the variable formats the items for the chosen platform. Every platform output uses the new ID. Use it when the IDs in the ecommerce data differ from the IDs in a product feed, such as the `shopify_<market>_<product>_<variant>` format of Shopify feeds in Google Merchant Center.

### Setup

1. In the **Item ID Builder** section, check **Build Product ID from a pattern**.
2. Write the **ID Pattern**. A name in curly braces is a token, e.g. `{item_id}`. Other text is copied as written, and so are braces with no name in them.
3. If needed, define tokens in **Pattern Variables**, fill one token from a hostname table, and choose what happens when a token has no value.

### Token values

Each token takes the first value found in this list:

1. `{id}`: the original Product ID, read with the Product ID Key (or the Additional Product ID Key, if enabled). The name `id` is reserved, so Pattern Variables don't accept it.
2. The hostname lookup value, when the token is the lookup's **Token Name**.
3. The **Pattern Variables** row with the same Token Name. Source **Value** gives the text or GTM variable of the Value column. Source **Item key** reads the item key named in the Value column.
4. The item key with the same name. A dot reads a nested key: `{dimensions.size}` reads `size` inside `dimensions`.

The rebuilt ID is always a string. A pattern with no token is ignored, as if a token were missing.

### Options

- **Hostname lookup** fills one token from a table of hostnames, for stores with one domain per market. The hostname is the one of the current page, unless the optional **Hostname** field holds a hostname or a URL. Hostnames match regardless of case and of a leading `www.`. **Default Value** is used when no row matches, or when the matching row has no Token Value.
- **Strip Shopify GID prefixes** is on by default: `gid://shopify/ProductVariant/9002` becomes `9002`. This also applies to an original Product ID that is kept because a token is missing.
- **If a token is missing or empty**: keep the original Product ID, or use a **Fallback ID Pattern**. When a token of the fallback pattern is also missing, the original Product ID is kept.

### Example

A Shopify store sells in France on `www.example.fr` and in Italy on `example.it`. Its Merchant Center feeds use IDs like `shopify_FR_501_9002`. The variable is set up with:

- Input Array `{{DLV - ecommerce.items}}`, Product ID Key `item_id`.
- ID Pattern `shopify_{market}_{item_id}_{variant}`.
- Pattern Variables: `variant`, Source **Item key**, Value `item_variant`.
- Hostname lookup: Token Name `market`, rows `example.fr` = `FR` and `example.it` = `IT`.
- If a token is missing or empty: **Use a fallback pattern**, `shopify_{market}_{item_id}`.

A purchase on `https://www.example.fr/checkout` has these items:

```json
[
  { "item_id": "501", "item_variant": "gid://shopify/ProductVariant/9002", "price": 25 },
  { "item_id": "502", "price": 40 }
]
```

- Platform **Generic**, return **items**, gives the same items with `item_id` set to `shopify_FR_501_9002` and `shopify_FR_502`. The second item has no `item_variant`, so the fallback pattern builds its ID.
- Platform **Generic**, return **ids**, or Platform **Meta**, return **content_ids**, gives `["shopify_FR_501_9002", "shopify_FR_502"]`.

### Recipes

- **GA4 items with feed IDs**: set Platform **Generic**, return **items**, with the dataLayer `ecommerce.items` as the Input Array, and send the variable as the `items` parameter of the GA4 event tag.
- **Same prefix for every ID**: pattern `EU-{id}` turns `501` into `EU-501`. No Pattern Variables are needed.
- **Market pushed to the dataLayer**: a Pattern Variables row `market`, Source **Value**, Value `{{DLV - market}}`, instead of the hostname lookup.
- **Meta catalog matching**: Platform **Meta**, return **content_ids** or **contents**, with the same builder settings.

## Credits

The Item ID Builder was built from an idea by **Viktor Sennton**, Senior Paid Media & Measurement Specialist at AdRelevance, one of the winning ideas of the Stape Relay 2026 GTM Templates Competition.

## Open Source

The **Universal Conversions Variable for Web GTM** is developed and maintained by [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🟢 [Listed](https://tagmanager.google.com/gallery/#/owners/stape-io/templates/universal-conversions-variable)
