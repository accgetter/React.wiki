# イベントハンドリング

ReactエレメントのイベントハンドリングはとてもDOMのそれと似ています。  
幾つかの構文上の違いはありますが:  
* Reactのイベントはキャメルケースで命名される
* JSXとして文字列でなくfunctionをイベントハンドラとして渡します

例えば、このHTML:  
```
<button onclick="activateLasers()">
  Activate Lasers
</button>
```
これは若干Reactでは異なります:  
```
<button onClick={activateLasers}>
  Activate Lasers
</button>
```

Another difference is that you cannot return false to prevent default behavior in React. You must call preventDefault explicitly. For example, with plain HTML, to prevent the default link behavior of opening a new page, you can write:

もう一つの違いとしては、Reactでは初期動作を防ぐ"return false"はできないことです。  
必ず明確にpreventDefaultをコールする必要があることです。  
例えば、プレーンのHTMLでaタグリンクが新しいページを表示することを防ぐには、このように書きます:  

```
<a href="#" onclick="console.log('The link was clicked.'); return false">
  Click me
</a>
```
Reactではこのようにします:  
```
function ActionLink() {

  function handleClick(e) {
    e.preventDefault();
    console.log('The link was clicked.');
  }

  return (
    <a href="#" onClick={handleClick}>
      Click me
    </a>
  );
}
```

Here, e is a synthetic event. React defines these synthetic events according to the W3C spec, so you don't need to worry about cross-browser compatibility. See the SyntheticEvent reference guide to learn more.

When using React you should generally not need to call addEventListener to add listeners to a DOM element after it is created. Instead, just provide a listener when the element is initially rendered.

When you define a component using an ES6 class, a common pattern is for an event handler to be a method on the class. For example, this Toggle component renders a button that lets the user toggle between "ON" and "OFF" states:


ここで、e は模造的なイベントです。 React 定義では、模造的なイベントはW3C仕様に準拠していて、クロスブラウザの互換性を心配する必要がありません。
模造的イベントについて詳しく知りたい方はここをみてください。  

Reactを使う時は、
