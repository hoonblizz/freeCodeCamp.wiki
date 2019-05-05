## 1. Create a Simple JSX Element
JSX is a syntactic extension of JavaScript. Meaning, you can write JavaScript directly within JSX using curly braces.<br>
For example, ``` { 'this is treated as JavaScript code' } ``` 

### Answer
```
const JSX = <h1>Hello JSX!</h1>;
ReactDOM.render(JSX, document.getElementById('root'));
```