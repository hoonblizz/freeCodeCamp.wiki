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
#### [Go to Top](#1-create-a-redux-store)
<br>

## [2. Get State from the Redux Store](#redux-2) 
The Redux store object provides several methods. For example, `getState()` gets state of current Redux state object. <br>

### Question
The code from the previous challenge is re-written more concisely in the code editor. Use store.getState() to retrieve the state from the store, and assign this to a new variable currentState. <br>

### Answer
```javascript
const store = Redux.createStore(
  (state = 5) => state
);
// change code below this line
const currentState = store.getState();
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [3. Define a Redux Action](#redux-3) 
Updating state is one of the core tasks in Redux. <br>
In Redux, all state updates are triggered by dispatching actions. An **action** is simply a JavaScript object that contains information about an action event that has occurred.  <br>
Sometimes a Redux action also carries some data. For example, the action carries a username after a user logs in. <br>
Actions must carry a type property that specifies the 'type' of action that occurred. <br>
Redux actions are like messengers that deliver information about events happening in your app to the Redux store. <br>

### Question
Writing a Redux action is as simple as declaring an object with a type property. Declare an object action and give it a property type set to the string 'LOGIN'. <br>

### Answer
```javascript
// Define an action here:
let action = {};
action.type = 'LOGIN';
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [4. Define an Action Creator](#redux-4) 
Next step is sending the action to the Redux store so it can update its state. An action creator is simply a JavaScript function that returns an action. In other words, action creators create objects that represent action events.

### Question
Define a function named actionCreator() that returns the action object when called.

### Answer
```javascript
const action = {
  type: 'LOGIN'
}
// Define an action creator here:
let actionCreator = () => {
    return action;
}
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [5. Dispatch an Action Event](#redux-5) 
`dispatch` method is what you use to dispatch actions to the Redux store. Calling `store.dispatch()` and passing the value returned from an action creator sends an action back to the store. <br>
Because action creator returns action, `store.dispatch(actionCreator());` and `store.dispatch({ type: 'LOGIN' });`
are equivalent. <br>

### Question
The Redux store in the code editor has an initialized state that's an object containing a login property currently set to false. There's also an action creator called loginAction() which returns an action of type LOGIN. Dispatch the LOGIN action to the Redux store by calling the dispatch method, and pass in the action created by loginAction().

### Answer
```javascript
const store = Redux.createStore(
  (state = {login: false}) => state
);

const loginAction = () => {
  return {
    type: 'LOGIN'
  }
};

// Dispatch the action here:
store.dispatch(loginAction());
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [6. Handle an Action in the Store](#redux-6) 
Now we have actions created and dispatched. Then **Redux store needs to know how to respond to that action.** <br>
This is where `reducer` function kicks in. Reducers in Redux are responsible for the **state modifications** that take place in response to actions. <br>
A `reducer` takes `state` and `action` as arguments, and it always returns a new `state`. <br>
**Note1**: This is the only role of the reducer. Reducer is simply a pure function that takes state and action, then returns new state. <br>
**Note2**: Remember the key principle of Redux, `state` is **read-only**. In other words, the reducer function must **always** return a new copy of state and never modify state directly. <br>

### Question
The code editor has the previous example as well as the start of a reducer function for you. Fill in the body of the reducer function so that if it receives an action of type 'LOGIN' it returns a state object with login set to true. Otherwise, it returns the current state. Note that the current state and the dispatched action are passed to the reducer, so you can access the action's type directly with action.type. <br>

### Answer
```javascript
const defaultState = {
  login: false
};

const reducer = (state = defaultState, action) => {
  // change code below this line
  if(action.type === 'LOGIN') {
    return { login: true }
  } else return defaultState
  // change code above this line
};

const store = Redux.createStore(reducer);

const loginAction = () => {
  return {
    type: 'LOGIN'
  }
};
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [7. Use a Switch Statement to Handle Multiple Actions](#redux-7) 
Handling multiple actions in reducer is possible by using the switch statement. 

### Question
The code editor has a store, actions, and action creators set up for you. Fill in the reducer function to handle multiple authentication actions. Use a JavaScript switch statement in the reducer to respond to different action events. This is a standard pattern in writing Redux reducers. The switch statement should switch over action.type and return the appropriate authentication state. <br>

### Answer
```javascript
const defaultState = {
  authenticated: false
};

const authReducer = (state = defaultState, action) => {
  // change code below this line
  switch(action.type) {
    default: return defaultState;
    case 'LOGIN':  
      return { authenticated: true }
      break;
    case 'LOGOUT': 
      return { authenticated: false }
      break;
  }
  // change code above this line
};

const store = Redux.createStore(authReducer);

const loginUser = () => {
  return {
    type: 'LOGIN'
  }
};

const logoutUser = () => {
  return {
    type: 'LOGOUT'
  }
};
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [8. Use const for Action Types](#redux-8) 
Practice Redux by assigning action types as read-only constants, then reference these constants wherever they are used. <br>

### Question
Declare LOGIN and LOGOUT as const values and assign them to the strings 'LOGIN' and 'LOGOUT', respectively. Then, edit the authReducer() and the action creators to reference these constants instead of string values. <br>

### Answer
```javascript
// change code below this line
const LOGIN = 'LOGIN';
const LOGOUT = 'LOGOUT';

// change code above this line

const defaultState = {
  authenticated: false
};

const authReducer = (state = defaultState, action) => {

  switch (action.type) {

    case LOGIN:
      return {
        authenticated: true
      }

    case LOGOUT:
      return {
        authenticated: false
      }

    default:
      return state;

  }

};

const store = Redux.createStore(authReducer);

const loginUser = () => {
  return {
    type: LOGIN
  }
};

const logoutUser = () => {
  return {
    type: LOGOUT
  }
};
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [9. Register a Store Listener](#redux-9) 
`store.subscribe()` is another method to access Redux store object. <br>
It subscribes listener functions to the store and is called whenever an action is dispatched against the store. <br> 

### Question
Write a callback function that increments the global variable count every time the store receives an action, and pass this function in to the store.subscribe() method. You'll see that store.dispatch() is called three times in a row, each time directly passing in an action object. Watch the console output between the action dispatches to see the updates take place. <br>

### Answer
```javascript
const ADD = 'ADD';

const reducer = (state = 0, action) => {
  switch(action.type) {
    case ADD:
      return state + 1;
    default:
      return state;
  }
};

const store = Redux.createStore(reducer);

// global count variable:
let count = 0;

// change code below this line
store.subscribe(() => count++)
// change code above this line

store.dispatch({type: ADD});
console.log(count);
store.dispatch({type: ADD});
console.log(count);
store.dispatch({type: ADD});
console.log(count);
``` 
#### [Go to Top](#1-create-a-redux-store)
<br>

## [10. Combine Multiple Reducers](#redux-10) 
When the app gets complicated and tempting to divide states into pieces, just remember the first principle of Redux: **all app state is held in a single state object in the store**. <br>
You should define multiple reducers, then compose these reducers together into one root reducer. The root reducer is then passed into the Redux createStore() method. <br>
`combineReducers()` method is for combining multiple reducers together. <br>
For example, <br>
```javascript
const rootReducer = Redux.combineReducers({
  auth: authenticationReducer,
  notes: notesReducer
});
```
<br>

### Question
There are counterReducer() and authReducer() functions provided in the code editor, along with a Redux store. Finish writing the rootReducer() function using the Redux.combineReducers() method. Assign counterReducer to a key called count and authReducer to a key called auth.

### Answer
```javascript
const INCREMENT = 'INCREMENT';
const DECREMENT = 'DECREMENT';

const counterReducer = (state = 0, action) => {
  switch(action.type) {
    case INCREMENT:
      return state + 1;
    case DECREMENT:
      return state - 1;
    default:
      return state;
  }
};

const LOGIN = 'LOGIN';
const LOGOUT = 'LOGOUT';

const authReducer = (state = {authenticated: false}, action) => {
  switch(action.type) {
    case LOGIN:
      return {
        authenticated: true
      }
    case LOGOUT:
      return {
        authenticated: false
      }
    default:
      return state;
  }
};

// define the root reducer here
const rootReducer = Redux.combineReducers({
  count: counterReducer,
  auth: authReducer
})

const store = Redux.createStore(rootReducer);

```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [11. Send Action Data to the Store](#redux-11) 
In action creator, we only delivered property `type`. Actually, we can pass more data. <br>

### Question
There's a basic notesReducer() and an addNoteText() action creator defined in the code editor. Finish the body of the addNoteText() function so that it returns an action object. The object should include a type property with a value of ADD_NOTE, and also a text property set to the note data that's passed into the action creator. When you call the action creator, you'll pass in specific note information that you can access for the object.<br>
Next, finish writing the switch statement in the notesReducer(). You need to add a case that handles the addNoteText() actions. This case should be triggered whenever there is an action of type ADD_NOTE and it should return the text property on the incoming action as the new state.<br>
The action is dispatched at the bottom of the code. Once you're finished, run the code and watch the console. That's all it takes to send action-specific data to the store and use it when you update store state.<br>

### Answer
```javascript
const ADD_NOTE = 'ADD_NOTE';

const notesReducer = (state = 'Initial State', action) => {
  switch(action.type) {
    // change code below this line
    case ADD_NOTE:
      return action.text;
    // change code above this line
    default:
      return state;
  }
};

const addNoteText = (note) => {
  // change code below this line
  return {
    type: ADD_NOTE,
    text: note
  };
  // change code above this line
};

const store = Redux.createStore(notesReducer);

console.log(store.getState());
store.dispatch(addNoteText('Hello!'));
console.log(store.getState());
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [12. Use Middleware to Handle Asynchronous Actions](#redux-12) 
Previous examples ignored asynchronous actions. If you need to call asynchronous actions, this is where ** middleware** kicks in. It's called **Redux Thunk middleware**. <br>
`Redux.applyMiddleware()` includes Redux Thunk middleware. This is provided as a second optional parameter to the `createStore()` function. For example, <br>
```javascript
const store = Redux.createStore(
  asyncDataReducer,
  Redux.applyMiddleware(ReduxThunk.default)
);
```
<br>
Then, to create an asynchronous action, you return a function in the action creator that takes `dispatch` as an argument. See example in the question below. <br>

### Question
Write both dispatches in the handleAsync() action creator. Dispatch requestingData() before the setTimeout() (the simulated API call). Then, after you receive the (pretend) data, dispatch the receivedData() action, passing in this data. Now you know how to handle asynchronous actions in Redux. Everything else continues to behave as before. <br>

### Answer
```javascript
const REQUESTING_DATA = 'REQUESTING_DATA'
const RECEIVED_DATA = 'RECEIVED_DATA'

const requestingData = () => { return {type: REQUESTING_DATA} }
const receivedData = (data) => { return {type: RECEIVED_DATA, users: data.users} }

const handleAsync = () => {
  return function(dispatch) {
    // dispatch request action here
    dispatch(requestingData());

    setTimeout(function() {
      let data = {
        users: ['Jeff', 'William', 'Alice']
      }
      // dispatch received data action here
      dispatch(receivedData(data));

    }, 2500);
  }
};

const defaultState = {
  fetching: false,
  users: []
};

const asyncDataReducer = (state = defaultState, action) => {
  switch(action.type) {
    case REQUESTING_DATA:
      return {
        fetching: true,
        users: []
      }
    case RECEIVED_DATA:
      return {
        fetching: false,
        users: action.users
      }
    default:
      return state;
  }
};

const store = Redux.createStore(
  asyncDataReducer,
  Redux.applyMiddleware(ReduxThunk.default)
);
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [13. Write a Counter with Redux](#redux-13) 
So far you've learned how to <br>
1. create actions and action creators <br>
2. create a Redux store <br>
3. dispatch your actions against the store <br>
4. design state updates with pure reducers <br>
5. manage complex state with reducer composition <br>
6. handle asynchronous actions <br>

### Question
In this lesson, you'll implement a simple counter with Redux from scratch. The basics are provided in the code editor, but you'll have to fill in the details! Use the names that are provided and define incAction and decAction action creators, the counterReducer(), INCREMENT and DECREMENT action types, and finally the Redux store. Once you're finished you should be able to dispatch INCREMENT or DECREMENT actions to increment or decrement the state held in the store. Good luck building your first Redux app! <br>

### Answer
```javascript
// define a constant for increment action types
// define a constant for decrement action types
const INCREMENT = 'INCREMENT'; 
const DECREMENT = 'DECREMENT'; 

// define the counter reducer which will increment or decrement the state based on the action it receives
const counterReducer = (state = 0, action) => {
  switch(action.type) {
    default: return state;
    case INCREMENT: return state + 1;
    case DECREMENT: return state - 1;
  }
}; 

// define an action creator for incrementing
const incAction = () => {
  return {
    type: INCREMENT
  }
}; 

// define an action creator for decrementing
const decAction = () => {
  return {
    type: DECREMENT
  }
}; 

// define the Redux store here, passing in your reducers
const store = Redux.createStore(counterReducer);
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [14. Never Mutate State](#redux-14) 
Immutable state means that you never modify state directly, instead, you return a new copy of state.<br>
This term is confusing. For example, there are data types of `string`, `number`, `array`, and `object`. String and number are immutable by nature. 3 is 3. Shouldn't be changed. <br>
However, array and object are mutable. <br>

### Question
There is a store and reducer in the code editor for managing to-do items. Finish writing the ADD_TO_DO case in the reducer to append a new to-do to the state. There are a few ways to accomplish this with standard JavaScript or ES6. See if you can find a way to return a new array with the item from action.todo appended to the end. <br>

### Answer
```javascript
const ADD_TO_DO = 'ADD_TO_DO';

// A list of strings representing tasks to do:
const todos = [
  'Go to the store',
  'Clean the house',
  'Cook dinner',
  'Learn to code',
];

const immutableReducer = (state = todos, action) => {
  switch(action.type) {
    case ADD_TO_DO:
      // don't mutate state here or the tests will fail
      return [ ...state, action.todo ];
    default:
      return state;
  }
};

// an example todo argument would be 'Learn React',
const addToDo = (todo) => {
  return {
    type: ADD_TO_DO,
    todo
  }
}

const store = Redux.createStore(immutableReducer);
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [15. Use the Spread Operator on Arrays](#redux-15) 
`...` is a solution from ES6 to help enforce state immutability in Redux. <br>
For example, `let newArray = [...myArray];`. <br>
If you are pushing a new value, ` [...myArray, 'new value']` <br>

### Question
Use the spread operator to return a new copy of state when a to-do is added. <br>

### Answer
```javascript
const immutableReducer = (state = ['Do not mutate state!'], action) => {
  switch(action.type) {
    case 'ADD_TO_DO':
      // don't mutate state here or the tests will fail
      return [...state, action.todo];
    default:
      return state;
  }
};

const addToDo = (todo) => {
  return {
    type: 'ADD_TO_DO',
    todo
  }
}

const store = Redux.createStore(immutableReducer);
``` 
#### [Go to Top](#1-create-a-redux-store)
<br>

## [16. Remove an Item from an Array](#redux-16) 
Removing items from an array also can be done by `...` and other methods like `slice()` and `concat()`. <br>
**It's very very useful technique so remember.** <br>

### Question
The reducer and action creator were modified to remove an item from an array based on the index of the item. Finish writing the reducer so a new state array is returned with the item at the specific index removed. <br>

### Answer
```javascript
const immutableReducer = (state = [0,1,2,3,4,5], action) => {
  switch(action.type) {
    case 'REMOVE_ITEM':
      // don't mutate state here or the tests will fail
      return [...state.slice(0, action.index), 
              ...state.slice(action.index + 1)];
    default:
      return state;
  }
};

const removeItem = (index) => {
  return {
    type: 'REMOVE_ITEM',
    index
  }
}

const store = Redux.createStore(immutableReducer);
```
#### [Go to Top](#1-create-a-redux-store)
<br>

## [17. Copy an Object with Object.assign](#redux-17)
To enforce state immutability when the state is an object, It's useful to use `Object.assign()`. It takes a target object and source objects and maps properties from the source objects to the target object. For example, <br>
`const newObject = Object.assign({}, obj1, obj2);` <br>
**Warning:** For deep cloning, we need to use other alternatives like `JSON.parse(JSON.stringify(obj1))` because `Object.assign()` copies property values (Shallow copy). <br> 
What? What does it mean? For example, <br>
```javascript
let obj1 = { a: 0 , b: { c: 0}};
let obj2 = Object.assign({}, obj1);
console.log(JSON.stringify(obj2)); // { a: 0, b: { c: 0}}

// Changing values doesn't affect others.
obj2.a = 2;
console.log(JSON.stringify(obj1)); // { a: 1, b: { c: 0}}
console.log(JSON.stringify(obj2)); // { a: 2, b: { c: 0}}

// But when it goes deeper, it is affected. It's a shallow copy.
obj2.b.c = 3;
console.log(JSON.stringify(obj1)); // { a: 1, b: { c: 3}}
console.log(JSON.stringify(obj2)); // { a: 2, b: { c: 3}} 
```
<br>

### Question
The Redux state and actions were modified to handle an object for the state. Edit the code to return a new state object for actions with type ONLINE, which set the status property to the string online. Try to use Object.assign() to complete the challenge. <br>

### Answer
```javascript
const defaultState = {
  user: 'CamperBot',
  status: 'offline',
  friends: '732,982',
  community: 'freeCodeCamp'
};

const immutableReducer = (state = defaultState, action) => {
  switch(action.type) {
    case 'ONLINE':
      // don't mutate state here or the tests will fail
      return Object.assign({}, state, {status: 'online'});
    default:
      return state;
  }
};

const wakeUp = () => {
  return {
    type: 'ONLINE'
  }
};

const store = Redux.createStore(immutableReducer);
```
#### [Go to Top](#1-create-a-redux-store)
<br>
