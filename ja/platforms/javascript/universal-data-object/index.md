---
title: ユニバーサルデータオブジェクト（utag_data）
description: ユニバーサルデータオブジェクト（`utag_data`）と、それによって利用可能になるさまざまな種類のWebページデータについて説明します。
url: https://docs.tealium.com/ja/platforms/javascript/universal-data-object/
---
## ユニバーサルデータオブジェクト（UDO）

[データレイヤー](https://docs.tealium.com/an-introduction-to-the-data-layer/)はTealiumソリューションの基盤であり、すべてのデジタル資産と顧客インタラクションにわたるデータを一元的に定義するものです。データレイヤーは、サイト全体で収集されるさまざまな[変数](https://docs.tealium.com/data-layer-variables/)と、追跡される訪問のインタラクションおよびイベントで構成されます。

データレイヤーは、`utag_data`というJavaScriptオブジェクトとしてWebサイトに実装されます。このオブジェクトを使用して、ページのデータをTealiumタグに公開します。このオブジェクトのプロパティには、ビジネスに合わせて調整された、特定のベンダーに依存しない分かりやすい名前を使用します。

以下は`utag_data`の宣言例です。

```html
<script type="text/javascript">
  var utag_data={
      "tealium_event"  : "search",
      "page_name"      : "Search Results",
      "search_results" : "42",
      "search_keyword" : "Tealium shirt"};
</script>
```



<blockquote>
ユニバーサルタグ（`utag.js`）を読み込む前に、`utag_data`オブジェクト変数を定義して値を構成してください。
</blockquote>


ページで`utag.js`が読み込まれると、`utag_data`変数が検索され、そのデータを使用して`utag.view()`によるページビューのトラッキング呼び出しが自動的にトリガーされます。シングルページアプリケーションを使用している場合や、`utag.view()`を手動で呼び出している場合は、`utag_data`が不要なことがあります。

ページトラッキングのオプションについて詳しくは、[トラッキング](https://docs.tealium.com/ja/platforms/javascript/page-tracking/)を参照してください。

### 構文ガイドライン

UDOを実装する際には、実装時のエラーや不整合を回避するだけでなく、JavaScriptとTealiumの標準に準拠するために、いくつかのガイドラインに従う必要があります。

*   **文字列値：** ブールデータや数値データを含む、すべての変数に文字列値を使用します。
*   **引用符のエスケープ：** すべての値を二重引用符または単一引用符で囲み、値自体に含まれる引用符はエスケープします。例：`utag_data.page_name = 'It\'s All About the Data!';`
*   **ブール値：** ブール値では、`true`と`false`を表すために`"1"`と`"0"`を使用します。この規則は、文字列を使用してブール値を表す最も簡単な方法です。
*   **金額値：** すべての金額には文字列を使用し、通貨記号とカンマは含めないでください。たとえば、`"$1,234.00"`ではなく`utag_data.order_total = "1234.00";`を使用します。  
*   **配列値：** 製品に関連するすべての変数には配列値を使用します。Tealiumライブラリおよび各ベンダータグとの統合は、製品関連のすべてのデータに配列を使用するよう設計されています。たとえば、ID、価格、数量などです。   
    `utag_data.product_id = ["P1234", "P4567", "P7890"];`
*   **追加コードの回避：** UDOのスクリプトブロックに追加のコードを含めないでください。同じスクリプトブロック内のコードが失敗すると、UDOが正しく定義されず、予期しないデータがベンダータグに渡される可能性があります。


## 例

### 標準ページ

以下は、ページに表示されるUDOの_サンプル_です。この例では、カートに2つの製品が入っている「ショッピングカート」ページに表示される可能性のあるプロパティを示しています。

```html
<script type="text/javascript">
  var utag_data = {
    "tealium_event"      : "cart_add",
    "country_code"       : "US",    
    "currency_code"      : "USD",    
    "page_name"          : "Cart: View Shopping Bag",   
    "page_type"          : "cart",    
    "product_id"         : ["PROD123", "PROD456"],    
    "product_name"       : ["Red Shoes", "Black Socks"],
    "product_category"   : ["Footwear", "Apparel"],    
    "product_quantity"   : ["1", "2"],    
    "product_unit_price" : ["65.00", "4.75"],    
    "cart_total_items"   : "3",    
    "cart_subtotal"      : "74.00"};
</script>
```

必要に応じて、`utag.js`を読み込む前にデータが構成される限り、宣言ブロックの外部でUDOに値を追加できます。`utag.js`の読み込み後に構成されたUDO変数は無視されます。  

```html
<script type="text/javascript">
  utag_data["page_name"] = "View Cart";
</script>
```

### ページ固有のデータ

UDOに値を構成する際は、現在のページタイプに関連する変数のみを含めてください。この方法により、ページコードが煩雑になるのを防ぎ、想定されるデータに関する混乱を解消できます。以下の例は、製品データや注文データなどの不要な項目を省略した検索ページのUDOを示しています。

```html
<script type="text/javascript">
  var utag_data={
      "page_name"      : "Search Results",
      "page_type"      : "search",
      "search_results" : "42",
      "search_keyword" : "tennis shoes"};
</script>
```


### 製品配列

単一の製品を構成する場合でも、製品変数には配列として値を構成します。以下の例は、1つの製品ID（製品詳細ページなど）を使用する場合と、3つの製品ID（ショッピングカートページなど）を使用する場合に、製品ID変数を構成する方法を示しています。

```javascript
// Single product. For example, product detail page
utag_data["product_id"] = ["PROD123"];

// Multiple products. For example, cart page
utag_data["product_id"] = ["PROD123", "PROD456", "PROD789"];
```

### 配列の整合性

データの整合性を確保するため、すべての製品配列変数の要素数を同じにする必要があります。この例では、各配列の最初の要素が最初の製品に対応している点に注目してください。この製品に関連付けられたプロパティ（ID、価格、数量など）は、すべて各配列の最初の要素に格納されます。同様に、2番目の製品のプロパティは各配列の2番目の要素に格納され、以降も同様です。

```javascript
// Product 1:
//   ID    = PROD123
//   Price = 3.00
//   QTY   = 1
//
// Product 2:
//   ID    = PROD456
//   Price = 5.00
//   QTY   = 1
//
utag_data["product_id"]       = ["PROD123", "PROD456"];
utag_data["product_price"]    = ["3.00", "5.00"];
utag_data["product_quantity"] = ["1", "1"];
```