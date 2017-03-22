<!-- React is, in our opinion, the premier way to build big, fast Web apps with JavaScript. It has scaled very well for us at Facebook and Instagram.

One of the many great parts of React is how it makes you think about apps as you build them. In this document, we'll walk you through the thought process of building a searchable product data table using React. -->


私たちの考えでは、ReactはJavaScriptを使って大規模で高速なWebアプリケーションを構築するための最も優れた方法です。  
それはFacebookとInstagramでとてもにうまくスケーリングされています。  

Reactのたくさんある素晴らしいパーツの1つは、アプリの構築について考えさせてくれます。  
このドキュメントでは、  
Reactを使用して検索可能な製品データテーブルを構築するという考え方を通して説明をしていきます。

## Start With A Mock

<!-- Imagine that we already have a JSON API and a mock from our designer. The mock looks like this: -->
すでにJSON APIとデザイナーが作成したモックを持っているとします。モックは次のようになります：  

![Mockup](https://facebook.github.io/react/img/blog/thinking-in-react-mock.png)

<!-- Our JSON API returns some data that looks like this: -->
JSON APIは、次のようなデータを返します:  

```
[
  {category: "Sporting Goods", price: "$49.99", stocked: true, name: "Football"},
  {category: "Sporting Goods", price: "$9.99", stocked: true, name: "Baseball"},
  {category: "Sporting Goods", price: "$29.99", stocked: false, name: "Basketball"},
  {category: "Electronics", price: "$99.99", stocked: true, name: "iPod Touch"},
  {category: "Electronics", price: "$399.99", stocked: false, name: "iPhone 5"},
  {category: "Electronics", price: "$199.99", stocked: true, name: "Nexus 7"}
];
```

<!-- ## Step 1: Break The UI Into A Component Hierarchy -->
## Step 1: UIをコンポーネント階層に分解する

<!-- The first thing you'll want to do is to draw boxes around every component (and subcomponent) in the mock and give them all names. If you're working with a designer, they may have already done this, so go talk to them! Their Photoshop layer names may end up being the names of your React components!

But how do you know what should be its own component? Just use the same techniques for deciding if you should create a new function or object. One such technique is the [single responsibility principle](https://en.wikipedia.org/wiki/Single_responsibility_principle), that is, a component should ideally only do one thing. If it ends up growing, it should be decomposed into smaller subcomponents.

Since you're often displaying a JSON data model to a user, you'll find that if your model was built correctly, your UI (and therefore your component structure) will map nicely. That's because UI and data models tend to adhere to the same *information architecture*, which means the work of separating your UI into components is often trivial. Just break it up into components that represent exactly one piece of your data model. -->


最初にやりたいことは、モック内のすべてのコンポーネント（およびサブコンポーネント）の周りにボックスを描き、  
すべての名前を付けることです。デザイナーがいるなら彼らに相談しましょうー。
彼らのPhotoshopレイヤー名はあなたのReactコンポーネントの名前と同じにしたほうがいいかもしれません。

しかし、どのようにしてコンポーネントを組み立てていくべきか？  
新しい機能やオブジェクトを作成する必要があるかどうかを判断するために、  
技術を統一しましょう。その手法の1つが[単一責任原理](https://en.wikipedia.org/wiki/Single_responsibility_principle)です。  
つまり、コンポーネントは理想的には実行することは1つである必要があります。  
それができたら、より小さなサブコンポーネントに分解されるべきです。

JSONデータモデルをユーザーに表示することが多いため、モデルが正しく構築されていれば、  
UI（つまりコンポーネントの構造）もうまくマッピングされます。  
これは、UIとデータモデルが同じ*情報アーキテクチャ*を資源とする必要があるためです。  
つまり、UIをコンポーネントに分割する作業は結構簡単です。  
データモデルの1ピースごとにコンポーネントに分解してください。

![Component diagram](https://facebook.github.io/react/img/blog/thinking-in-react-components.png)

<!-- You'll see here that we have five components in our simple app. We've italicized the data each component represents. -->
アプリケーションに5つのコンポーネントがあることがわかります。  
各コンポーネントが表すデータをイタリック体にしました

<!--
  1. **`FilterableProductTable` (orange):** contains the entirety of the example
  2. **`SearchBar` (blue):** receives all *user input*
  3. **`ProductTable` (green):** displays and filters the *data collection* based on *user input*
  4. **`ProductCategoryRow` (turquoise):** displays a heading for each *category*
  5. **`ProductRow` (red):** displays a row for each *product*
-->

  1. **`FilterableProductTable` (オレンジ):** 全体を含んでいる
  2. **`SearchBar` (青):** *ユーザの入力を*受ける
  3. **`ProductTable` (緑):** *ユーザー入力*に基づいて*データ*を表示、フィルタリングします
  4. **`ProductCategoryRow` (ターコイズ):** 各*カテゴリ*の見出しを表示する
  5. **`ProductRow` (赤):** それぞれの*製品*の行を表示する

<!-- If you look at `ProductTable`, you'll see that the table header (containing the "Name" and "Price" labels) isn't its own component. This is a matter of preference, and there's an argument to be made either way. For this example, we left it as part of `ProductTable` because it is part of rendering the *data collection* which is `ProductTable`'s responsibility. However, if this header grows to be complex (i.e. if we were to add affordances for sorting), it would certainly make sense to make this its own `ProductTableHeader` component.

Now that we've identified the components in our mock, let's arrange them into a hierarchy. This is easy. Components that appear within another component in the mock should appear as a child in the hierarchy: -->

`ProductTable`を見ると、テーブルヘッダ（" Name "と" Price "ラベルを含む）が  
独自のコンポーネントではないことがわかります。これは好みの問題であり、  
どちらかの方法で行われる議論があります。この例では、 `ProductTable`の責任である* データ *のレンダリングの一部であるため、  
これを` ProductTable`の一部として残しました。   
ただし、このヘッダーが複雑になると（例えば、ソート用の情報を追加する場合）、  
これを独自の「ProductTableHeader」コンポーネントにすべきです。

モックの中のコンポーネントを特定したので、それらを階層に配置しましょう。  
これは簡単です。モック内の別のコンポーネント内に表示されるコンポーネントは、階層内の子として表示されます。

  * `FilterableProductTable`
    * `SearchBar`
    * `ProductTable`
      * `ProductCategoryRow`
      * `ProductRow`

<!-- ## Step 2: Build A Static Version in React -->
## Step 2: Reactでの静的バージョンの構築

<p data-height="600" data-theme-id="0" data-slug-hash="vXpAgj" data-default-tab="js" data-user="lacker" data-embed-version="2" class="codepen">See the Pen <a href="http://codepen.io/lacker/pen/vXpAgj/">Thinking In React: Step 2</a> on <a href="http://codepen.io">CodePen</a>.</p>

<!-- Now that you have your component hierarchy, it's time to implement your app. The easiest way is to build a version that takes your data model and renders the UI but has no interactivity. It's best to decouple these processes because building a static version requires a lot of typing and no thinking, and adding interactivity requires a lot of thinking and not a lot of typing. We'll see why.

To build a static version of your app that renders your data model, you'll want to build components that reuse other components and pass data using *props*. *props* are a way of passing data from parent to child. If you're familiar with the concept of *state*, **don't use state at all** to build this static version. State is reserved only for interactivity, that is, data that changes over time. Since this is a static version of the app, you don't need it.

You can build top-down or bottom-up. That is, you can either start with building the components higher up in the hierarchy (i.e. starting with `FilterableProductTable`) or with the ones lower in it (`ProductRow`). In simpler examples, it's usually easier to go top-down, and on larger projects, it's easier to go bottom-up and write tests as you build.

At the end of this step, you'll have a library of reusable components that render your data model. The components will only have `render()` methods since this is a static version of your app. The component at the top of the hierarchy (`FilterableProductTable`) will take your data model as a prop. If you make a change to your underlying data model and call `ReactDOM.render()` again, the UI will be updated. It's easy to see how your UI is updated and where to make changes since there's nothing complicated going on. React's **one-way data flow** (also called *one-way binding*) keeps everything modular and fast.

Simply refer to the [React docs](/react/docs/) if you need help executing this step. -->

これでコンポーネント階層が完成しましたので、今度はアプリを実装しましょう。  
一番簡単な方法は、データモデルを取り込んでUIをレンダリングしつつ、  
インタラクティブ性を持たないバージョンを作成することです。  
静的バージョンを構築するには思考は不要で多くのタイプが必要であり、   
インタラクティブ性を追加するには多くの思考が必要であり、  
多くのタイピングを必要としないため、  
これらのプロセスを切り離すのが最善です。理由はこうです。

データモデルをレンダリングするアプリケーションの静的バージョンを構築するには、  
他のコンポーネントを再利用し、* props *を使用してデータを渡すコンポーネントを構築したいと思うでしょう。   
*prop*は、親から子へデータを渡す方法なので。* state *の概念に精通している場合、  
**静的なバージョンを構築するためにすこしでもstateは使用してはいけません**。  
stateは、インタラクティブ機能、つまり時間の経過と共に変化するデータに対してのみと限定されています。  
これはアプリの静的なバージョンなので、あなたはstateを使ってはいけません。

トップダウンまたはボトムアップで構築できます。つまり、コンポーネントを階層の上位に構築することから始めます  
（つまり、「FilterableProductTable」で始まる）、  
もしくはそれよりも下位のコンポーネント（「ProductRow」）を使用してコンポーネントを構築することができます。  
簡単な例では、通常、トップダウンのほうが楽です。  
大規模なプロジェクトでは、ビルド時にボトムアップしてテストを書く方が簡単です。  

このステップの最後にデータモデルをレンダリングする再利用可能なコンポーネントのライブラリが用意されています。  
これはアプリケーションの静的なバージョンなので、コンポーネントは `render（）`メソッドしか持ちません。  
階層の最上位にあるコンポーネント（ `FilterableProductTable`）は、データモデルをpropとして取ります。  
基礎となるデータモデルを変更し、 `ReactDOM.render（）`をもう一度呼び出すと、UIが更新されます。   
UIがどのように更新され、どの部分が変わるかは簡単にわかります。複雑なことは何もないからです。   
Reactの**片方向データフロー**（*片方向バインディング*とも呼ばれます）は、すべてのモジュール化と高速化を実現します。

この手順を実行する際にヘルプが必要な場合は、[React docs](https://facebook.github.io/react/docs/) を参照してください。


<!-- ### A Brief Interlude: Props vs State -->
### ちょっと休憩: Props vs State

<!-- There are two types of "model" data in React: props and state. It's important to understand the distinction between the two; skim [the official React docs](/react/docs/interactivity-and-dynamic-uis.html) if you aren't sure what the difference is. -->

Reactには2種類の "モデル" データがあります: propとstateです。両者の違いを理解することは重要です。  
その違いがわからない場合は、ざっと[the official React docs]（https://facebook.github.io/react/docs/interactivity-and-dynamic-uis.html）を読んでね。

<!-- ## Step 3: Identify The Minimal (but complete) Representation Of UI State -->
## Step 3: UIのstateの最小限(同時に完璧でもある)の表示を特定する

<!-- To make your UI interactive, you need to be able to trigger changes to your underlying data model. React makes this easy with **state**.

To build your app correctly, you first need to think of the minimal set of mutable state that your app needs. The key here is DRY: *Don't Repeat Yourself*. Figure out the absolute minimal representation of the state your application needs and compute everything else you need on-demand. For example, if you're building a TODO list, just keep an array of the TODO items around; don't keep a separate state variable for the count. Instead, when you want to render the TODO count, simply take the length of the TODO items array.

Think of all of the pieces of data in our example application. We have: -->


インタラクティブなUIを作成するには、基礎となるデータモデルの変更をトリガできる必要があります。   
Reactは** state **でこれを簡単にします。

アプリケーションを正しく構築するには、まずアプリケーションに必要な一連の変更を最小限で考える必要があります。  
その鍵はDRY原則です:  *Don't Repeat Yourself*。 
アプリケーションが必要とするstateを絶対最小限に表現し、  
オンデマンドで必要なもの以外はすべて計算します。  
たとえば、TODOリストを作成する場合は、TODOアイテムの配列を保持してください。  
カウントのために別のstateの変数を保持しないでください。  
代わりに、TODO数を表示する場合は、単にTODO項目配列のlengthを取ってください。  

サンプルアプリケーションのデータ内の一つ一つを考えてみると、以下を持っていますね:

<!-- 
  * The original list of products
  * The search text the user has entered
  * The value of the checkbox
  * The filtered list of products
-->

  * 製品のリスト
  * ユーザが入力した検索ワード
  * チェックボックスの値
  * フィルタされた製品のリスト

<!-- Let's go through each one and figure out which one is state. Simply ask three questions about each piece of data: -->
どれがstateかあててみよう。簡単な3つのチェックでわかります:  

<!--
  1. Is it passed in from a parent via props? If so, it probably isn't state.
  2. Does it remain unchanged over time? If so, it probably isn't state.
  3. Can you compute it based on any other state or props in your component? If so, it isn't state.
-->

  1. それは親からpropsとして渡された？ そうだとしたらstateではない
  2. 徐々に変化しない？ そうだとしたらstateではない
  3. コンポーネントの中で他のstateや、propsに基づいて計算ができる？ そうだとしたらstateではない


<!-- The original list of products is passed in as props, so that's not state. The search text and the checkbox seem to be state since they change over time and can't be computed from anything. And finally, the filtered list of products isn't state because it can be computed by combining the original list of products with the search text and value of the checkbox.

So finally, our state is: -->

製品の元のリストはpropとして渡されるので、それはstateではありません。  
検索テキストとチェックボックスは時間の経過とともに変化するため、また何かから計算することはできないため、stateと思われます。  
最後に、フィルタリングされた製品リストは、元の製品リストと検索テキストとチェックボックスの値を組み合わせて計算できるため、stateではありません。

つまり、stateは以下のものです:

<!--
  * The search text the user has entered
  * The value of the checkbox
-->
  * ユーザが入力した検索ワード
  * チェックボックスの値

<!-- ## Step 4: Identify Where Your State Should Live -->
## Step 4: ステートが生存する場所を特定します

<p data-height="600" data-theme-id="0" data-slug-hash="ORzEkG" data-default-tab="js" data-user="lacker" data-embed-version="2" class="codepen">See the Pen <a href="http://codepen.io/lacker/pen/ORzEkG/">Thinking In React: Step 4</a> by Kevin Lacker (<a href="http://codepen.io/lacker">@lacker</a>) on <a href="http://codepen.io">CodePen</a>.</p>

<!-- OK, so we've identified what the minimal set of app state is. Next, we need to identify which component mutates, or *owns*, this state.

Remember: React is all about one-way data flow down the component hierarchy. It may not be immediately clear which component should own what state. **This is often the most challenging part for newcomers to understand,** so follow these steps to figure it out:

For each piece of state in your application: -->

これで、アプリ状態の最小限の設定がわかりました。次に、どのコンポーネントがこの状態をかえるか、または*所有*するかを特定する必要があります。

覚えておくべきこと: Reactはすべて、コンポーネント階層を降りていく一方向のデータフローです。  
どのコンポーネントがどの状態を所有すべきかはすぐには分かりません。 **ここが、ビギナーがが理解するのに一番大変な部分っす**  
理解するためには以下の手順に従ってください:

アプリケーションの各stateについて：

<!--
  * Identify every component that renders something based on that state.
  * Find a common owner component (a single component above all the components that need the state in the hierarchy).
  * Either the common owner or another component higher up in the hierarchy should own the state.
  * If you can't find a component where it makes sense to own the state, create a new component simply for holding the state and add it somewhere in the hierarchy above the common owner component.
-->

  * stateに基づいてなにかしらを表示するコンポーネントをすべて確認する
  * 共通のオーナーコンポーネント(階層のなかでstateを必要とするすべてのコンポーネントの上にある)を探してください
  * 共通のオーナーまたは上位階層の別のコンポーネントのいずれかがstateを所有する必要があります
  * stateを所有すべきコンポーネントが見つからない場合は、単にstateを保持するための新しいコンポーネントを作成し、共通所有者コンポーネントの上の階層のどこかに追加します。

<!-- Let's run through this strategy for our application: -->
この戦略で実行してみる:

<!-- 
  * `ProductTable` needs to filter the product list based on state and `SearchBar` needs to display the search text and checked state.
  * The common owner component is `FilterableProductTable`.
  * It conceptually makes sense for the filter text and checked value to live in `FilterableProductTable`
-->
  * `ProductTable`はstateに基づいて商品リストをフィルタリングする必要があり、` SearchBar`は検索テキストとチェックstateを表示する必要があります。
  * 共通のオーナーコンポーネントは`FilterableProductTable`です
  * 概念的には、フィルタテキストとチェックされた値が `FilterableProductTable`の中に生存します

<!-- Cool, so we've decided that our state lives in `FilterableProductTable`. First, add an instance property `this.state = {filterText: '', inStockOnly: false}` to `FilterableProductTable`'s `constructor` to reflect the initial state of your application. Then, pass `filterText` and `inStockOnly` to `ProductTable` and `SearchBar` as a prop. Finally, use these props to filter the rows in `ProductTable` and set the values of the form fields in `SearchBar`.

You can start seeing how your application will behave: set `filterText` to `"ball"` and refresh your app. You'll see that the data table is updated correctly. -->

いい感じです、stateは`FilterableProductTable`の中にあると判断しました。  
最初に、インスタンスプロパティ `this.state = {filterText： ''、inStockOnly：false}`を  
`FilterableProductTable`の` constructor`に追加して、アプリケーションの初期状態を反映させます。  
次に、`filterText`と`inStockOnly`を `ProductTable`と` SearchBar`にpropとして渡します。  
最後に、これらのpropを使用して `ProductTable`の行をフィルタリングし、  
`SearchBar`のフォームフィールドの値を設定します。  

アプリケーションの振る舞いを見ることができます:  `filterText`を`"ball"`にてアプリをリフレッシュしてください。  
データテーブルが正しく更新されていることがわかります。  

<!-- ## Step 5: Add Inverse Data Flow -->
## Step 5: 逆のデータフローの追加

<p data-height="265" data-theme-id="0" data-slug-hash="qRqmjd" data-default-tab="js,result" data-user="rohan10" data-embed-version="2" data-pen-title="Thinking In React: Step 5" class="codepen">See the Pen <a href="http://codepen.io/rohan10/pen/qRqmjd">Thinking In React: Step 5</a> on <a href="http://codepen.io">CodePen</a>.</p>

<!-- So far, we've built an app that renders correctly as a function of props and state flowing down the hierarchy. Now it's time to support data flowing the other way: the form components deep in the hierarchy need to update the state in `FilterableProductTable`.

React makes this data flow explicit to make it easy to understand how your program works, but it does require a little more typing than traditional two-way data binding.

If you try to type or check the box in the current version of the example, you'll see that React ignores your input. This is intentional, as we've set the `value` prop of the `input` to always be equal to the `state` passed in from `FilterableProductTable`.

Let's think about what we want to happen. We want to make sure that whenever the user changes the form, we update the state to reflect the user input. Since components should only update their own state, `FilterableProductTable` will pass callbacks to `SearchBar` that will fire whenever the state should be updated. We can use the `onChange` event on the inputs to be notified of it. The callbacks passed by `FilterableProductTable` will call `setState()`, and the app will be updated.

Though this sounds complex, it's really just a few lines of code. And it's really explicit how your data is flowing throughout the app. -->

これまでは、propの関数のとおり正しくレンダリングするアプリを作成し、stateは階層の下に流れました。  
今度は、データを別の方法で流すことをサポートする時間です:   
階層の深いフォームコンポーネントは、 `FilterableProductTable`のstateを更新する必要があります。  

Reactは、このデータフローを明示的にして、プログラムの仕組みを理解しやすくしますが、従来の双方向データバインディングよりも少しタイピングが必要です。

現在のバージョンの例で入力するか、チェックボックスをオンにすると、Reactが入力を無視することがわかります。  
これは意図的なもので、 `input`の` value` propは `FilterableProductTable`から渡された` state`と常に等しくなるように設定しています。

何をしたいのか考えてみましょう。  
ユーザーがフォームを変更するたびに、ユーザー入力を反映するようにstateを更新する必要があります。  
コンポーネントは自分の状態だけを更新する必要があるので、 `FilterableProductTable`は` SearchBar`にコールバックを渡します。  
このコールバックはstateを更新する必要があるときは常に起動します。  
入力に対して`onChange`イベントを使用して通知することができます。    
`FilterableProductTable`によって渡されたコールバックは` setState（） `を呼び出し、アプリケーションは更新されます。

これは複雑に思えますが、ほんの数行のコードです。  
そして、データがアプリ全体でどのように流れているかは実にに明白です。

<!-- ## And That's It -->
## これで終わり

<!-- Hopefully, this gives you an idea of how to think about building components and applications with React. While it may be a little more typing than you're used to, remember that code is read far more than it's written, and it's extremely easy to read this modular, explicit code. As you start to build large libraries of components, you'll appreciate this explicitness and modularity, and with code reuse, your lines of code will start to shrink. :) -->

願わくば、Reactを使ってコンポーネントやアプリケーションを構築する方法を考えるアイデアとなってほしいです。  
以前よりも少し多くタイピングするかもしれませんが、実際に書かれたコードよりもはるかに多くが読み込まれていることを覚えておいてください。  
このモジュラと明示的なコードを読むのは非常に簡単です。あなたがコンポーネントの大きなライブラリを構築し始めると、  
この明確さとモジュール性に感謝し、コードの再利用によって、コード行が縮小し始めるでしょう:)
