This document describes about how [Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions) get loaded and work in browsers as [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API), which helps you to integrate them effectively and avoid pitfalls of unexpected issues.

## 1. Resources before deep dive
- [Shopify developer site resources](https://shopify.dev/docs/api/checkout-ui-extensions#resources)
- [Remote UI repository](https://github.com/Shopify/remote-dom/tree/remote-ui) (used by the extension internally)
- [Worker in Web Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Worker) (postMessage() is used by Remote UI above)
- [This sample app's code](../tree/main/extensions/my-checkout-ui-ext-2)

## 2. How Checkout UI Extensions work inside
The following demo reads metafields and accepts discount codes in [cart attributes](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart#support-cart-notes-and-attributes) and checkout input field both to share the value with each other. You may notice that a console.log for `Extension() / useSettings` at [the beginning of the extension code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) that is called when the extension is loaded by Shopify,  **gets output multiple times** and **output again if the buyer changes the discount code** in checkout UI. 

[Demo](https://github.com/user-attachments/assets/ca72e8c9-2781-401b-b214-2421fb43fd14)

<p align="center">Demo 1: How the extension gets loaded multiply and reactively<p>

Also, the next demo shows the number of the console outputs differs based on the extension settings that enables / disables reading the metafields, cart attributes, and discount codes with [the extension API hooks](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis). If you read more data from the React hooks (`use***()`), the number of log outputs get increased, which means the extension loading with [the registered function = Extension()](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) **gets  called multiply based on how many times data reference APIs are called**.

[Demo](https://github.com/user-attachments/assets/ff9906b0-c76b-4a54-8d7a-a0e68dc6c45f) 

<p align="center">Demo 2: How the number of loading executions get increased or reduced<p>

If you are not aware of this behavior and expect the extension loading is always single, you will fall into some pitfalls.

### 2-1. Understanding the relation among source codes, extension targets, and Web Workers
The following diagram shows the relationship among extension, source code and extension targets. In an extension, a target can have a single source code (to be more accurate, single `function` to register) only and the source codes (functions) are assembled to a single Web Worker for the extension.

```mermaid
---
config:
  layout: elk
  elk:
    mergeEdges: false
    nodePlacementStrategy: LINEAR_SEGMENTS
  look: default
  theme: default
---
flowchart LR

  subgraph EX1["Extension 2"]
    srcD1(src/Fizz.jsx<br/>Func-A)
    srcS1(src/Buzz.jsx<br/>Func-B<br/>Func-C)
  end

  subgraph EX2["Extension 1"]
    srcD2(src/Hello.jsx<br/>Func-A)
    srcS2(src/World.jsx<br/>Func-B)
  end
  
  subgraph TG1["Checkout Targets"]
    tS1(Static: purchase.checkout.actions.render-before)
    tD(Dynamic: purchase.checkout.block.render)    
    tS2(Static: purchase.checkout.contact.render-after)
  end

  subgraph WW1["Web Worker of Extension 2"]
    srcW1(456/yyy.js<br/>Fizz.Func-A<br/>Buzz.Func-B<br/>Buzz.Func-C)
  end

  subgraph WW2["Web Worker of Extension 1"]
    srcW2(123/xxx.js<br/>Hello.Func-A<br/>World.Func-B)
  end



srcD1 --> tD
srcS1 --> tS1
srcS1 --> tS2
srcD1 -.->|❌| tS1

srcD2 --> tD
srcS2 --> tS1
srcS2 -.->|❌| tD

tD --> srcW1 
tS1 --> srcW1
tS2 --> srcW1
tD --> srcW2
tS1 --> srcW2

EX1 ==> WW1

EX2 ==> WW2

classDef extension stroke-width:4px
classDef source fill:#FFFFFF
classDef worker fill:#E5FFBF
classDef static fill:#FFC0CB
classDef dynamic fill:#BFBFFF

class EX1 extension
class EX2 extension
class WW1 extension
class WW2 extension
class srcD1 source
class srcS1 source
class srcD2 source
class srcS2 source
class srcW1 worker
class srcW2 worker
class tS1 static
class tS2 static
class tD dynamic

```
- You can check _separated functions in separated source files_ (in the `Hello.jsx` + `World.jsx` case above) in [these extension codes](../tree/main/extensions/my-checkout-ui-ext/src) with [this configuration file](../tree/main/extensions/my-checkout-ui-ext/shopify.extension.toml). 
- You can check _separated functions in a single file_ (in the `Buzz.jsx` case above) in [this extension code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) with [this configuration file](../tree/main/extensions/my-checkout-ui-ext-2/shopify.extension.toml). 
- If you set duplicated source codes (functions) to a single target in a configuration file, `shopify app deploy` command produces an  error with a message like `Duplicate targets found: purchase.checkout.block.render Extension point targets must be unique`.

#### TIPS: How to create a common (shared) code among functions
- In _a single source file_ (in the `Buzz.jsx` case above), simply create a function in it to be called by each registered function (you can check `commonFuncInFile` in [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)).
- Among _multiple source files_ (in the `Hello.jsx` + `World.jsx` case above), create a separated file to be imported by each source file to be called by each registered function (you can check `commonFuncExternal` in [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx))

### 2-2. Making the code ready for multiple and reactive loading
Extension codes which run when the buyer enters checkout flow (`Func-A`, `Func-B`, `Func-C` above) are supposed to be **executed (called)  multiple times** in the following cases.
1. When you retrieving data with some delay (lazy loading) such as _Metafields_ (The first loading returns the empty in metafields and the extension function gets called multiple times until it retrieves the value). You can check `Extension() / appMetafield` console outputs in the demo above with [this source](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx).
2. When the referred fields by extension codes like _cart attributes, discount code, shipping address, etc. have been updated_. You can check `Extension() / attrValue /` console outputs in the demo above with [this source](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx).

Otherwise, the extension code is called one time only unless the buyer refresh the page or goes to another page (in three page layout). You can check `ExtensionStatic() /` console outputs with [this source](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx). 

The demo above refers app metafields and the extension code (the registered function named [Extension()](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)) gets called more than 10 times in the initial page loading in the `case 1` above.

If you want to avoid unnecessary or unexpected code executions while this multiple loading, [useEffect hook in React](https://react.dev/reference/react/useEffect) is one of approach that execute the code only when the values are changed as [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) does (the multiple loading itself cannot be prevented, tho).

Also, the demo uses [useDiscountCodes](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useDiscountCodes) and [useApplyDiscountCodeChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useApplyDiscountCodeChange) both in the initial loading which causes **infinite loop** inside because in the `case 2` above, once the referred items changed, its reference API gets called as reloading of the extension code regardless of the value changed actually or not, so this sample uses [useStorage](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/storage#useStorage) to check if the value was changed or not with caching the result to prevent the loop in [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx).

_*The best practice of preventing the infinite loop above is NOT using reference and updating APIs for the same item in the initial loading (e.g. splitting to some button click events, etc.), but some use cases like this demo require reference and updating between different items (`attributes` and `discounts`,etc.) each other which cannot apply this practice._

```mermaid
sequenceDiagram
    actor Buyer
    participant Extension
    participant Shopify

Buyer-)Shopify: Enter the checkout flow with some values
loop infinite
  Shopify-->>Extension: Load the extension code (Extension1.Func-A, etc)
  Extension->>Shopify: Call reference APIs to get the current value (useDiscountCodes, etc.)
  Shopify-->>Extension: Return the current value
  Extension->>Shopify: Call update APIs to set the given value (useApplyDiscountCodeChange, etc.)
  Shopify-->>Extension: Return the API result
end
```

<p align="center">Diagram 1: How the infinite loop happens<p>

```mermaid
sequenceDiagram
    actor Buyer
    participant Extension
    participant Shopify

Buyer-)Shopify: Enter the checkout flow with some values
loop While the value is changed
  critical Load the extension code only when the value gets changed
    Shopify-->>Extension: Load the extension code (Extension1.Func-A, etc)
    Extension->>Shopify: Call reference APIs to get the current value (useDiscountCodes, etc.)
    Shopify-->>Extension: Return the current value
    Extension->>Shopify: Check the cash value with Storage API (useStorage.read)
  option if the cash value is different from the current
    Extension->>Shopify: Call update APIs to set the given value (useApplyDiscountCodeChange, etc.)
    Shopify-->>Extension: Return the API result
  Extension->>Shopify: Update the cash value with Storage API (useStorage.write)
    option if the cash value is the same as the current
  Extension->>Extension: Do nothing
  end
end
```

<p align="center">Diagram 2: How to prevent the infinite loop<p>

#### ✅Dos
- Make your extension code [idempotent](https://en.wikipedia.org/wiki/Idempotence) like handling payment transactions

#### ❌Don'ts
- Rely on how many times your code is called or expect it runs in [singleton](https://en.wikipedia.org/wiki/Singleton_pattern)

### 2-3. Writing the code asynchronous by default
Most of Shopify Checkout UI Extension APIs are supposed to be called asynchronous (`async`) especially updating APIs like [useApplyDiscountCodeChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useApplyDiscountCodeChange), and the extension code to be registered (`function Extension()` in this [this code](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)) is **NOT** `async` (if you change the code to `async function Extension()`, the extension produces the error in checkout), so the loading code can **NOT** use `await` for those async APIs above. 

If you want to use `await`, you have to wrap the code with your `async` functions as follows, but note that the function call itself is `async` in the loading.

```JavaScript
function Extension() { // This function cannot be `async`.

  let res = {};

  const my_func = async () => {
    res = await useApplyDiscountCodeChange(); // You can add `await` inside the `async` function only.
  };

  my_func(); // You cannot add `await` here, so this func is called `async`.

  // res = await useApplyDiscountCodeChange(); // This code produces errors.

  console.log(`${res}`); // In this timing, `res` is possible to be empty.

  return (<Text>{res}</Text>);  // You cannot expect `res` has a value.

}

```


