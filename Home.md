# [Session Token (ID Token)](https://shopify.dev/docs/apps/auth/oauth/session-tokens)

## Basic usage of Session Token (ID Token)
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263045611-007a5cd3-8e54-40c9-acff-e92fac816f95.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231201T052613Z&X-Amz-Expires=300&X-Amz-Signature=266c638a5b4e0bbea5d2cc9054662135136848bfaf7030d1194775a52365e84f&X-Amz-SignedHeaders=host&actor_id=899580&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/app-bridge-library/reference/id-token)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample%20sessiontoken&type=code)

## For external service connection
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263046601-f8d28235-484a-4bf9-984d-30754a9289a9.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231201T052707Z&X-Amz-Expires=300&X-Amz-Signature=5a510227898f984afe22ff2347efc102facfec88fc2d558fccd8cbec7e733f6b&X-Amz-SignedHeaders=host&actor_id=899580&key_id=0&repo_id=586176785)
- [Dev. doc](https://openid.net/specs/openid-connect-core-1_0.html#IDToken%5C)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample%20mocklogin&type=code)

## Non embedded apps cannot use App Bridge or Session Token, so should render the external page with your own JWT
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/266449380-46009354-310e-4adf-b61f-4dc377ba6741.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231201T052734Z&X-Amz-Expires=300&X-Amz-Signature=6922a50b87d2e2952cbf165adec4721b361d0943eb1d807bacfff7cc36705e09&X-Amz-SignedHeaders=host&actor_id=899580&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/apps/store/security/iframe-protection#apps-that-arent-embedded)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample%20mocklogin&type=code)
### How to link a Shopify shop to an user of your external service
1. In the login page, you should send the JWT with the shop name during the login process (your own JWT should be **encoded with the app secret** as Session Token does which prevents from fraud token insertion by others).
2. If the user login successfully or the user is already logged-in, store the shop name in your database with the logged-in user ID.
3. At the next time that the user is already logged-in or log in again, your service already has (know) the record of the ID and shop, and the user no longer needs to go to the Shopify app page.
4. For publishing your app, this approach to limit the connecting point of your service and Shopify shops to the initial process of install is mandatory (see [the guideline](https://shopify.dev/docs/apps/store/requirements#2-installation-and-setup)).
5. Note that if your app is non embedded one, you can't get [Built for Shopify](https://shopify.dev/docs/apps/store/built-for-shopify/criteria) badge.

# [Admin Link](https://shopify.dev/docs/apps/admin/admin-links/getting-started)

## External page protection and link to selected data
[Demo](https://github-production-user-asset-6210df.s3.amazonaws.com/899580/263047737-f6666a82-4509-42d6-8932-40d8bbd7b173.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20231201%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231201T052758Z&X-Amz-Expires=300&X-Amz-Signature=b1348a3b3eef18c4d5d5081a0dbbeb03a8a4fb0d004a2a0643726ecdf5c0a421&X-Amz-SignedHeaders=host&actor_id=899580&key_id=0&repo_id=586176785)
- [Dev. doc](https://shopify.dev/docs/api/app-bridge/previous-versions/app-bridge-from-npm/app-setup)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+adminlink&type=code)

# [Theme App Extension](https://shopify.dev/docs/apps/online-store/theme-app-extensions)

## Theme editor and storefront working with App proxies
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/835b29fe-80ac-459e-ba01-b12d9afacac9)
- [Dev. doc](https://shopify.dev/docs/apps/online-store/app-proxies)
- [Get the code](../blob/main/extensions/my-theme-app-ext/blocks/app-embed-block.liquid)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+/appproxy&type=code)

## Line item properties, and Cart notes and attributes insertion without touching the original theme Liquid
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/f1fb93b5-34da-4440-b10a-fe8ad28d6c68)
- [Dev. doc](https://shopify.dev/docs/themes/architecture/templates/product#line-item-properties)
- [Get the code](../blob/main/extensions/my-theme-app-ext/blocks/app-block.liquid)

# [Function for Discount](https://shopify.dev/docs/api/functions/reference/order-discounts)

## Automatic discount working with customer metafields
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/cf6f9437-6dfa-4e43-a310-3dcbac7f1bc4)
- [Dev. doc](https://shopify.dev/docs/api/functions/reference/order-discounts/graphql)
- [Get the code](../blob/main/extensions/my-function-discount-ext)

# [Function for Shipping](https://shopify.dev/docs/api/functions/reference/delivery-customization)

## Shipping rate filtering by input zip code
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/308e5f95-3b64-4d62-8622-7f9d84645cf8)
- [Dev. doc](https://shopify.dev/docs/api/functions/reference/delivery-customization/graphql)
- [Get the code](../blob/main/extensions/my-function-shipping-ext)

# [Function for Payment](https://shopify.dev/docs/api/functions/reference/payment-customization)

## Payment method filtering by selected shipping rate
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/74995663-a9e1-4b45-b1e7-34fef134e36f)
- [Dev. doc](https://shopify.dev/docs/api/functions/reference/payment-customization/graphql)
- [Get the code](../blob/main/extensions/my-function-payment-ext)

# [Web Pixels](https://shopify.dev/docs/apps/marketing/pixels)

## Sending checkout events to GA4 through their API
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/d7c18ab7-e834-43d0-8c2f-31227ffea098)
- [Dev. doc](https://shopify.dev/docs/api/pixels/customer-events)
- [Get the code](../blob/main/extensions/my-web-pixel-ext)

# [Post-purchase](https://shopify.dev/docs/apps/checkout/product-offers/post-purchase)

## Upsell products set in each metafield and get the shop review score in the post-purchase flow
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/b7fd321e-0035-4e61-ba4a-7ca04657c26a)
- [Dev. doc](https://shopify.dev/docs/apps/checkout/product-offers/post-purchase/getting-started)
- [Get the code](../blob/main/extensions/my-post-purchase-ext)

# [Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions)

## Provide the same upsell and review as post-purchase with IP address blocking
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/cef62252-bdbf-4774-8588-48430414384e)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/checkoutapi)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Clone a checkout from upsell using Storefront API and set an blacklisted IP address
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/b0a8a962-7919-4e72-b8ef-8f8635f908f2)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/configuration#api-access)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Show the current line items in smart phone only for the collapsed order summary
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/d28f7b01-d4df-49ed-b347-064f7af8cca8)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/components/utilities/stylehelper)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Block the checkout with "COMING SOON!" message and clear the cart if a larger quantity is given than allowed one
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/0936efde-b81a-44ef-876c-834271e62a02)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/checkoutapi#properties-propertydetail-applycartlineschange)
- [Get the code](../blob/main/extensions/my-checkout-ui-ext)

## Set cart attributes in Checkout UI Extension in combination with Liquid and JavaScript in Theme App Extension
[Demo](https://github.com/user-attachments/assets/25527156-93e2-4441-baee-bf020eb36e5b)
- [Dev. doc](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/attributes)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+barebone_cart_attribute&type=code)

### TIPS
- ***Note that browser back doesn't work from checkout to cart page because it cashes the previous value and not Shopify's issue.**
- ***If you want to clear the attribute value, set empty (zero length) string in Liquid form or Checkout UI Extension API**

# [Order Management](https://shopify.dev/docs/apps/fulfillment/order-management-apps)

## Fulfillment and capture orders, and use fulfillment service for product inventory management and external fulfillments
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/b404d517-0c60-406e-a2f3-8be5a37857c8)
- [Dev. doc](https://shopify.dev/docs/apps/fulfillment/fulfillment-service-apps)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+ordermanage&type=code)
### TIPS: Inventory status transformation
- Before checkout: [Available] -> After checkout: [Committed] -> After fulfillment: [No status = the quantity is decreased]
  - [Dev. doc](https://shopify.dev/docs/apps/fulfillment/inventory-management-apps)
  - You can catch the change in [inventory_levels/update webhook](https://shopify.dev/docs/api/admin-graphql/unstable/enums/WebhookSubscriptionTopic#value-inventorylevelsupdate) to query [Inventory Item & Inventory Level](https://shopify.dev/docs/apps/fulfillment/inventory-management-apps/quantities-states) to send back the latest quantities and status to your external system.

# [Multipass](https://shopify.dev/docs/api/multipass)

## Login Shopify store with a dummy SSO  
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/507dc4ae-b85b-4baa-a507-ccad28f200b4)
- [Dev. doc](https://shopify.dev/docs/api/multipass)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+%2Fmultipass&type=code)

# [Bulk Operation](https://shopify.dev/docs/api/usage/bulk-operations)

## Import product data using JSONL file upload
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/7e0668d0-b231-4d46-8dd9-8590458a7b33)
- [Dev. doc](https://shopify.dev/docs/api/usage/bulk-operations/imports)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+%2Fbulkoperation&type=code)

# [Storefront API](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/)

## Checkout creation with a public token in a plain HTML page
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/9cd61150-fa2c-4ada-9b5a-5b3fc3028e42)
- [Dev. doc](https://shopify.dev/docs/api/storefront/unstable/mutations/checkoutCreate)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+checkoutCreate&type=code)

## How the public token is used at the client side
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/cb2e9ea1-1d5b-49f4-95ca-d79a8a041597)
- [Dev. doc](https://shopify.dev/docs/api/usage/authentication#getting-started-with-public-access)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample%20callStorefrontAPI&type=code)

## How the private token is used at the server side
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/aff8e263-537e-4c27-8c0d-c38e06e176e4)
- [Dev. doc](https://shopify.dev/docs/api/usage/authentication#getting-started-with-private-access)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+router.post%28%27%2Fstorefront%27&type=code)

### TIPS
- **Public Token** can be used for **Storefront API** only as `X-Shopify-Storefront-Access-Token` with `unauthenticated` scope only which can be revealed without expiration. **Private Token** can be used for **Admin API** as `X-Shopify-Access-Token` like OAuth Token, also for **Storefront API** as `Shopify-Storefront-Private-Token` With `authenticated` and `unauthenticated` scopes both (but they need to be included by the parent OAuth scopes) which can **NOT** be revealed and with expiration. **Public / Private Token** get disabled immediately once the parent OAuth token gets deactivated with the app uninstall or other token handling.

## How to switch the language and country in context
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/9ee9ffe3-d7b9-49ff-ab5c-8da8e8e2e955)
- [Dev. doc](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/markets/)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+%40inContext&type=code)

### TIPS
- Checkout context depends on `BuyerIdentity`, so even if you create a checkout with a country locale (e.g. `US`), if the logged in customer has another country address (e.g. `JP`), the checkout context gets override with the customer's buyer identity.

## Cart creation with a public token in a plain HTML page
[Demo](https://github.com/benzookapi/shopify-barebone-app-sample/assets/899580/c8b84cf7-4c61-42f2-a8c7-70ab82608e05)
- [Dev. doc](https://shopify.dev/docs/api/storefront/unstable/mutations/cartCreate)
- [Get the code](https://github.com/search?q=repo%3Abenzookapi%2Fshopify-barebone-app-sample+cartCreate&type=code)


### TIPS
- **Checkout initiation flow** and **Cart initiation flow** cannot be merged so you have to decide which flow you use for your storefront. If you don't need cart function or already have your own cart integration, checkout flow might be better with more `flexible shipping address preset` for login or guest buyers. If you need cart or want to use Shopify cart, cart flow might be better with some `estimation data like tax and shipping cost`.
- **Checkout data** cannot be retrieved with ID by another app (e.g. [Storefront API GraphiQL explorer](https://shopify.dev/docs/custom-storefronts/building-with-the-storefront-api/api-exploration/graphiql-storefront-api)), and its checkout URL is supposed to be `secret`. **Cart data** can be retrieved with ID by another app, and its checkout URL is supposed to be `shared` like online store and POS merging. 

