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

## [33. Use the Lifecycle Method componentDidMount](#react-33)
`componentDidMount()`. This method is called after a component is mounted to the DOM. Any calls to setState() here will trigger a re-rendering of your component. 

### Question
There is a mock API call in `componentDidMount()`. It sets state after 2.5 seconds to simulate calling a server to retrieve data. This example requests the current total active users for a site. In the render method, render the value of activeUsers in the h1. Watch what happens in the preview, and feel free to change the timeout to see the different effects.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      activeUsers: null
    };
  }
  componentDidMount() {
    setTimeout( () => {
      this.setState({
        activeUsers: 1273
      });
    }, 2500);
  }
  render() {
    return (
      <div>
        <h1>Active Users: { this.state.activeUsers }</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [34. Add Event Listeners](#react-34)
The `componentDidMount()` method is also the best place to attach any event listeners you need to add for specific functionality.

### Question
Attach an event listener in the componentDidMount() method for keydown events and have these events trigger the callback handleKeyPress(). You can use document.addEventListener() which takes the event (in quotes) as the first argument and the callback as the second argument.<br>
Then, in componentWillUnmount(), remove this same event listener. You can pass the same arguments to document.removeEventListener(). It's good practice to use this lifecycle method to do any clean up on React components before they are unmounted and destroyed. Removing event listeners is an example of one such clean up action. <br>

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      message: ''
    };
    this.handleEnter = this.handleEnter.bind(this);
    this.handleKeyPress = this.handleKeyPress.bind(this);
  }
  // change code below this line
  componentDidMount() {
    document.addEventListener('keydown', this.handleKeyPress);
  }
  componentWillUnmount() {
    document.removeEventListener('keydown', this.handleKeyPress);
  }
  // change code above this line
  handleEnter() {
    this.setState({
      message: this.state.message + 'You pressed the enter key! '
    });
  }
  handleKeyPress(event) {
    if (event.keyCode === 13) {
      this.handleEnter();
    }
  }
  render() {
    return (
      <div>
        <h1>{this.state.message}</h1>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [35. Manage Updates with Lifecycle Methods](#react-35)
`componentWillReceiveProps()` is called whenever a component is receiving new props. <br>
This method receives the new props as an argument, which is usually written as `nextProps`. <br>
You can compare with `this.prop`s and perform actions **before** the component updates. <br><br>
`componentDidUpdate()` is called immediately after a component re-renders. <br>

### Question
The child component Dialog receives message props from its parent, the Controller component. Write the componentWillReceiveProps() method in the Dialog component and have it log this.props and nextProps to the console. You'll need to pass nextProps as an argument to this method and although it's possible to name it anything, name it nextProps here.<br>
Next, add componentDidUpdate() in the Dialog component, and log a statement that says the component has updated. This method works similar to componentWillUpdate(), which is provided for you. Now click the button to change the message and watch your browser console. The order of the console statements show the order the methods are called.

### Answer
```javascript
class Dialog extends React.Component {
  constructor(props) {
    super(props);
  }
  componentWillUpdate() {
    console.log('Component is about to update...');
  }
  // change code below this line
  componentWillReceiveProps(nextProps) {
    console.log(this.props);
    console.log(nextProps);
  }
  componentDidUpdate() {
    console.log('Component has updated.');
  }
  // change code above this line
  render() {
    return <h1>{this.props.message}</h1>
  }
};

class Controller extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      message: 'First Message'
    };
    this.changeMessage = this.changeMessage.bind(this);
  }
  changeMessage() {
    this.setState({
      message: 'Second Message'
    });
  }
  render() {
    return (
      <div>
        <button onClick={this.changeMessage}>Update</button>
        <Dialog message={this.state.message}/>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [36. Optimize Re-Renders with shouldComponentUpdate](#react-36)
`shouldComponentUpdate()` provides a lifecycle method you can call when child components receive new `state` or `props`, and declare specifically if the components should update or not. <br>
It takes `nextProps` and `nextState` as parameters then you need to update or not, and return `true` or `false` accordingly. <br>
This method is a useful way to **optimize performance**. <br>

### Question
The shouldComponentUpdate() method is added in a component called OnlyEvens. Currently, this method returns true so OnlyEvens re-renders every time it receives new props. Modify the method so OnlyEvens updates only if the value of its new props is even. Click the Add button and watch the order of events in your browser's console as the other lifecycle hooks are triggered.

### Answer
```javascript
class OnlyEvens extends React.Component {
  constructor(props) {
    super(props);
  }
  shouldComponentUpdate(nextProps, nextState) {
    console.log('Should I update?');
    // change code below this line
    return (nextProps.value % 2 === 0); 
    // change code above this line
  }
  componentWillReceiveProps(nextProps) {
    console.log('Receiving new props...');
  }
  componentDidUpdate() {
    console.log('Component re-rendered.');
  }
  render() {
    return <h1>{this.props.value}</h1>
  }
};

class Controller extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 0
    };
    this.addValue = this.addValue.bind(this);
  }
  addValue() {
    this.setState({
      value: this.state.value + 1
    });
  }
  render() {
    return (
      <div>
        <button onClick={this.addValue}>Add</button>
        <OnlyEvens value={this.state.value}/>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [37. Introducing Inline Styles](#react-37)
For example in HTML, <br>
`<div style="color: yellow; font-size: 16px">Mellow Yellow</div>` <br>
In JSX, it's like, <br>
`<div style={{color: "yellow", fontSize: 16}}>Mellow Yellow</div>` <br>

### Question
Add a style attribute to the div in the code editor to give the text a color of red and font size of 72px.
Note that you can optionally set the font size to be a number, omitting the units "px", or write it as "72px".

### Answer
```javascript
class Colorful extends React.Component {
  render() {
    return ( <div style={{fontSize: "72px", color: "red"}}>Big Red</div> );
  }
};

```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [38. Add Inline Styles in React](#react-38)
Notice that if in HTML, it's `font-size`, then it should be 'fontSize' in JSX. (**Hyphenated words are invalid**) <br>

### Question
If you have a large set of styles, you can assign a style object to a constant to keep your code organized. Uncomment the styles constant and declare an object with three style properties and their values. Give the div a color of "purple", a font-size of 40, and a border of "2px solid purple". Then set the style attribute equal to the styles constant.

### Answer
```javascript
const styles = {
  color: "purple", fontSize: 40, border: "2px solid purple"
}
// change code above this line
class Colorful extends React.Component {
  render() {
    // change code below this line
    return (
      <div style={ styles }>Style Me!</div>
    );
    // change code above this line
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [39. Use Advanced JavaScript in React Render Method](#react-39)
You can also write JavaScript directly in your render methods, before the return statement, without inserting it inside of curly braces. This is because it is not yet within the JSX code. <br>

### Question
In the code provided, the render method has an array that contains 20 phrases to represent the answers found in the classic 1980's Magic Eight Ball toy. The button click event is bound to the ask method, so each time the button is clicked a random number will be generated and stored as the randomIndex in state. On line 52, delete the string "change me!" and reassign the answer const so your code randomly accesses a different index of the possibleAnswers array each time the component updates. Finally, insert the answer const inside the p tags. <br>

### Answer
```javascript
const inputStyle = {
  width: 235,
  margin: 5
}

class MagicEightBall extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      userInput: '',
      randomIndex: ''
    }
    this.ask = this.ask.bind(this);
    this.handleChange = this.handleChange.bind(this);
  }
  ask() {
    if (this.state.userInput) {
      this.setState({
        randomIndex: Math.floor(Math.random() * 20),
        userInput: ''
      });
    }
  }
  handleChange(event) {
    this.setState({
      userInput: event.target.value
    });
  }
  render() {
    const possibleAnswers = [
      'It is certain',
      'It is decidedly so',
      'Without a doubt', 
      'Yes, definitely',
      'You may rely on it',
      'As I see it, yes',
      'Outlook good',
      'Yes',
      'Signs point to yes',
      'Reply hazy try again',
      'Ask again later',
      'Better not tell you now',
      'Cannot predict now',
      'Concentrate and ask again',
      'Don\'t count on it', 
      'My reply is no',
      'My sources say no',
      'Most likely',
      'Outlook not so good',
      'Very doubtful'
    ];
    const answer = possibleAnswers[this.state.randomIndex] // << change code here
    return (
      <div>
        <input type="text" value={this.state.userInput} onChange={this.handleChange} style={inputStyle} />
        <br />
        <button onClick={this.ask}>
          Ask the Magic Eight Ball!
        </button><br />
        <h3>Answer:</h3>
        <p>
          { /* change code below this line */ }
          { answer }
          { /* change code above this line */ }
        </p>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [40. Render with an If/Else Condition](#react-40)
You can do a standard if/else statement in the render() method of a React component. <br>

### Question
MyComponent contains a boolean in its state which tracks whether you want to display some element in the UI or not. The button toggles the state of this value. Currently, it renders the same UI every time. Rewrite the render() method with an if/else statement so that if display is true, you return the current markup. Otherwise, return the markup without the h1 element. <br>

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      display: true
    }
    this.toggleDisplay = this.toggleDisplay.bind(this);
  }
  toggleDisplay() {
    this.setState({
      display: !this.state.display
    });
  }
  render() {
    // change code below this line
    if(this.state.display) {
      return (
        <div>
          <button onClick={this.toggleDisplay}>Toggle Display</button>
          <h1>Displayed!</h1>
        </div>
      );
    } else {
      return (
        <div>
          <button onClick={this.toggleDisplay}>Toggle Display</button>
        </div>
      );
    }
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [41. Use && for a More Concise Conditional](#react-41)
You can use the && logical operator to perform conditional logic in a more concise way. <br>
`{condition && <p>markup</p>}` <br>

### Question
Solve the previous example again, so the h1 only renders if display is true, but use the && logical operator instead of an if/else statement.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      display: true
    }
    this.toggleDisplay = this.toggleDisplay.bind(this);
  }
  toggleDisplay() {
    this.setState({
      display: !this.state.display
    });
  }
  render() {
    // change code below this line
    return (
       <div>
         <button onClick={this.toggleDisplay}>Toggle Display</button>
        {
          this.state.display && 
          <h1>Displayed!</h1>
        }
       </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [42. Use a Ternary Expression for Conditional Rendering](#react-42)
The **ternary operator** is often utilized as a shortcut for if/else statements in JavaScript. <br>
`condition ? expressionIfTrue : expressionIfFalse` <br>

### Question
The code editor has three constants defined within the CheckUserAge component's render() method. They are called buttonOne, buttonTwo, and buttonThree. Each of these is assigned a simple JSX expression representing a button element. First, initialize the state of CheckUserAge with input and userAge both set to values of an empty string.
<br>
Once the component is rendering information to the page, users should have a way to interact with it. Within the component's return statement, set up a ternary expression that implements the following logic: when the page first loads, render the submit button, buttonOne, to the page. Then, when a user enters their age and clicks the button, render a different button based on the age. If a user enters a number less than 18, render buttonThree. If a user enters a number greater than or equal to 18, render buttonTwo.

### Answer
```javascript

const inputStyle = {
  width: 235,
  margin: 5
}

class CheckUserAge extends React.Component {
  constructor(props) {
    super(props);
    // change code below this line
    this.state = {
      input: '',
      userAge: ''
    };
    // change code above this line
    this.submit = this.submit.bind(this);
    this.handleChange = this.handleChange.bind(this);
  }
  handleChange(e) {
    this.setState({
      input: e.target.value,
      userAge: ''
    });
  }
  submit() {
    this.setState({
      userAge: this.state.input
    });
  }
  render() {
    const buttonOne = <button onClick={this.submit}>Submit</button>;
    const buttonTwo = <button>You May Enter</button>;
    const buttonThree = <button>You Shall Not Pass</button>;
    return (
      <div>
        <h3>Enter Your Age to Continue</h3>
        <input
          style={inputStyle}
          type="number"
          value={this.state.input}
          onChange={this.handleChange} /><br />
        {
          /* change code here */
          (this.state.userAge >= 18) ? buttonTwo : (this.state.userAge== '')? buttonOne : buttonThree
        }
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [43. Render Conditionally from Props](#react-43)
One important topic left to discuss that lets you combine any or all of these concepts (if/else, &&, null and the ternary operator) with another powerful React feature: props. <br>

### Question
The code editor has two components that are partially defined for you: a parent called GameOfChance, and a child called Results. They are used to create a simple game where the user presses a button to see if they win or lose.
<br>
First, you'll need a simple expression that randomly returns a different value every time it is run. You can use Math.random(). This method returns a value between 0 (inclusive) and 1 (exclusive) each time it is called. So for 50/50 odds, use Math.random() > .5 in your expression. Statistically speaking, this expression will return true 50% of the time, and false the other 50%. On line 30, replace the comment with this expression to complete the variable declaration. <br>
Now you have an expression that you can use to make a randomized decision in the code. Next you need to implement this. Render the Results component as a child of GameOfChance, and pass in expression as a prop called fiftyFifty. In the Results component, write a ternary expression to render the text "You win!" or "You lose!" based on the fiftyFifty prop that's being passed in from GameOfChance. Finally, make sure the handleClick() method is correctly counting each turn so the user knows how many times they've played. This also serves to let the user know the component has actually updated in case they win or lose twice in a row. <br>

### Answer
```javascript
class Results extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return (
      <h1>
      {
        /* change code here */
        (this.props.fiftyFifty) ? "You win!" : "You lose!"
      }
      </h1>
    )
  };
};

class GameOfChance extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      counter: 1
    }
    this.handleClick = this.handleClick.bind(this);
  }
  handleClick() {
    this.setState({
      counter: ++this.state.counter // change code here
    });
  }
  render() {
    let expression = (Math.random() > .5); // change code here
    return (
      <div>
        <button onClick={this.handleClick}>Play Again</button>
        { /* change code below this line */ }
        <Results fiftyFifty={ expression } />
        { /* change code above this line */ }
        <p>{'Turn: ' + this.state.counter}</p>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [44. Change Inline CSS Conditionally Based on Component State](#react-44)

### Question
The code editor has a simple controlled input component with a styled border. You want to style this border red if the user types more than 15 characters of text in the input box. Add a condition to check for this and, if the condition is valid, set the input border style to 3px solid red. You can try it out by entering text in the input.
<br>

### Answer
```javascript

class GateKeeper extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      input: ''
    };
    this.handleChange = this.handleChange.bind(this);
  }
  handleChange(event) {
    this.setState({ input: event.target.value })
  }
  render() {
    let inputStyle = {
      border: '1px solid black'
    };
    // change code below this line
    if(this.state.input.length > 15) inputStyle.border = "3px solid red" 
    // change code above this line

    return (
      <div>
        <h3>Don't Type Too Much:</h3>
        <input
          type="text"
          style={inputStyle}
          value={this.state.input}
          onChange={this.handleChange} />
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [45. Use Array.map() to Dynamically Render Elements](#react-45)
You may need your components to render an **unknown number of elements** using `Array.map()`. <br>
You need to set up your component to dynamically render the correct number of list elements. <br>

### Question
The code editor has most of the MyToDoList component set up. Some of this code should look familiar if you completed the controlled form challenge. You'll notice a textarea and a button, along with a couple of methods that track their states, but nothing is rendered to the page yet. <br>
Inside the constructor, create a this.state object and define two states: userInput should be initialized as an empty string, and toDoList should be initialized as an empty array. Next, delete the comment in the render() method next to the items variable. In its place, map over the toDoList array stored in the component's internal state and dynamically render a li for each item. Try entering the string eat, code, sleep, repeat into the textarea, then click the button and see what happens. <br>

### Answer
```javascript
const textAreaStyles = {
  width: 235,
  margin: 5
};

class MyToDoList extends React.Component {
  constructor(props) {
    super(props);
    // change code below this line
    this.state = {
      userInput: '',
      toDoList: []
    }
    // change code above this line
    this.handleSubmit = this.handleSubmit.bind(this);
    this.handleChange = this.handleChange.bind(this);
  }
  handleSubmit() {
    const itemsArray = this.state.userInput.split(',');
    this.setState({
      toDoList: itemsArray
    });
  }
  handleChange(e) {
    this.setState({
      userInput: e.target.value
    });
  }
  render() {
    // change code here
    const items = this.state.toDoList.map((el) => {
      return <li>{el}</li>;
    }); 

    return (
      <div>
        <textarea
          onChange={this.handleChange}
          value={this.state.userInput}
          style={textAreaStyles}
          placeholder="Separate Items With Commas" /><br />
        <button onClick={this.handleSubmit}>Create List</button>
        <h1>My "To Do" List:</h1>
        <ul>
          {items}
        </ul>
      </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [46. Give Sibling Elements a Unique Key Attribute](#react-46)
**When you create an array of elements, each one needs a key attribute set to a unique value**. <br>
React uses these keys to keep track of which items are added, changed, or removed. <br>

### Question
The code editor has an array with some front end frameworks and a stateless functional component named Frameworks(). Frameworks() needs to map the array to an unordered list, much like in the last challenge. Finish writing the map callback to return an li element for each framework in the frontEndFrameworks array. This time, make sure to give each li a key attribute, set to a unique value. <br>
Normally, you want to make the key something that uniquely identifies the element being rendered. As a last resort the array index may be used, but typically you should try to use a unique identification. <br>

### Answer
```javascript

const frontEndFrameworks = [
  'React',
  'Angular',
  'Ember',
  'Knockout',
  'Backbone',
  'Vue'
];

function Frameworks() {
  // change code here
  const renderFrameworks = frontEndFrameworks.map((el, index) => {
    return <li key={ index }>{el}</li>;
  }); 

  return (
    <div>
      <h1>Popular Front End JavaScript Frameworks</h1>
      <ul>
        {renderFrameworks}
      </ul>
    </div>
  );
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [47. Use Array.filter() to Dynamically Filter an Array](#react-47)
Another method related to map is filter, which filters the contents of an array based on a condition, then returns a new array. <br>
For example, if you have an array of users that all have a property online, <br>
`let onlineUsers = users.filter(user => user.online);` <br>

### Question
In the code editor, MyComponent's state is initialized with an array of users. Some users are online and some aren't. Filter the array so you see only the users who are online. To do this, first use filter to return a new array containing only the users whose online property is true. Then, in the renderOnline variable, map over the filtered array, and return a li element for each user that contains the text of their username. Be sure to include a unique key as well, like in the last challenges.

### Answer
```javascript
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      users: [
        {
          username: 'Jeff',
          online: true
        },
        {
          username: 'Alan',
          online: false
        },
        {
          username: 'Mary',
          online: true
        },
        {
          username: 'Jim',
          online: false
        },
        {
          username: 'Sara',
          online: true
        },
        {
          username: 'Laura',
          online: true
        }
      ]
    }
  }
  render() {
    // change code here
    const usersOnline = this.state.users.filter(el => el.online); // change code here
    const renderOnline = usersOnline.map((el, index) => {
      return <li key={el.username + index}>{ el.username }</li>;
    }); 
    return (
       <div>
         <h1>Current Online Users:</h1>
         <ul>
           {renderOnline}
         </ul>
       </div>
    );
  }
};
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>

## [48. Render React on the Server with renderToString](#react-48)
Sometimes you need to render a React component on the **server**. React provides a `renderToString()` method you can use for this purpose.<br>
Why render on server? <br>
1. React apps would consist of a relatively empty HTML file and a large bundle of JavaScript when it's initially loaded to the browser. <br>
2. This creates a faster initial page load experience because the rendered HTML is smaller than the JavaScript code of the entire app. <br>

### Question
The renderToString() method is provided on ReactDOMServer, which is available here as a global object. The method takes one argument which is a React element. Use this to render App to a string.

### Answer
```javascript
class App extends React.Component {
  constructor(props) {
    super(props);
  }
  render() {
    return <div/>
  }
};

// change code below this line
ReactDOMServer.renderToString(<App />);
```
#### [Go to Top](#1-create-a-simple-jsx-element)
<br>