<!-- React has a powerful composition model, and we recommend using composition instead of inheritance to reuse code between components.

In this section, we will consider a few problems where developers new to React often reach for inheritance, and show how we can solve them with composition. -->

Reactは強力な構成型モデルなので、 コンポーネント間でコードを再利用する場合継承の代わりに使用する事をお勧めします。  
このセクションでは、新たにReactを使用する際の継承の問題について考え、構成型モデルでどのように解決するかみてみましょう。  


## Containment

<!-- Some components don't know their children ahead of time. This is especially common for components like `Sidebar` or `Dialog` that represent generic "boxes".

We recommend that such components use the special `children` prop to pass children elements directly into their output: -->
コンポーネントでは最初にどのような子コンポーネントをもつか知る事のできない場合もあります。  
`Sidebar`や`Dialog`のようなよくある"boxes"では特にそうだと思います。  


```js{4}
function FancyBorder(props) {
  return (
    <div className={'FancyBorder FancyBorder-' + props.color}>
      {props.children}
    </div>
  );
}
```

<!-- This lets other components pass arbitrary children to them by nesting the JSX: -->
この例は、ネストしたJSXでも他のコンポーネントに渡せます:  

```js{4-9}
function WelcomeDialog() {
  return (
    <FancyBorder color="blue">
      <h1 className="Dialog-title">
        Welcome
      </h1>
      <p className="Dialog-message">
        Thank you for visiting our spacecraft!
      </p>
    </FancyBorder>
  );
}
```

[Try it on CodePen.](http://codepen.io/gaearon/pen/ozqNOV?editors=0010)

<!-- Anything inside the `<FancyBorder>` JSX tag gets passed into the `FancyBorder` component as a `children` prop. Since `FancyBorder` renders `{props.children}` inside a `<div>`, the passed elements appear in the final output.

While this is less common, sometimes you might need multiple "holes" in a component. In such cases you may come up with your own convention instead of using `children`: -->
`<FancyBorder>`内全部のJSXタグを`FancyBorder`コンポーネントに`children` prop として渡します。   
`FancyBorder`が`{props.children}`を`<div>`の中で描画するので, 渡された要素は最終的な表示で出力されます。  

```js{5,8,18,21}
function SplitPane(props) {
  return (
    <div className="SplitPane">
      <div className="SplitPane-left">
        {props.left}
      </div>
      <div className="SplitPane-right">
        {props.right}
      </div>
    </div>
  );
}

function App() {
  return (
    <SplitPane
      left={
        <Contacts />
      }
      right={
        <Chat />
      } />
  );
}
```

[Try it on CodePen.](http://codepen.io/gaearon/pen/gwZOJp?editors=0010)

<!-- React elements like `<Contacts />` and `<Chat />` are just objects, so you can pass them as props like any other data. -->
`<Contacts />`や`<Chat />`のようなReactの要素はオブジェクトなので、propsとして他のデータと同じように渡す事ができます。  

## Specialization

<!-- Sometimes we think about components as being "special cases" of other components. For example, we might say that a `WelcomeDialog` is a special case of `Dialog`.

In React, this is also achieved by composition, where a more "specific" component renders a more "generic" one and configures it with props: -->
たまに、例外的なコンポーネントについて考えます。例えば、`WelcomeDialog`を特別な`Dialog`としてみましょう。   

```js{5,8,16-18}
function Dialog(props) {
  return (
    <FancyBorder color="blue">
      <h1 className="Dialog-title">
        {props.title}
      </h1>
      <p className="Dialog-message">
        {props.message}
      </p>
    </FancyBorder>
  );
}

function WelcomeDialog() {
  return (
    <Dialog
      title="Welcome"
      message="Thank you for visiting our spacecraft!" />
  );
}
```

[Try it on CodePen.](http://codepen.io/gaearon/pen/kkEaOZ?editors=0010)

<!-- Composition works equally well for components defined as classes: -->
構成型モデルはクラスとして定義されたコンポーネントで同じように効果を発揮します:  

```js{10,27-31}
function Dialog(props) {
  return (
    <FancyBorder color="blue">
      <h1 className="Dialog-title">
        {props.title}
      </h1>
      <p className="Dialog-message">
        {props.message}
      </p>
      {props.children}
    </FancyBorder>
  );
}

class SignUpDialog extends React.Component {
  constructor(props) {
    super(props);
    this.handleChange = this.handleChange.bind(this);
    this.handleSignUp = this.handleSignUp.bind(this);
    this.state = {login: ''};
  }

  render() {
    return (
      <Dialog title="Mars Exploration Program"
              message="How should we refer to you?">
        <input value={this.state.login}
               onChange={this.handleChange} />
        <button onClick={this.handleSignUp}>
          Sign Me Up!
        </button>
      </Dialog>
    );
  }

  handleChange(e) {
    this.setState({login: e.target.value});
  }

  handleSignUp() {
    alert(`Welcome aboard, ${this.state.login}!`);
  }
}
```

[Try it on CodePen.](http://codepen.io/gaearon/pen/gwZbYa?editors=0010)

## So What About Inheritance?

<!-- At Facebook, we use React in thousands of components, and we haven't found any use cases where we would recommend creating component inheritance hierarchies.

Props and composition give you all the flexibility you need to customize a component's look and behavior in an explicit and safe way. Remember that components may accept arbitrary props, including primitive values, React elements, or functions.

If you want to reuse non-UI functionality between components, we suggest extracting it into a separate JavaScript module. The components may import it and use that function, object, or a class, without extending it. -->
Facebookでは、何千ものコンポーネントを使っていて、継承された階層型のコンポーネントを使うべき箇所はありません。  
Props と 構成型モデルは柔軟なカスタマイズ性を明確で安全な方法で提供してくれます。  
コンポーネントは大体どんなpropsも受け取れる事を忘れないでください、プリミティブな値でも、Reactの要素でも、関数でもOKです。  
もし、コンポーネント間でUIでない機能を再利用したい場合は、Javascriptの形式で取り出す事をお勧めします。  
コンポーネントはそれをインポートし、ファンクションでも、オブジェクトでも、クラスでも拡張する事なしに利用する事ができます。  

