## [1. Create a Redux Store](#redux-1) 
Redux is a **state management** framework. There is a **single state object** that's responsible for the entire state of your application (Redux `store`). <br>

### Question
The Redux store is an object which holds and manages application state. There is a method called createStore() on the Redux object, which you use to create the Redux store. This method takes a reducer function as a required argument. The reducer function is covered in a later challenge, and is already defined for you in the code editor. It simply takes state as an argument and returns state. <br>
Declare a store variable and assign it to the createStore() method, passing in the reducer as an argument.

### Answer
```javascript
const reducer = (state = 5) => { // set initial value of 5
  return state;
}

// Redux methods are available from a Redux object
// For example: Redux.createStore()
// Define the store here:
let store = Redux.createStore(reducer);
```