This document describes about how [Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions) get loaded and work in browsers as [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API), which helps you to integrate them effectively and avoid pitfalls of unexpected issues.

## 1. Resources
- [Shopify developer site resources](https://shopify.dev/docs/api/checkout-ui-extensions#resources)
- [Remote UI repository](https://github.com/Shopify/remote-dom/tree/remote-ui) (used by the extension internally)
- [This sample app's code](../tree/main/extensions/my-checkout-ui-ext-2)

## 2. How Checkout UI Extensions work inside browsers
Let's have a look at [this demo]() with [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) that accepts discount codes in [cart attributes](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart#support-cart-notes-and-attributes) to apply to checkout and change the code in checkout to put back to the cart attribute again, which means buyers can set discount codes in cart and checkout both. This demo also renders the metafields of shop and line item products used by [this demo](../wiki#provide-the-same-upsell-and-review-as-post-purchase-with-ip-address-blocking) and outputs many same console log lines and shows the same code as a part of  Web Worker in buyer's browser, which gives you a hint of understanding how Checkout UI Extensions work inside.












test

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Adding GANTT diagram to mermaid
excludes weekdays 2014-01-10

section A section
Completed task            :done,    des1, 2014-01-06,2014-01-08
Active task               :active,  des2, 2014-01-09, 3d
Future task               :         des3, after des2, 5d
Future task2               :         des4, after des3, 5d
```