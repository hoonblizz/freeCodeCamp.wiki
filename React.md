## [1. Create a Simple JSX Element](#react-1)  
JSX is a syntactic extension of JavaScript. Meaning, you can write JavaScript directly within JSX using curly braces.<br>
For example, ``` { 'this is treated as JavaScript code' } ``` 

### Answer
```
const JSX = <h1>Hello JSX!</h1>;
ReactDOM.render(JSX, document.getElementById('root'));
```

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
```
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


