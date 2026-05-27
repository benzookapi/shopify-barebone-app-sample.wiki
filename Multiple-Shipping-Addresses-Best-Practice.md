Shopify's standard checkout is designed around `1 order = 1 delivery address`. Use cases such as gifts, get-well gifts, and B2B bulk purchases, where a buyer wants to ship items to multiple addresses in a single purchase flow, are not covered by one official native Shopify feature. Some kind of workaround is required.

This page summarizes four realistic approaches and links to related sample code and demos in this repository.

## 1. Overview of the four approaches

### A. Draft Order method

```note
[Customer]
  -> [Shipping address input UI]
  -> [Draft Order API]
  -> [Invoice URL]
  -> [Standard Checkout with locked shipping address]
  -> [Payment]
```

Create a Draft Order server-side after collecting delivery addresses in a custom UI, then redirect the customer to the draft order invoice URL.

- [Shopify docs: DraftOrder object](https://shopify.dev/docs/api/admin-graphql/latest/objects/DraftOrder)
- [Shopify docs: draftOrderCreate](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderCreate)
- [Shopify docs: draftOrderInvoiceSend](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderInvoiceSend)
- [Shopify docs: draftOrderComplete](https://shopify.dev/docs/api/admin-graphql/latest/mutations/draftOrderComplete)
- [Shopify docs: REST DraftOrder resource](https://shopify.dev/docs/api/admin-rest/latest/resources/draftorder)

### B. Checkout split method

```note
[Customer]
  -> [Checkout for delivery address 1] -> [Payment 1]
  -> [Checkout for delivery address 2] -> [Payment 2]
  -> [Checkout for delivery address N] -> [Payment N]
```

Create a separate cart or checkout for each delivery address, then let the customer complete payment separately for each destination.

- [Demo: Clone a checkout from upsell using Storefront API and set a blacklisted IP address](Home#clone-a-checkout-from-upsell-using-storefront-api-and-set-an-blacklisted-ip-address)
- [Demo: Cart creation with a public token in a plain HTML page](Home#cart-creation-with-a-public-token-in-a-plain-html-page)
- [Shopify docs: Storefront API overview](https://shopify.dev/docs/api/storefront/latest)
- [Shopify docs: Cart object](https://shopify.dev/docs/api/storefront/latest/objects/Cart)
- [Shopify docs: cartCreate](https://shopify.dev/docs/api/storefront/latest/mutations/cartCreate)
- [Shopify docs: cartBuyerIdentityUpdate](https://shopify.dev/docs/api/storefront/latest/mutations/cartBuyerIdentityUpdate)
- [Shopify docs: Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions/latest)
- [Shopify docs: Storefront API from Checkout UI Extension](https://shopify.dev/docs/api/checkout-ui-extensions/latest/target-apis/platform-apis/storefront-api)
- [Shopify docs: Link component](https://shopify.dev/docs/api/checkout-ui-extensions/latest/web-components/actions/link)
- [Source: Checkout UI Extension upsell](../blob/main/extensions/my-checkout-ui-ext/src/Upsell.jsx)
- [Source: Checkout UI Extension config](../blob/main/extensions/my-checkout-ui-ext/shopify.extension.toml)
- [Source: Plain Storefront API sample](../blob/main/views/storefront.html)
- [Source: Storefront API embedded app page](../blob/main/frontend/src/pages/Storefront.jsx)
- [Source: Storefront API routes](../blob/main/app.js)

### C. Cart Attributes + shipment segmentation method

```note
[Customer]
  -> [Standard Checkout for one primary delivery address]
  -> [One order / one payment]
                    |
                    v
        [Merchant or 3PL splits the shipment]
```

Process the transaction as one order and one payment, while embedding per-item or per-address delivery instructions in line item properties or cart attributes. The merchant or 3PL then splits the shipment after order creation.

- [Demo: Set cart attributes in checkout in combination with Liquid and JavaScript in theme](Home#set-cart-attributes-in-checkout-in-combination-with-liquid-and-javascript-in-theme)
- [Demo: Line item properties, and Cart notes and attributes insertion without touching the original theme Liquid](Home#line-item-properties-and-cart-notes-and-attributes-insertion-without-touching-the-original-theme-liquid)
- [Shopify docs: cartAttributesUpdate](https://shopify.dev/docs/api/storefront/latest/mutations/cartAttributesUpdate)
- [Shopify docs: Product template overview](https://shopify.dev/docs/storefronts/themes/architecture/templates/product/overview)
- [Shopify docs: Cart notes and attributes](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart#support-cart-notes-and-attributes)
- [Shopify docs: Checkout UI Extension Attributes API](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/attributes)
- [Source: Theme app block](../blob/main/extensions/my-theme-app-ext/blocks/app-block.liquid)
- [Source: Checkout UI Extension upsell](../blob/main/extensions/my-checkout-ui-ext/src/Upsell.jsx)

### D. Multi-shipping third-party apps

```note
[Customer]
  -> [Third-party multi-shipping app UI]
  -> [App-managed implementation]
  -> [Checkout or checkouts]
```

Install a multiple-address shipping app from the Shopify App Store. Many apps internally use a variation of Draft Orders or split checkouts.

- [Shopify App Store search: multiple address shipping](https://apps.shopify.com/search?q=multiple%20address%20shipping)

## 2. Approach comparison

| Perspective | A. Draft Order | B. Checkout Split | C. Cart Attributes Segmentation | D. Third-party App |
|---|---|---|---|---|
| Customer payment count | One payment | Payment per address | One payment | Depends on app |
| Checkout UI naturalness | Medium | High | High | Depends on app |
| Shipping cost accuracy | High if implemented server-side | High | Low to medium | Depends on app |
| Tax accuracy | High if implemented server-side | High | Low to medium | Depends on app |
| Checkout Extensibility fit | Limited | High | High | Depends on app |
| Inventory timing | Batch | Per checkout | Batch | Depends on app |
| Merchant shipping operations | Custom setup required | Standard `1 order = 1 shipment` | Custom splitting required | Depends on app |
| 3PL collaboration | Medium | High | Low unless custom 3PL is available | Depends on app |
| Implementation cost | Medium | Medium | High | Low |
| Vendor lock-in | None | None | None | Possible |
| Customer confusion risk | High | Medium | Low | Medium |

## 3. Selection guide

| Requirement | Recommended approach |
|---|---|
| One payment is mandatory | A or C |
| Clean standard checkout UX is the priority | B |
| Accurate shipping and tax per address is mandatory | B |
| Standard fulfillment and 3PL compatibility matter | A or B |
| Merchant or 3PL can perform custom shipment splitting | C |
| Lowest initial cost or prototype first | D |

## 4. Merchant agreement checklist

Whichever approach is selected, agree with the merchant on these points before implementation:

- Shopify does not currently provide a perfect native multi-shipping-address checkout flow.
- Workarounds may be affected by future Shopify checkout or UI wording changes.
- Option A can show locked-address wording in checkout.
- Option B creates multiple payments and multiple orders.
- Option C requires custom shipping operations and may not fit Shopify Shipping or standard fulfillment flows.
- Third-party apps can reduce implementation cost but introduce app dependency.

## 5. Recommended scenarios

### Scenario 0. Prototype first

Use **D. Third-party app** when the merchant only wants to test the customer experience at the lowest possible cost.

### Scenario 1. One payment is mandatory

Use **A. Draft Order** when payment must be consolidated and the merchant can explain the locked shipping address wording before checkout.

### Scenario 2. Clean checkout UX and accurate calculation are the priority

Use **B. Checkout Split** when the merchant accepts separate payments and separate orders for each delivery address.

### Scenario 3. One payment and complete shipping control are required

Use **C. Cart Attributes + Shipment Segmentation** only when the merchant has custom fulfillment operations or a 3PL that can read additional order data and split shipments.

## 6. Potential samples to add

This repository already has useful samples for Option B and Option C. The most useful missing samples would be:

- Draft Order multi-shipping proof of concept using `draftOrderCreate` and `invoiceUrl`.
- Checkout UI Extension address collection UI that writes structured delivery instructions to cart attributes.
- Order webhook sample that reads cart attributes or line item properties and sends shipment-splitting data to an external 3PL.