## [1. Create a Simple JSX Element](#react-1)  
JSX is a syntactic extension of JavaScript. Meaning, you can write JavaScript directly within JSX using curly braces.<br>
For example, ``` { 'this is treated as JavaScript code' } ``` 

### Answer
```javascript
const JSX = <h1>Hello JSX!</h1>;
ReactDOM.render(JSX, document.getElementById('root'));
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [2. Create a Complex JSX Element](#react-2) 
JSX must return one single element. So for nested JSX, one parent element should wrap all of the other levels of nested elements. For example, <br>
Correct format of JSX: <br>
```
<div>
  <p>Paragraph One</p>
  <p>Paragraph Two</p>
  <p>Paragraph Three</p>
</div>
```
Incorrect format of JSX:
```
<p>Paragraph One</p>
<p>Paragraph Two</p>
<p>Paragraph Three</p>
```

### Question
Define a new constant JSX that renders a div which contains the following elements in order: <br>
An "h1", a "p", and an unordered list that contains three li items. You can include any text you want within each element. 

### Answer
```javascript
let JSX =   <div>
                <h1>First</h1>
                <p>Second</p>
                <ul>
                    <li>1</li>
                    <li>2</li>
                    <li>3</li>
                </ul>
            </div>;
ReactDOM.render(JSX, document.getElementById('root'));
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [3. Add Comments in JSX](#react-3) 
To put comments inside JSX, use ```{/* */}``` to wrap around the text.

### Question
Add a comment somewhere within the provided div element, without modifying the existing h1 or p elements.

### Answer
```javascript
const JSX = (
  <div>
    <h1>{/*This is a block of JSX */}</h1>
    <p>{/*Here's a subtitle */}</p>
  </div>
);
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [4. Render HTML Elements to the DOM](#react-4) 
JSX can be directly rendered to HTML DOM using React's rendering API "ReactDOM".<br>
``` ReactDOM.render(componentToRender, targetNode) ```
componentToRender refers the the element(component) to render, targetNode refers the DOM node that you want to render the component to.

### Question
Use the ```ReactDOM.render()``` method to render this component to the page. You can pass defined JSX elements directly in as the first argument and use ```document.getElementById()``` to select the DOM node to render them to. There is a ```div``` with ```id='challenge-node'``` available for you to use. Make sure you don't change the JSX constant.

### Answer
```javascript
const JSX = (
  <div>
    <h1>Hello World</h1>
    <p>Lets render this to the DOM</p>
  </div>
);
// change code below this line
ReactDOM.render(JSX, document.getElementById('challenge-node'));

```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [5. Define an HTML Class in JSX](#react-5) 
In HTML, we use ```class``` to define a class. In JSX, use ```className``` instead. <br> 
All names used in HTML like ```onclick``` is used ```onClick``` in JSX. (Notice upper case) <br>
So, ```onchange``` becomes ```onChange``` in JSX.

### Question
Apply a class of myDiv to the div provided in the JSX code.

### Answer
```javascript
const JSX = (
  <div className="myDiv">
    <h1>Add a class to this div</h1>
  </div>
);
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [6. Learn About Self-Closing JSX Tags](#react-6)
In HTML, it is required to have open, closing tags like ```<div>``` and ```</div>```. But for some elements, it's not required like ```<br>```. <br>
In JSX, any element can have a self-closing tag and every element must be closed. <br>
For example, ```<br>``` must be like ```<br />```. <br>
Notice that, ```<div></div>``` can be written as ```<div />```. It's valid but cannot include anything within div.<br>

### Question
Fix the errors in the code editor so that it is valid JSX and successfully transpiles. 

### Answer
```javascript
const JSX = (
  <div>
    <h2>Welcome to React!</h2> <br />
    <p>Be sure to close all tags!</p>
    <hr />
  </div>
);
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [7. Create a Stateless Functional Component](#react-7)
Everything in React is **Component**. One way to create a component is by Javascript. <br>
In this way, **stateless functional component** is created. Stateless refers not to manage or track changes to that data. <br>
Before creating a component, notice that the name of components must start **capital**. <br>
For example, <br>
```javascript
const DemoComponent = function() {
  return (
    <div className='customClass' />
  );
};
```

### Question
The code editor has a function called MyComponent. Complete this function so it returns a single div element which contains some string of text.

### Answer
```javascript
const MyComponent = function() {
  return(
    <div>{"here's some string"}</div>
  );
}
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [8. Create a React Component](#react-8)
Another way to create a component is ```class``` syntax. For example, <br>
```javascript
class Kitten extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return ( <h1>Hi</h1> );
  }
}
```

### Question
```MyComponent``` is defined in the code editor using class syntax. Finish writing the render method so it returns a ```div``` element that contains an h1 with the text Hello React!.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return(
      <div>
        <h1>Hello React!</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [9. Create a Component with Composition](#react-9)
Assume you are creating an app with 3 components, a Navbar, Dashboard, and Footer. <br>
Then you must include these components in the parent component ```<App></App>```. For example, <br>
```
return (
<App>
  <Navbar />
  <Dashboard />
  <Footer />
</App>
)
```

### Question
In the code editor, there is a simple functional component called ```ChildComponent``` and a React component called ```ParentComponent```. Compose the two together by rendering the ```ChildComponent``` within the ```ParentComponent```. Make sure to close the ```ChildComponent``` tag with a forward slash.

### Answer
```javascript
const ChildComponent = () => {
  return (
    <div><p>I am the child</p></div>
  );
};

class ParentComponent extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h1>I am the parent</h1>
        <ChildComponent />
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [10. Use React to Render Nested Components](#react-10)
Component composition is one of React's powerful features.

### Question
There are two functional components defined in the code editor, called `TypesOfFruit` and `Fruits`. Take the `TypesOfFruit` component and compose it, or nest it, within the `Fruits` component. Then take the `Fruits` component and nest it within the `TypesOfFood` component. The result should be a child component, nested within a parent component, which is nested within a parent component of its own!

### Answer
```javascript
const TypesOfFruit = () => {
  return (
    <div>
      <h2>Fruits:</h2>
      <ul>
        <li>Apples</li>
        <li>Blueberries</li>
        <li>Strawberries</li>
        <li>Bananas</li>
      </ul>
    </div>
  );
};

const Fruits = () => {
  return (
    <div>
      { /* change code below this line */ }
      <TypesOfFruit />
      { /* change code above this line */ }
    </div>
  );
};

class TypesOfFood extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return (
      <div>
        <h1>Types of Food:</h1>
        { /* change code below this line */ }
        <Fruits />
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [11. Compose React Components](#react-11)
You can render JSX elements, stateless functional components, and ES6 class components within other components.

### Question
In the code editor, the `TypesOfFood` component is already rendering a component called `Vegetables`. Also, there is the `Fruits` component from the last challenge. <br>
Nest two components inside of `Fruits` — first `NonCitrus`, and then `Citrus`. Both of these components are provided for you in the background. Next, nest the `Fruits` class component into the `TypesOfFood` component, below the `h1` header and above `Vegetables`. The result should be a series of nested components, which uses two different component types.

### Answer
```javascript
class Fruits extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h2>Fruits:</h2>
        { /* change code below this line */ }
        <NonCitrus />
        <Citrus />
        { /* change code above this line */ }
      </div>
    );
  }
};

class TypesOfFood extends React.Component {
  constructor(props) {
     super(props);
  }
  render() {
    return (
      <div>
        <h1>Types of Food:</h1>
        { /* change code below this line */ }
        <Fruits />
        { /* change code above this line */ }
        <Vegetables />
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [12. Render a Class Component to the DOM](#react-12)
Here, we are trying to render React component to DOM. <br>
`ReactDOM.render(componentToRender, targetNode)` <br>
For JSX elements, you pass in the name of the element that you want to render. However, for React components, you need to use the same syntax as if you were rendering a nested component, for example
<br>
`ReactDOM.render(<ComponentToRender />, targetNode). ` <br>

### Question
Both the Fruits and `Vegetables` components are defined for you behind the scenes. Render both components as children of the `TypesOfFood` component, then render `TypesOfFood` to the DOM. There is a div with `id='challenge-node'` available for you to use.

### Answer
```javascript
class TypesOfFood extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h1>Types of Food:</h1>
        {/* change code below this line */}
        <Fruits />
        <Vegetables />
        {/* change code above this line */}
      </div>
    );
  }
};

// change code below this line
ReactDOM.render(<TypesOfFood />, document.getElementById('challenge-node'));
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [13. Write a React Component from Scratch](#react-13)
Review previous lectures.

### Question
Define a class `MyComponent` that extends `React.Component`. Its render method should return a div that contains an `h1` tag with the text: `My First React Component!` in it. Use this text exactly, the case and punctuation matter. Make sure to call the constructor for your component, too. <br>
Render this component to the DOM using `ReactDOM.render()`. There is a div with `id='challenge-node'` available for you to use.

### Answer
```javascript
// change code below this line
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
  }

  render() {
    return(
      <div><h1>{"My First React Component!"}</h1></div>
    );
  }
}

ReactDOM.render(<MyComponent />, document.getElementById('challenge-node'));
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [14. Pass Props to a Stateless Functional Component](#react-14)
Props are data that can be passed to the child component. For example, if you have a parent component `<App>` that renders a child component `<Welcome />`, you can pass props by doing like, <br>
```
<App>
  <Welcome user='Mark' />
</App>
```
Then in `Welcome` component, you can call user data by doing something like, <br>
`const Welcome = (props) => <h1> Hello, {props.user}! </h1>`

### Question
There are `Calendar` and `CurrentDate` components in the code editor. When rendering `CurrentDate` from the `Calendar` component, pass in property of date assigned to the current date from JavaScript's Date object. Then access this prop in the `CurrentDate` component, showing its value within the p tags. Note that for prop values to be evaluated as JavaScript, they must be enclosed in curly brackets, for instance `date={Date()}`.

### Answer
```javascript
const CurrentDate = (props) => {
  return (
    <div>
      { /* change code below this line */ }
      <p>The current date is: { props.date }</p>
      { /* change code above this line */ }
    </div>
  );
};

class Calendar extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h3>What date is it?</h3>
        { /* change code below this line */ }
        <CurrentDate date={ Date() } />
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [15. Pass an Array as Props](#react-15)
Passing an array through props is not a surprise. For example, <br>
```
<ParentComponent>
  <ChildComponent colors={["green", "blue", "red"]} />
</ParentComponent>
```
Then it can be used as, <br>
`const ChildComponent = (props) => <p>{ props.colors.join(', ') }</p>`
which is very straight forward. 

### Question
There are `List` and `ToDo` components in the code editor. When rendering each List from the `ToDo` component, pass in a tasks property assigned to an array of to-do tasks, for example `["walk dog", "workout"]`. Then access this tasks array in the `List` component, showing its value within the p element. Use `join(", ")` to display the `props.tasksarray` in the p element as a comma separated list. Today's list should have at least 2 tasks and tomorrow's should have at least 3 tasks. 

### Answer
```javascript
const List= (props) => {
  { /* change code below this line */ }
  return <p>{ props.tasks.join(", ") }</p>
  { /* change code above this line */ }
};

class ToDo extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <h1>To Do Lists</h1>
        <h2>Today</h2>
        { /* change code below this line */ }
        <List tasks={ ["walk dog", "workout"] } />
        <h2>Tomorrow</h2>
        <List tasks={ ["walk dog", "workout", "random task"] } />
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [16. Use Default Props](#react-16)
It's possible to set a default prop using syntax `defaultProps`. For example, <br>
`MyComponent.defaultProps = { location: 'San Francisco' }`  <br>

### Question
The code editor shows a `ShoppingCart` component. Define default props on this component which specify a prop `items` with a value of `0`.

### Answer
```javascript
const ShoppingCart = (props) => {
  return (
    <div>
      <h1>Shopping Cart Component</h1>
    </div>
  )
};
// change code below this line
ShoppingCart.defaultProps = { items: 0 }
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [17. Override Default Props](#react-17)
Nothing much to say. Default props can be overridden. 

### Question
The `ShoppingCart` component now renders a child component Items. This `Items` component has a default prop quantity set to the integer `0`. Override the default prop by passing in a value of `10` for quantity.

### Answer
```javascript
const Items = (props) => {
  return <h1>Current Quantity of Items in Cart: {props.quantity}</h1>
}

Items.defaultProps = { quantity: 0 }

class ShoppingCart extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    { /* change code below this line */ }
    return <Items quantity={ 10 } />
    { /* change code above this line */ }
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [18. Use PropTypes to Define the Props You Expect](#react-18)
`propTypes` is a type checking feature to verify props data types. It works just like `defaultProps`. For example, <br>
`MyComponent.propTypes = { handleClick: PropTypes.func.isRequired }` <br>
As of React v15.5.0, `PropTypes` is imported independently from React <br>
`import React, { PropTypes } from 'react';` <br>

### Question
Define `propTypes` for the `Items` component to require quantity as a prop and verify that it is of type `number`.

### Answer
```javascript
const Items = (props) => {
  return <h1>Current Quantity of Items in Cart: {props.quantity}</h1>
};

// change code below this line
Items.propTypes = {
  quantity: PropTypes.number.isRequired
}
// change code above this line

Items.defaultProps = {
  quantity: 0
};

class ShoppingCart extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <Items />
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>


## [19. Access Props Using this.props](#react-19)
When a parent sends props to its child, do something like, <br>
`{this.props.data}` when prop name is `data`.
<br>
### Question
Render an instance of the `ReturnTempPassword` component in the parent component `ResetPassword`. Here, give `ReturnTempPassword` a prop of `tempPassword` and assign it a value of a string that is at least 8 characters long. Within the child, `ReturnTempPassword`, access the `tempPassword` prop within the strong tags to make sure the user sees the temporary password.

### Answer
```javascript
class ReturnTempPassword extends React.Component {
  constructor(props) { super(props); }
  render() {
    return (
        <div>
            { /* change code below this line */ }
            <p>Your temporary password is: <strong> { this.props.tempPassword } </strong></p>
            { /* change code above this line */ }
        </div>
    );
  }
};

class ResetPassword extends React.Component {
  constructor(props) { super(props); }
  render() {
    return (
        <div>
          <h2>Reset Password</h2>
          <h3>We've generated a new temporary password for you.</h3>
          <h3>Please reset this password from your account settings ASAP.</h3>
          { /* change code below this line */ }
          <ReturnTempPassword tempPassword="aaaaaaaaa" />
          { /* change code above this line */ }
        </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [20. Review Using Props with Stateless Functional Components](#react-20)
`stateless functional component` is any function you write which accepts props and returns JSX. <br>
`stateless component` is a class that extends `React.Component`, but does not use internal state. <br>
`stateful component` is any component that does maintain its own internal state. <br>
Notice that only difference comes from the existence of an internal state. 
<br>
### Question
The code editor has a `CampSite` component that renders a `Camper` component as a child. Define the `Camper` component and assign it default props of `{ name: 'CamperBot' }`. Inside the `Camper` component, render any code that you want, but make sure to have one p element that includes only the name value that is passed in as a prop. Finally, define propTypes on the `Camper` component to require name to be provided as a prop and verify that it is of type string.
### Answer
```javascript
class CampSite extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <div>
        <Camper />
      </div>
    );
  }
};
// change code below this line
const Camper = (props) => {
   return (
     <p>{props.name}</p>
   );
};

Camper.propTypes = {
  name: PropTypes.string.isRequired
};

Camper.defaultProps = {
  name: 'CamperBot'
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [21. Create a Stateful Component](#react-21)
Until lecture 20, it was all about stateless components. <br>
We want your apps to respond to state changes and present an updated UI when necessary. <br>
To declare state, do the following in `constructor` <br>
```
this.state = {
  // describe your state here
}
```
Then you have access to the state object throughout the life of your component. <br>
### Question
Initialize the component with state in the constructor and assign your name to a property of name.
### Answer
```javascript
class StatefulComponent extends React.Component {
  constructor(props) {
    super(props);
    // initialize state here
    this.state = { name: 'Taehoon' }
  }
  render() {
    return (
      <div>
        <h1>{this.state.name}</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [22. Render State in the User Interface](#react-22)
You can access the data with `this.state` in the component. <br>
If your data changes, your UI will change. React uses what is called a virtual DOM, to keep track of changes behind the scenes. <br>When state data updates, it triggers a re-render of the components using that data - including child components that received the data as a prop. <br>
### Question
Define an h1 tag in the component's render method which renders the value of name from the component's state.
### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'freeCodeCamp'
    }
  }
  render() {
    return (
      <div>
        { /* change code below this line */ }
        <h1>{ this.state.name }</h1>
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [23. Render State in the User Interface Another Way](#react-23)
Another way to access state in a component is in `Render()`, before `return`, you can write JavaScript directly. 
<br> 
### Question
In the MyComponent render method, define a const called name and set it equal to the name value in the component's state. **Because you can write JavaScript directly in this part of the code, you don't have to enclose this reference in curly braces**.

Next, in the return statement, render this value in an h1 tag using the variable name. Remember, you need to use the JSX syntax (curly braces for JavaScript) in the return statement.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'freeCodeCamp'
    }
  }
  render() {
    // change code below this line
    const name = this.state.name;
    // change code above this line
    return (
      <div>
        { /* change code below this line */ }
        <h1>{ name }</h1>
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [24. Set State with this.setState](#react-24)
You call the `setState` method within your component class like so: `this.setState()`, passing in an object with key-value pairs. <br>
```javascript
this.setState({
  username: 'Lewis'
});
```
**React expects you to never modify state directly, instead always use `this.setState()`**. <br>
### Question
There is a button element in the code editor which has an `onClick()` handler. This handler is triggered when the button receives a click event in the browser, and runs the handleClick method defined on MyComponent. Within the handleClick method, update the component state using `this.setState()`. Set the name property in state to equal the string React Rocks!.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'Initial State'
    };
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    // change code below this line
    this.setState({ name: 'React Rocks!' })
    // change code above this line
  }
  render() {
    return (
      <div>
        <button onClick={this.handleClick}>Click Me</button>
        <h1>{this.state.name}</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [25. Bind 'this' to a Class Method](#react-25)
You can also define methods for your component class. <br>
You may have noticed the last challenge used `this.handleClick = this.handleClick.bind(this)` for its `handleClick` method in the constructor. <br>
Then, when you call a function like `this.setState()` within your class method, **this refers to the class and will not be `undefined`**. <br>

### Question
The code editor has a component with a state that keeps track of an item count. It also has a method which allows you to increment this item count. However, the method doesn't work because it's using the `this` keyword that is undefined. Fix it by explicitly binding this to the `addItem()` method in the component's constructor.
Next, add a click handler to the button element in the render method. It should trigger the `addItem()` method when the button receives a click event. Remember that the method you pass to the `onClick` handler needs curly braces because it should be interpreted directly as JavaScript.
Once you complete the above steps you should be able to click the button and see the item count increment in the HTML.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      itemCount: 0
    };
    // change code below this line
    this.addItem = this.addItem.bind(this);
    // change code above this line
  }
  addItem() {
    this.setState({
      itemCount: this.state.itemCount + 1
    });
  }
  render() {
    return (
      <div>
        { /* change code below this line */ }
        <button onClick={ this.addItem }>Click Me</button>
        { /* change code above this line */ }
        <h1>Current Item Count: {this.state.itemCount}</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [26. Use State to Toggle an Element](#react-26)
More complex way of using state is for example, monitoring status of a value, then render the UI conditionally based on this value. <br>

### Question
MyComponent has a visibility property which is initialized to false. The render method returns one view if the value of visibility is true, and a different view if it is false.
Currently, there is no way of updating the visibility property in the component's state. The value should toggle back and forth between true and false. There is a click handler on the button which triggers a class method called toggleVisibility(). Define this method so the state of visibility toggles to the opposite value when the method is called. If visibility is false, the method sets it to true, and vice versa.
Finally, click the button to see the conditional rendering of the component based on its state.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      visibility: false
    };
    // change code below this line
    this.toggleVisibility = this.toggleVisibility.bind(this);
    // change code above this line
  }
  // change code below this line
  toggleVisibility() {
    this.setState({ visibility: !this.state.visibility });
  }
  // change code above this line
  render() {
    if (this.state.visibility) {
      return (
        <div>
          <button onClick={this.toggleVisibility}>Click Me</button>
          <h1>Now you see me!</h1>
        </div>
      );
    } else {
      return (
        <div>
          <button onClick={this.toggleVisibility}>Click Me</button>
        </div>
      );
    }
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [27. Write a Simple Counter](#react-27)
Review of initializing state, writing methods that set state, and assigning click handlers to trigger these methods.<br>

### Question
The `Counter` component keeps track of a count value in state. There are two buttons which call methods `increment()` and `decrement()`. Write these methods so the counter value is incremented or decremented by 1 when the appropriate button is clicked. Also, create a `reset()` method so when the reset button is clicked, the count is set to 0.

### Answer
```javascript
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    // change code below this line
    this.increment = this.increment.bind(this);
    this.decrement = this.decrement.bind(this);
    this.reset = this.reset.bind(this);
    // change code above this line
  }
  // change code below this line
  increment() {
    this.setState({ count: ++this.state.count });
  }
  decrement() {
    this.setState({ count: --this.state.count });
  }
  reset() {
    this.setState({ count: 0 });
  }
  // change code above this line
  render() {
    return (
      <div>
        <button className='inc' onClick={this.increment}>Increment!</button>
        <button className='dec' onClick={this.decrement}>Decrement!</button>
        <button className='reset' onClick={this.reset}>Reset</button>
        <h1>Current Count: {this.state.count}</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [28. Create a Controlled Input](#react-28)
Form control elements for text input, such as `input` and `textarea`, maintain their own state in the DOM as the user types. <br>
you can move this **mutable** state into a React component's `state`. <br>

### Question
First, create a method called handleChange() that has a parameter called event. When the method is called, it receives an event object that contains a string of text from the input element. You can access this string with event.target.value inside the method. Update the input property of the component's state with this new string.<br>
In the render method, create the input element above the h4 tag. Add a value attribute which is equal to the input property of the component's state. Then add an onChange() event handler set to the handleChange() method.<br>
When you type in the input box, that text is processed by the handleChange() method, set as the input property in the local state, and rendered as the value in the input box on the page. The component state is the single source of truth regarding the input data.<br>

### Answer
```javascript
class ControlledInput extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      input: ''
    };
    // change code below this line
    this.handleChange = this.handleChange.bind(this);
    // change code above this line
  }
  // change code below this line
  handleChange(event) {
    this.setState({
      input: event.target.value
    });
  }
  // change code above this line
  render() {
    return (
      <div>
        { /* change code below this line */}
        <input type="text" value={this.state.input} onChange={this.handleChange} />
        { /* change code above this line */}
        <h4>Controlled Input:</h4>
        <p>{this.state.input}</p>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [29. Create a Controlled Form](#react-29)
No just elements like `input` and `textarea` but also applies to other form elements as well, including the regular HTML form element. <br>

### Question
We've added a button which submits the form. You can see it has the type set to submit indicating it is the button controlling the form. Add the input element in the form and set its value and onChange() attributes like the last challenge. You should then complete the handleSubmit method so that it sets the component state property submit to the current input value in the local state.<br>
**Note:  You also must call `event.preventDefault()` in the submit handler, to prevent the default form submit behavior which will refresh the web page.**<br>
Finally, create an h1 tag after the form which renders the submit value from the component's state. You can then type in the form and click the button (or press enter), and you should see your input rendered to the page.<br>

### Answer
```javascript
class MyForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      input: '',
      submit: ''
    };
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }
  handleChange(event) {
    this.setState({
      input: event.target.value
    });
  }
  handleSubmit(event) {
    // change code below this line
    event.preventDefault();
    this.setState({ submit: this.state.input });
    // change code above this line
  }
  render() {
    return (
      <div>
        <form onSubmit={this.handleSubmit}>
          { /* change code below this line */ }
          <input value={this.state.input} onChange={this.handleChange} />
          { /* change code above this line */ }
          <button type='submit'>Submit!</button>
        </form>
        { /* change code below this line */ }
        <h1>{ this.state.submit }</h1>
        { /* change code above this line */ }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [30. Pass State as Props to Child Components](#react-30)
For example, maybe you have an App component that renders a Navbar, among other components. In your App, you have state that contains a lot of user information, but the Navbar only needs access to the user's username so it can display it. You pass that piece of state to the Navbar component as a prop.<br>
1. This pattern is `unidirectional data flow`. <br>
2. complex stateful apps can be broken down into just a few, or maybe a single, stateful component. The rest of your components simply receive state from the parent as props, and render a UI from that state. <br>

### Question
The MyApp component is stateful and renders a Navbar component as a child. Pass the name property in its state down to the child component, then show the name in the h1 tag that's part of the Navbar render method. <br>

### Answer
```javascript
class MyApp extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'CamperBot'
    }
  }
  render() {
    return (
       <div>
         <Navbar name={ this.state.name } /* your code here */ />
       </div>
    );
  }
};

class Navbar extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
    <div>
      <h1>Hello, my name is: { this.props.name }</h1>
    </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [31. Pass a Callback as Props](#react-31)
You can also pass handler functions or any method that's defined on a React component to a child component. <br>

### Question
There are three components outlined in the code editor. The MyApp component is the parent that will render the GetInput and RenderInput child components. Add the GetInput component to the render method in MyApp, then pass it a prop called input assigned to inputValue from MyApp's state. Also create a prop called handleChange and pass the input handler handleChange to it.<br>
Next, add RenderInput to the render method in MyApp, then create a prop called input and pass the inputValue from state to it. Once you are finished you will be able to type in the input field in the GetInput component, which then calls the handler method in its parent via props. This updates the input in the state of the parent, which is passed as props to both children. Observe how the data flows between the components and how the single source of truth remains the state of the parent component. Admittedly, this example is a bit contrived, but should serve to illustrate how data and callbacks can be passed between React components.

### Answer
```javascript
class MyApp extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      inputValue: ''
    }
    this.handleChange = this.handleChange.bind(this);
  }
  handleChange(event) {
    this.setState({
      inputValue: event.target.value
    });
  }
  render() {
    return (
       <div>
        { /* change code below this line */ }
        <GetInput handleChange={ this.handleChange } />
        <RenderInput input={ this.state.inputValue } />
        { /* change code above this line */ }
       </div>
    );
  }
};

class GetInput extends React.Component {
  constructor(props) { super(props); }
  render() {
    return (
      <div>
        <h3>Get Input:</h3>
        <input
          value={this.props.input}
          onChange={this.props.handleChange}/>
      </div>
    );
  }
};

class RenderInput extends React.Component {
  constructor(props) { super(props); }
  render() {
    return (
      <div>
        <h3>Input Render:</h3>
        <p>{this.props.input}</p>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [32. Use the Lifecycle Method componentWillMount](#react-32)
Lifecycle methods allow you to catch components at certain points in time <br>
`componentWillMount()`, `componentDidMount()`, `componentWillReceiveProps()`, `shouldComponentUpdate()`, `componentWillUpdate()`, `componentDidUpdate()`, `componentWillUnmount()` <br>

### Question
The componentWillMount() method is called before the render() method when a component is being mounted to the DOM. Log something to the console within componentWillMount() - you may want to have your browser console open to see the output.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
  }
  componentWillMount() {
    // change code below this line
    console.log('Component will mount...')
    // change code above this line
  }
  render() {
    return <div />
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>