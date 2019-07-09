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