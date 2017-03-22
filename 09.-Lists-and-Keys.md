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

You can build collections of elements and include them in JSX using curly braces {}.

Below, we loop through the numbers array using the Javascript map() function. We return an <li> element for each item. Finally, we assign the resulting array of elements to listItems:

要素のコレクションを作って、JSX内の{}に含めることができます。
以下は、Javascriptのmap()を使って数値の配列をループさせます。
`<li>`タグを都度返却します。
最終的に、結果として要素の配列をlistItem変数にアサインします。:

```
const numbers = [1, 2, 3, 4, 5];
const listItems = numbers.map((number) =>
  <li>{number}</li>
);
```

We include the entire listItems array inside a <ul> element, and render it to the DOM:
listItemそのものを<ul>タグの中に入れDOMに描画します。:
```
ReactDOM.render(
  <ul>{listItems}</ul>,
  document.getElementById('root')
);
```
Try it on CodePen.

This code displays a bullet list of numbers between 1 and 5.
CodePedで試してみてください。このソースコードでは1-5のリストが表示されます。

## 基本的なリストコンポーネント

Usually you would render lists inside a component.
We can refactor the previous example into a component that accepts an array of numbers and outputs an unordered list of elements.
通常、コンポーネントの中でリストを描画されたいと思います。
さっきのサンプルコードは数値の配列を受け取り、順不同の要素のリストをアウトプットするコンポーネントにリファクタリングできます。
```
function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    <li>{number}</li>
  );
  return (
    <ul>{listItems}</ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```

When you run this code, you'll be given a warning that a key should be provided for list items. A "key" is a special string attribute you need to include when creating lists of elements. We'll discuss why it's important in the next section.
Let's assign a key to our list items inside numbers.map() and fix the missing key issue.
このコードを実行するとき、keyが提供されるべきとのwarningが出ます。key とは、要素のリストを作る際に必要な特別な属性です。
なぜそれが重要なのか次のセクションで議論しましょう。
さあ、keyをnumbers.map()の中のlist itemにkeyを設定し、この問題をfixさせましょう。

```
function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    <li key={number.toString()}>
      {number}
    </li>
  );
  return (
    <ul>{listItems}</ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```
## Keys

Keys help React identify which items have changed, are added, or are removed. Keys should be given to the elements inside the array to give the elements a stable identity:

KeyはReactが追加なり、削除なり、変更されたitemを認識するために必要です。
Keyは要素に安定的なidを持たせるために、配列の中で要素に付与すべきです。

```
const numbers = [1, 2, 3, 4, 5];
const listItems = numbers.map((number) =>
  <li key={number.toString()}>
    {number}
  </li>
);
```
The best way to pick a key is to use a string that uniquely identifies a list item among its siblings. Most often you would use IDs from your data as keys:

keyを生成する一番いい方法は、リストアイテムの中にある、ユニークな文字列を使うことです。ほとんどの場合、データのkeyをIDとして使いたいと思います。

```
const todoItems = todos.map((todo) =>
  <li key={todo.id}>
    {todo.text}
  </li>
);
```
When you don't have stable IDs for rendered items, you may use the item index as a key as a last resort:
安定的なIDがない場合、itemのindexを頼みの綱として使うこともあるでしょう。
```
const todoItems = todos.map((todo, index) =>
  // Only do this if items have no stable IDs
  <li key={index}>
    {todo.text}
  </li>
);
```
We don't recommend using indexes for keys if the items can reorder, as that would be slow. You may read an in-depth explanation about why keys are necessary if you're interested.
もし、itemが並べ替えできる場合は、indexを使うことはやめたほうがよいです。遅くなります。
興味があるなら<in-depth explanation about why keys are necessary> を読んでみてください。



## Extracting Components with Keys
## key付きのコンポーネントの抽出

Keys only make sense in the context of the surrounding array.
For example, if you extract a ListItem component, you should keep the key on the <ListItem /> elements in the array rather than on the root <li> element in the ListItem itself.

Keyは配列周りの文脈でのみ意味をなすものです。
例えば、もしListItemコンポーネントを抽出するとき、ListItem自身の中のrootである<li>要素よりも配列の中の<ListItem />要素の上でkeyを保つべき

Example: Incorrect Key Usage
例: Keyの間違った使い方
```
function ListItem(props) {
  const value = props.value;
  return (
    // Wrong! There is no need to specify the key here:
    <li key={value.toString()}>
      {value}
    </li>
  );
}

function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    // Wrong! The key should have been specified here:
    <ListItem value={number} />
  );
  return (
    <ul>
      {listItems}
    </ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```


Example: Correct Key Usage
例: Keyの正しい使い方

```
function ListItem(props) {
  // Correct! There is no need to specify the key here:
  return <li>{props.value}</li>;
}

function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    // Correct! Key should be specified inside the array.
    <ListItem key={number.toString()}
              value={number} />
  );
  return (
    <ul>
      {listItems}
    </ul>
  );
}

const numbers = [1, 2, 3, 4, 5];
ReactDOM.render(
  <NumberList numbers={numbers} />,
  document.getElementById('root')
);
```
Try it on CodePen.
A good rule of thumb is that elements inside the map() call need keys.
CodePenで試してください。
いけているルールは、map()の中で要素にkeyをセットすることです。


## Keys Must Only Be Unique Among Siblings
## Keyはただユニークであるべき

Keys used within arrays should be unique among their siblings. However they don't need to be globally unique. We can use the same keys when we produce two different arrays:

配列の中で使われるkeyはその中でユニークにすべきです。
しかし、グローバルなユニークである必要はありません。
同じkeyを異なる二つの配列で使ってもOKです。

```

function Blog(props) {
  const sidebar = (
    <ul>
      {props.posts.map((post) =>
        <li key={post.id}>
          {post.title}
        </li>
      )}
    </ul>
  );
  const content = props.posts.map((post) =>
    <div key={post.id}>
      <h3>{post.title}</h3>
      <p>{post.content}</p>
    </div>
  );
  return (
    <div>
      {sidebar}
      <hr />
      {content}
    </div>
  );
}

const posts = [
  {id: 1, title: 'Hello World', content: 'Welcome to learning React!'},
  {id: 2, title: 'Installation', content: 'You can install React from npm.'}
];
ReactDOM.render(
  <Blog posts={posts} />,
  document.getElementById('root')
);
```
Try it on CodePen.
Keys serve as a hint to React but they don't get passed to your components. If you need the same value in your component, pass it explicitly as a prop with a different name:

CodePenで試してみてください

keyはヒントとしてReactに渡されますが、 コンポーネントを飛び越えることはありません。
コンポーネントの中で同じ値が必要な場合、propに別名で入れて明確に渡してください。
```
const content = posts.map((post) =>
  <Post
    key={post.id}
    id={post.id}
    title={post.title} />
);
```

With the example above, the Post component can read props.id, but not props.key.
上記の例では、Postコンポーネントはprops.idを参照できますが、props.keyとは異なります。

## Embedding map() in JSX
## JSX内へmap()を組み込む

In the examples above we declared a separate listItems variable and included it in JSX:
下記の例では、分離したlistItem変数を定義し、JSXの中に入れています。

```
function NumberList(props) {
  const numbers = props.numbers;
  const listItems = numbers.map((number) =>
    <ListItem key={number.toString()}
              value={number} />
  );
  return (
    <ul>
      {listItems}
    </ul>
  );
}
```

JSX allows embedding any expressions in curly braces so we could inline the map() result:
JSXは{}の中ではどんな表現も可能です。なのでmap()の結果もinlineできます。

```
function NumberList(props) {
  const numbers = props.numbers;
  return (
    <ul>
      {numbers.map((number) =>
        <ListItem key={number.toString()}
                  value={number} />
      )}
    </ul>
  );
}
```

Try it on CodePen.

Sometimes this results in clearer code, but this style can also be abused. Like in JavaScript, it is up to you to decide whether it is worth extracting a variable for readability. Keep in mind that if the map() body is too nested, it might be a good time to extract a component.


CodePenで試してください。
時に、クリアなコードになりますが、しかしこのスタイルは乱用されることもあります。Javascriptのように可読性のために変数の抽出に価値を持たせるかどうかはあなた次第です。
map()関数のはかなりネストすることを肝に銘じておいてください、それは[コンポーネントを抽出する](https://facebook.github.io/react/docs/components-and-props.html#extracting-components)にはいい機会だと思います。
