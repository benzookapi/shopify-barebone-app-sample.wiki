このドキュメントは、[Checkout UI Extensions](https://shopify.dev/docs/api/checkout-ui-extensions) がブラウザで [Web Workers](https://developer.mozilla.org/ja/docs/Web/API/Web_Workers_API) としてどのように機能するかについて説明しており、それを効果的に統合し、落とし穴や予期しない問題を回避するのに役立ちます。

## 1. 有用なリソース
- [Shopify 開発者サイトのリソース](https://shopify.dev/docs/api/checkout-ui-extensions#resources)
- [Remote UI リポジトリ](https://github.com/Shopify/remote-dom/tree/remote-ui)（拡張機能で内部的に使用）
- [Web Worker API の Worker](https://developer.mozilla.org/ja/docs/Web/API/Worker)（Remote UI で postMessage() が使用されています）
- [このサンプルアプリのコード](../tree/main/extensions/my-checkout-ui-ext-2)

## 2. Checkout UI Extensions の動作
### 2-1. 拡張機能の読み込みは複数回行われ、再アクティブ化される
以下のデモは、[カート属性](https://shopify.dev/docs/storefronts/themes/architecture/templates/cart#support-cart-notes-and-attributes)およびチェックアウト UI の両方でメタフィールドを読み取り、割引コードを受け入れ、それぞれの値を共有します。拡張機能コードの[最初の部分](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)で `Extension() / useSettings` のコンソールログが**複数回出力される**ことや、**バイヤーがチェックアウト UI で割引コードを変更した場合に再び出力される**ことに気付くかもしれません。

特に、**メタフィールドには注意が必要です。リファレンス API（React フック）が最初の読み込みで値を返さないことがあるためです**（`Extension() / appMetafield` のコンソール出力を確認することで、[useAppMetafields](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/metafields#useAppMetafields) フックが最初のいくつかの呼び出しで空の値を返すことを確認できます）。

[デモ](https://github.com/user-attachments/assets/ca72e8c9-2781-401b-b214-2421fb43fd14)

<p align="center">デモ 1: 拡張機能がどのように複数回読み込まれ、再アクティブ化されるか<p>

次のデモでは、[拡張 API フック](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis) を使用してメタフィールド、カート属性、割引コードを読み込む設定によって、コンソール出力の数が異なることを示しています。React フック（`useXXX()`）からより多くのデータを読み取る場合、ログ出力の数が増加し、拡張コード（[登録された関数 = Extension()](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)）が**参照 API の呼び出し回数に応じて複数回呼ばれる**ことを意味します。

[デモ](https://github.com/user-attachments/assets/ff9906b0-c76b-4a54-8d7a-a0e68dc6c45f)

<p align="center">デモ 2: 読み込み回数が増減する方法<p>

不要なコードの実行や予期しないコードの実行を避けたい場合、[useEffect フック](https://react.dev/reference/react/useEffect) を使用して値が変更されたときにのみコードを実行する方法が有効です。[こちらのコード](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)のように実装できます。

#### ✅ 推奨すること
- 支払い取引の処理のように、拡張機能のコードを[idempotent](https://ja.wikipedia.org/wiki/%E5%90%8C%E6%96%AD%E6%80%A7)にする
- メタフィールドのような遅延ロード（遅延データ）の空データの取り扱い

#### ❌ 推奨しないこと
- コードが呼び出される回数に依存したり、[シングルトン](https://ja.wikipedia.org/wiki/Singleton_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)で動作すると期待すること
- 初期読み込みですべてのデータが提供されると期待すること

### 2-2. 読み込み中に同じアイテムを読み書きすると無限ループが発生する
上記のデモでは、初期読み込み中に [useDiscountCodes](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useDiscountCodes) と [useApplyDiscountCodeChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useApplyDiscountCodeChange) の両方を使用しており、**内部で無限ループ**が発生します。リファレンスされたアイテムが変更されると、実際に値が変更されたかどうかに関係なく、リファレンス API が再読み込みとして呼び出されます。これを防ぐために、[デモコード](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)では、[ブラウザのローカルストレージ API](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/storage#useStorage) を使用して値が実際に変更されたかどうかを確認し、拡張 API の結果を保存しています。

_*この無限ループを防ぐ最善の方法は、同じアイテムに対して読み取りと書き込みの API を同時に使用しないことです（例えば、ボタンクリックなどの他のイベントに分けるなど）。しかし、（マーチャントの）ニーズに応じてそれを統合する必要がある場合、上記のストレージキャッシュアプローチが選択肢となるかもしれません。_

```mermaid
sequenceDiagram
    actor Buyer
    participant Extension
    participant Shopify

Buyer-)Shopify: チェックアウトフローに進む（いくつかの値を入力）
loop infinite
  Shopify-->>Extension: 拡張機能コードの読み込み（Extension() など）
  Extension->>Shopify: リファレンス API を呼び出して現在の値を取得（useDiscountCodes など）
  Shopify-->>Extension: 現在の値を返す
  Extension->>Shopify: 更新 API を呼び出して値を設定（useApplyDiscountCodeChange など）
  Shopify-->>Extension: API 結果を返す
end
```

<p align="center">図 1: 無限ループの発生メカニズム<p>

```mermaid
sequenceDiagram
    actor Buyer
    participant Extension
    participant Shopify

Buyer-)Shopify: チェックアウトフローに進む（いくつかの値を入力）
loop 値が変更されている間
  critical 値が変更されたときのみ拡張機能コードを読み込む
    Shopify-->>Extension: 拡張機能コードの読み込み（Extension() など）
    Extension->>Shopify: リファレンス API を呼び出して現在の値を取得（useDiscountCodes など）
    Shopify-->>Extension: 現在の値を返す
    Extension->>Shopify: ストレージ API でキャッシュ値を確認（useStorage.read）
  option キャッシュ値が現在の値と異なる場合
    Extension->>Shopify: 更新 API を呼び出して値を設定（useApplyDiscountCodeChange など）
    Shopify-->>Extension: API 結果を返す
    Extension->>Shopify: ストレージ API でキャッシュ値を更新（useStorage.write）
  option キャッシュ値が現在の値と同じ場合
    Extension->>Extension: 何もしない
  end
end
```

<p align="center">図 2: 無限ループを防ぐ方法<p>

### 2-3. 拡張機能のコードのほとんどは非同期で実行され、順次実行されない
ほとんどの拡張 API は非同期（`async`）で呼び出されることを想定しています。特に [useApplyDiscountCodeChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/discounts#useApplyDiscountCodeChange) のような書き込み API ではそうです。また、拡張コードとして登録されるコード（[デモコード](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) の `function Extension()`）は `async` ではありません（`async function Extension()` に変更すると、チェックアウトでエラーが発生します）。そのため、読み込みコードでこれらの非同期 API に対して `await` を使用することはできません。

`await` を使用したい場合は、以下のようにコードを `async` 関数でラップする必要がありますが、その呼び出し自体が非同期になります。

```JavaScript
export default reactExtension("purchase.checkout.block.render", () => (
  <Extension />
));

function Extension() { // この行は `async function Extension()` にすることはできません。

  let res = {};
  let res2 = {};

  const my_func = async () => {
    res = await useApplyDiscountCodeChange(); // `async` 関数内でのみ `await` を追加できます。
  };

  my_func(); // ここで `await` を追加することはできません。この関数は非同期で呼び出されます。

  // res = await useApplyDiscountCodeChange(); // このコードはエラーを発生させます。

  const my_func2 = async () => {
    res2 = await useApplyAttributeChange();
  };

  my_func2(); // my_func2() は my_func() を待機しません。

  console.log(`${res} ${res2}`); // このタイミングでは `res` と `res2` が空の可能性があります。

  ...
}
```

この場合、`my_func()` と `my_func2()` はほぼ並行して実行されるため（`async`）、`useApplyAttributeChange()` は `useApplyDiscountCodeChange()` を待機しません（順次実行にはなりません）。両方を順次実行したい場合は、単一の `async` 関数内で `await` を使用して呼び出すか、最初の API のコールバックを使用します。

```JavaScript
function Extension() {

  let res = {};
  let res2 = {};

  const my_func = async () => {
    res = await useApplyDiscountCodeChange();
    res2 = await useApplyAttributeChange();
    console.log(`${res} ${res2}`);
  };

  my_func();

  // または

  useApplyDiscountCodeChange().then((r1) => {
     res = r1;
     useApplyAttributeChange().then((r2) => {
       res2 = r2;
       console.log(`${res} ${res2}`);
     });
  });

  ....  
}
```

#### ✅ 複数の高コスト API を安全に非同期で呼び出す方法（エラーなし）
これらの `async` API を一度に複数回呼び出す場合（例えば、[applyCartLinesChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/cart-lines#checkoutapi-propertydetail-applycartlineschange) と [useApplyAttributeChange](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/attributes#useApplyAttributeChange) をループ内で呼び出す場合など）、これらのデータ書き込み API がコストのかかるものであるため、エラーが発生することがあります。

```JavaScript
const applyCartLinesChange = useApplyCartLinesChange();
const applyAttributeChange = useApplyAttributeChange();

const product_ids = [1001,2002,3003,4004,....];  // 現在のラインアイテムに追加し、カート属性に設定する商品の ID

product_ids.map((id) => {
  applyCartLinesChange({ // これは非同期で実行されます。各 `map` ブロックや他のループは非同期ではないため、`await` を追加することはできません。
    type: "addCartLine",
    merchandiseId: id,
    quantity: 1,
  }).then((r1) => {
    applyAttributeChange({ // これは非同期で実行されます。
      type: 'updateAttribute',
      key: 'last_added_product_id',
      value: `${id}`
    }).then((r2) => {
      console.log(`r2: ${JSON.stringify(r2)}`);
    });     
  });
}); // このループ内では、重い API の非同期呼び出しのオーバーロードにより、エラーが発生することがあります。
```

この場合、[再帰関数](https://ja.wikipedia.org/wiki/%E5%86%8D%E5%B8%B0)を使用して各呼び出しを順次積み重ねるアプローチが有効です。[`addProducts` 関数](https://github.com/benzookapi/shopify-barebone-app-sample/blob/main/extensions/my-checkout-ui-ext/src/Upsell.jsx) のように実装できます。

```JavaScript
const applyCartLinesChange = useApplyCartLinesChange();
const applyAttributeChange = useApplyAttributeChange();

const product_ids = [1001,2002,3003,4004,....];  // 現在のラインアイテムに追加し、カート属性に設定する商品の ID

const addProducts = (i) => { // 配列のインデックスを受け取る再帰関数を定義します。
  applyCartLinesChange({ // これは非同期で実行されます。
    type: "addCartLine",
    merchandiseId: product_ids[i], // 指定されたインデックスから ID を取得します。
    quantity: 1,
  }).then((r1) => {
    applyAttributeChange({ // これは非同期で実行されます。
      type: 'updateAttribute',
      key: 'last_added_product_id',
      value: `${product_ids[i]}`
    }).then((r2) => {
      console.log(`r2: ${JSON.stringify(r2)}`);
      // インデックスが配列の途中であれば、次のインデックスを再帰的に呼び出します。
      if (i + 1 < product_ids.length) return addProducts(i + 1); 
    });     
  });
};

addProducts(0); // 配列の最初の ID（インデックス 0）から開始します。
```

### 2-4. ソースコード、拡張ターゲット、Web Workers の関係
次の図は、拡張機能、ソースコード、および拡張ターゲットの関係を示しています。拡張機能では、ターゲットには 1 つのソースコード（より正確には、1 つの登録する `function` のみ）を持たせることができ、これらのソースコード（関数）は拡張機能の 1 つの Web Worker に組み立てられます。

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
- 複数のソースファイル間（上記の `Hello.jsx` + `World.jsx` のケース）の場合、各ソースファイルから呼び出される共通コードを含むファイルを作成し、各登録関数からインポートして呼び出します（デモコードの [`commonFuncExternal`](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) のように）。
- 単一のソースファイル内（上記の `Buzz.jsx` のケース）であれば、単に共通関数をファイル内に作成し、各登録関数から呼び出します（デモコードの [`commonFuncInFile`](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx) のように）。

### 2-5. 各拡張機能の Web Worker はサンドボックス化されている（隔離されている）
ブラウザ内の Web Worker の数は、チェックアウトエディタに追加された拡張ブロックの数によって異なります。たとえば、動的ターゲット用の拡張機能がある場合、チェックアウトの一部の領域に複数のブロックを追加することができます。この場合、**ブラウザ内で生成される Web Worker インスタンスの数は、追加されたブロックの数と同じです**（つまり、エディタで同じブロックを 2 つ追加すると、同じコードで 2 つの Web Worker が実行されます）。

<img width="1406" alt="WW_instances" src="https://github.com/user-attachments/assets/c252ccfa-6ed0-433d-ace0-e2ff33d3fe35">
<p align="center">拡張ブロックと Web Worker インスタンス<p>

これはつまり、**同じ拡張機能からいくつかのブロックを追加した場合、各ブロックは独立して実行され、お互いに影響を与えない**ことを意味し、読み込み回数はブロックの数だけ増加します（つまり、エディタで同じブロックを 2 つ追加すると、ブラウザで拡張コードが 2 倍呼び出されます）。

<img width="1391" alt="Ext_log_1" src="https://github.com/user-attachments/assets/cf8157a2-6793-4504-8926-ab7d51b6595e">
<img width="1427" alt="Ext_log_2" src="https://github.com/user-attachments/assets/21c52c97-2b84-4c97-9b73-6cb4fe1951f8">
<p align="center">拡張ブロックの数が読み込み回数を増加させる<p>

[デモで使用したストレージ API](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/storage#useStorage) は [LocalStorage API](https://developer.mozilla.org/ja/docs/Web/API/Window/localStorage) をラップしており、実際のストレージキーには Shopify によってユニークなキーが追加され、他の拡張ブロックとのキーの競合を防ぎます。

<img width="1501" alt="Storage" src="https://github.com/user-attachments/assets/8035715e-4027-49e7-abda-b824ce17a2b1">
<p align="center">拡張機能のストレージ API がブラウザ内にデータを保存する方法<p>

_*複数の同じ拡張機能のブロックは独立して実行されますが、**同じ拡張機能が使用するローカルストレージのキーは同じ（共有される）**ため、ローカルキャッシュ処理はお互いに影響します（または、同じ拡張機能からの Web Worker 間でデータを共有する利点があるとも言えます）。_

## 3. React（フック付き）と Vanilla JS（純粋な JavaScript）の違い
[Shopify.dev](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/components/actions/button) は、Checkout UI Extensions の記述に _React_ と _Vanilla JS_ の両方をサポートしており、このサンプルアプリには [Checkout.jsx](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.jsx)（React）と [Checkout.js](../tree/main/extensions/my-checkout-ui-ext-2/src/Checkout.js)（Vanilla JS）の 2 つのソースコードがあります。これらは [設定ファイル](../tree/main/extensions/my-checkout-ui-ext-2/shopify.extension.toml) で切り替えることで、ソースコードや動作の違いを確認できます。

以下に React と Vanilla JS 実装の主な違いを示します。

|  | React | Vanilla JS |
|--|--|--|
| Shopify 提供データへのアクセス方法 | **React フック**（useXXX()）または Vanilla JS と同じ方法👉 | **Subscribe** 関数（api.XXX.subscribe((entry) => {})）使用（一部のデータは [settings](https://shopify.dev/docs/api/checkout-ui-extensions/unstable/apis/settings#standardapi-propertydetail-settings) のように api.XXX.**current** から直接アクセス可能） |
| 拡張コードの複数回読み込み | **あり**（特にメタフィールドの読み取りで読み込みが多発する） | **なし**（subscribe 関数のコールバック (entry) => {} が複数回呼ばれるのみ） |
| UI の自動再レンダリング | **あり**（参照変数が変更されると自動的にレンダリングされる） | **なし**（参照変数が変更された場合、UI コンポーネントの再レンダリングが必要） |
| UI 実装 | **簡潔**（DOM 構文と JSX で簡単に記述可能） | **複雑**（全ての DOM 生成は `root.createComponent()` で記述し、状態管理 API なし） |


## 4. FAQ
1. _購入者がチェックアウト UI でフィールドを変更したときにイベントを受け取ることはできますか？（例えば、購入者が配送先住所を変更した場合）_

   **はい:** 無限ループのセクションで説明したように、コードで参照されているフィールドが変更されると、Shopify は拡張コード（関数）または API サブスクライブを再度呼び出します。そのため、`React フック = useXXX() または api.XXX.subscribe((entry) => {})` を使用することでデータの変更を検出できます。なお、`Pay now` ボタンのクリックなどデータの変更を伴わないイベントや、React フックや API サブスクライブでサポートされていないフィールドについてはイベントを受け取ることはできません（この場合、[Web Pixels](https://shopify.dev/docs/api/web-pixels-api#app-web-pixels) の　`checkout_completed`　イベントが利用できるかもしれませんが、これらのイベントは受信のみ可能であり、チェックアウトに影響を与えたり、データを変更したりすることはできず、他の場所にデータを送信するだけです）。

## 5. 免責事項
_このドキュメントは Shopify の公式なチュートリアルや仕様書ではありません。Shopify Checkout UI Extension を効果的に実装し、より多くのユースケースに適合させるための参考情報として利用してください。ここで説明する情報は、将来的に Shopify のアップデートによって変更される可能性があります。_
