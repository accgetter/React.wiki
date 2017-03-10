# リストとキー

最初にjavascriptでlistsをどのように作るか見てみましょう。
下のコードで、数字の配列と、その値を取る為に、map()ファンクションを使います。
doubleの変数をログ出力する為にmap()ファンクションで新しい配列をアサインします:
```
const numbers = [1, 2, 3, 4, 5];
const doubled = numbers.map((number) => number * 2);
console.log(doubled);
```
このコードは[2, 4, 6, 8, 10]をコンソールに出力します。

Reactでは、配列を要素のリストに変形することはほぼ同じです。

## 複数コンポーネントのレンダリング
