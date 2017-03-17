<!-- HTML form elements work a little bit differently from other DOM elements in React, because form elements naturally keep some internal state. For example, this form in plain HTML accepts a single name: -->

formタグ要素は必然的に幾つかの内部ステートを保持するので、  
Reactではformタグ要素は少し他のDOM要素とは異なった動きをします。  
例えば、次のプレーンHTMLのformは単一のnameという項目を受けていれます:  
```html
<form>
  <label>
    Name:
    <input type="text" name="name" />
  </label>
  <input type="submit" value="Submit" />
</form>
```

<!-- This form has the default HTML form behavior of browsing to a new page when the user submits the form. If you want this behavior in React, it just works. But in most cases, it's convenient to have a JavaScript function that handles the submission of the form and has access to the data that the user entered into the form. The standard way to achieve this is with a technique called "controlled components".-->

このフォームはユーザがサブミットした時に新しいページを開くというデフォルトのHTMLのformの挙動となります。  
この挙動はReactでもしっかり対応しています。しかし大半は、  
Javascriptのformのsubmissionを制御するファンクションが便利で、  
ユーザがformに入力したデータ参照が可能です。  
これを達成するスタンダードな方法は、"controlled components"とよばれる技術です。  

## Controlled Components

<!-- In HTML, form elements such as `<input>`, `<textarea>`, and `<select>` typically maintain their own state and update it based on user input. In React, mutable state is typically kept in the state property of components, and only updated with [`setState()`](/react/docs/react-component.html#setstate).-->

HTMLで、例えば`<input>`, `<textarea>`, や `<select>`のようなform要素は典型的にステートを維持し、  
ユーザの入力によって更新される。  
Reactでは、柔軟なステートは典型的にコンポーネントのプロパティの状態の中で保たれ、  
[`setState()`](/react/docs/react-component.html#setstate) 関数によってのみ更新されます。  

<!-- We can combine the two by making the React state be the "single source of truth". Then the React component that renders a form also controls what happens in that form on subsequent user input. An input form element whose value is controlled by React in this way is called a "controlled component".-->

Reactのステートを"single source of truth(真の単一ソース)"にする事で2つをつなげる事ができます。  
そしてReactのコンポーネントはformを描画し、  
その後のユーザの入力で何が起こっても、コントールします。  
このようにReactによって入力された値が制御されるinput要素は、"controlled component" と呼ばれます。  

<!-- For example, if we want to make the previous example log the name when it is submitted, we can write the form as a controlled component: -->

例えば、前の例でサブミットされた際に名前の記録をする場合、  
controlled componentとしてformを書く事ができます:  

```javascript{4,10-12,24}
class NameForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {value: ''};

    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({value: event.target.value});
  }

  handleSubmit(event) {
    alert('A name was submitted: ' + this.state.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" value={this.state.value} onChange={this.handleChange} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```
[CodePenで試す](https://codepen.io/gaearon/pen/VmmPgp?editors=0010)

<!-- Since the `value` attribute is set on our form element, the displayed value will always be `this.state.value`, making the React state the source of truth. Since `handleChange` runs on every keystroke to update the React state, the displayed value will update as the user types. -->

`value` はform要素の上でセットされました、表示された値は常に `this.state.value`です。  
React stateの真のソース化です。  
キー入力の度にReact stateの更新のために`handleChange`が起動します。  

<!-- With a controlled component, every state mutation will have an associated handler function. This makes it straightforward to modify or validate user input. For example, if we wanted to enforce that names are written with all uppercase letters, we could write `handleChange` as: -->

"controlled component" では、ステートの変化はhandlerファンクションにひもづけられています。  
それの方法は、入力項目の修正またはバリデートの為には、わかりやすい方法です。  
例えば、 nameを大文字で入力させたい場合、`handleChange`で次のように書きます:  
```javascript{2}
handleChange(event) {
  this.setState({value: event.target.value.toUpperCase()});
}
```

## The textarea Tag

<!-- In HTML, a `<textarea>` element defines its text by its children: -->
HTMLでは`<textarea>`要素はその子要素によって定義されます:  
```html
<textarea>
  Hello there, this is some text in a text area
</textarea>
```

<!-- In React, a `<textarea>` uses a `value` attribute instead. This way, a form using a `<textarea>` can be written very similarly to a form that uses a single-line input: -->

Reactでは`<textarea>`要素は`value`属性を使うやり方です。  
このやり方では、formでの`<textarea>`は通常のformがinputを一行で書くのと同様です。  

```javascript{4-6,12-14,26}
class EssayForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'Please write an essay about your favorite DOM element.'
    };

    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({value: event.target.value});
  }

  handleSubmit(event) {
    alert('An essay was submitted: ' + this.state.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <textarea value={this.state.value} onChange={this.handleChange} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```

<!-- Notice that `this.state.value` is initialized in the constructor, so that the text area starts off with some text in it. -->

テキストエリアに何らかのテキストを表示するため、  
`this.state.value`はコンストラクタで初期化されている事に気づきます。  

## The select Tag

<!-- In HTML, `<select>` creates a drop-down list. For example, this HTML creates a drop-down list of flavors: -->

HTMLでは、`<select>`要素はドロップダウンリストを作ります。  
例えば、このHTMLは味付けのドロップダウンリストを作成します:  
```html
<select>
  <option value="grapefruit">Grapefruit</option>
  <option value="lime">Lime</option>
  <option selected value="coconut">Coconut</option>
  <option value="mango">Mango</option>
</select>
```

<!-- Note that the Coconut option is initially selected, because of the `selected` attribute. React, instead of using this `selected` attribute, uses a `value` attribute on the root `select` tag. This is more convenient in a controlled component because you only need to update it in one place. For example: -->

`selected`属性によって初期ではココナッツが選択状態になっていることに注目してください。  
Reactでは、`selected`属性の代わりに、`value`属性rootの`select`tagで使用します。     
それは、一箇所だけで更新が必要となるので、controlled componentではより便利です。  
例:  
```javascript{4,10-12,24}
class FlavorForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {value: 'coconut'};

    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({value: event.target.value});
  }

  handleSubmit(event) {
    alert('Your favorite flavor is: ' + this.state.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Pick your favorite La Croix flavor:
          <select value={this.state.value} onChange={this.handleChange}>
            <option value="grapefruit">Grapefruit</option>
            <option value="lime">Lime</option>
            <option value="coconut">Coconut</option>
            <option value="mango">Mango</option>
          </select>
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```
[CodePenで試す](https://codepen.io/gaearon/pen/JbbEzX?editors=0010)

<!-- Overall, this makes it so that `<input type="text">`, `<textarea>`, and `<select>` all work very similarly - they all accept a `value` attribute that you can use to implement a controlled component. -->

全般的に、`<input type="text">`, `<textarea>`, と `<select>` はすべて同様です。  
これらはcontrolled componentを利用するために`value`属性を使用します。  

## Handling Multiple Inputs

<!-- When you need to handle multiple controlled `input` elements, you can add a `name` attribute to each element and let the handler function choose what to do based on the value of `event.target.name`. -->
<!-- For example: -->

複数の`input`要素を扱う時、`name`属性を使いましょう。  
それぞれの要素でハンドラーに何をさせるか、`event.target.name`の値に基づいて行います。
例:  
```javascript{15,18,28,37}
class Reservation extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      isGoing: true,
      numberOfGuests: 2
    };

    this.handleInputChange = this.handleInputChange.bind(this);
  }

  handleInputChange(event) {
    const target = event.target;
    const value = target.type === 'checkbox' ? target.checked : target.value;
    const name = target.name;

    this.setState({
      [name]: value
    });
  }

  render() {
    return (
      <form>
        <label>
          Is going:
          <input
            name="isGoing"
            type="checkbox"
            checked={this.state.isGoing}
            onChange={this.handleInputChange} />
        </label>
        <br />
        <label>
          Number of guests:
          <input
            name="numberOfGuests"
            type="number"
            value={this.state.numberOfGuests}
            onChange={this.handleInputChange} />
        </label>
      </form>
    );
  }
}
```
[CodePenで試す](https://codepen.io/gaearon/pen/wgedvV?editors=0010)

<!-- Note how we used the ES6 [computed property name](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Object_initializer#Computed_property_names) syntax to update the state key corresponding to the given input name: -->

inputのnameに相当するstate keyの更新のために、  
どうやってES6の[computed property name](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/Object_initializer#Computed_property_names)シンタックスを使うか覚えておきましょう:  
```js{2}
this.setState({
  [name]: value
});
```

<!-- It is equivalent to this ES5 code: -->
これはES5で書いた場合:  
```js{2}
var partialState = {};
partialState[name] = value;
this.setState(partialState);
```

<!-- Also, since `setState()` automatically [merges a partial state into the current state](/react/docs/state-and-lifecycle.html#state-updates-are-merged), we only needed to call it with the changed parts. -->
また、`setState()`は自動で[部分的なステートを現在のステートにマージ](/react/docs/state-and-lifecycle.html#state-updates-are-merged)し、
変更があった場合だけ呼ぶ必要があります。

## Alternatives to Controlled Components

<!-- It can sometimes be tedious to use controlled components, because you need to write an event handler for every way your data can change and pipe all of the input state through a React component. This can become particularly annoying when you are converting a preexisting codebase to React, or integrating a React application with a non-React library. In these situations, you might want to check out [uncontrolled components](/react/docs/uncontrolled-components.html), an alternative technique for implementing input forms. -->

controlled componetsは時に面倒です。  
dataを変更するためいつもイベントハンドラーを書く必要があり、Reactコンポーネントを通して、  
すべてのinputのステートにつなげる必要がある。  
これは既存コードをReactにコンバートするときに、とくに悩みの種になります。  
または、Reactのアプリと、Reactでないライブラリを統合する時とかも。  
これらのケースでは、[uncontrolled components](/react/docs/uncontrolled-components.html)をよく調べて、  
別の技術を模索したほうがいいかもしれない。

