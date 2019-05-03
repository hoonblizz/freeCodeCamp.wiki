## Question

Create a function that takes two or more arrays and returns an array of the symmetric difference (△ or ⊕) of the provided arrays.

Given two sets (for example set A = {1, 2, 3} and set B = {2, 3, 4}), the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both (A △ B = C = {1, 4}). For every additional symmetric difference you take (say on a set D = {2, 3}), you should get the set with elements which are in either of the two the sets but not both (C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4}). The resulting array must contain only unique values (no duplicates).

## Approach

First, we need something like, 'comparing each argument'. <br>
The best practice of this is using 'Reduce'

[What is Reduce?](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)

We are going to loop each array and pick whatever that is **NOT** included. 


## Answer (Spoiler Alert!)
![](https://github.com/hoonblizz/freeCodeCampQuestions/blob/master/warning.gif)

### Version 1
```
function sym(args) {

  // arguments into array
  var argArr = [];
  for(var i = 0;  i < arguments.length; i++) {
    argArr.push(arguments[i]);
  }

  var reduceFcn = function (arg1, arg2) {

    var res = [];

    // Pick what arg1 has but not arg2
    arg1.forEach((el) => {
      if (arg2.indexOf(el) == -1) res.push(el);
    });

    // Pick what arg2 has but not arg1
    arg2.forEach((el) => {
      if (arg1.indexOf(el) == -1) res.push(el);
    });

    // Filter duplicates in result
    var newRes = [];
    res.forEach((el) => {
      if(newRes.indexOf(el) == -1) newRes.push(el);
    });

    return newRes;
  }

  return argArr.reduce(reduceFcn);
  
}

sym([3, 3, 3, 2, 5], [2, 1, 5, 7], [3, 4, 6, 6], [1, 2, 3]);
```
It seems like there are some duplicating codes in Version 1. 
Let's simplify it.

<br><br>

### Version 2

```
function sym(args) {

  // arguments into array
  var argArr = [];
  for(var i = 0;  i < arguments.length; i++) {
    argArr.push(arguments[i]);
  }

  var checkIfElementExists = function (arr, el) {
    if (arr.indexOf(el) == -1) return true;
    return false;
  }

  var reduceFcn = function (arg1, arg2) {

    var res = [];

    // Pick what arg1 has but not arg2
    arg1.forEach((el) => {
      if (checkIfElementExists(arg2, el)) res.push(el);
    });

    // Pick what arg2 has but not arg1
    arg2.forEach((el) => {
      if (checkIfElementExists(arg1, el)) res.push(el);
    });

    // Filter duplicates in result
    var newRes = [];
    res.forEach((el) => {
      if(checkIfElementExists(newRes, el)) newRes.push(el);
    });

    return newRes;
  }

  return argArr.reduce(reduceFcn);
  
}

sym([3, 3, 3, 2, 5], [2, 1, 5, 7], [3, 4, 6, 6], [1, 2, 3]);
```

Guess we can simplify even more from Version 2. 


<br><br>

### Version 3

```
function sym(args) {

  // arguments into array
  var argArr = [];
  for(var i = 0;  i < arguments.length; i++) {
    argArr.push(arguments[i]);
  }

  var checkIfElementExists = function (arr, el) {
    if (arr.indexOf(el) == -1) return true;
    return false;
  }

  var pushWhatIsNotIncluded = function (baseArr, targerArr) {
    var tempArr = [];
    baseArr.forEach((el) => {
      if (checkIfElementExists(targerArr, el)) tempArr.push(el);
    });
    return tempArr;
  }

  var reduceFcn = function (arg1, arg2) {

    var res, res1, res2, newRes = [];

    res1 = pushWhatIsNotIncluded(arg1, arg2);
    res2 = pushWhatIsNotIncluded(arg2, arg1);

    res = res1.concat(res2);
    
    // Filter duplicates in result
    res.forEach((el) => {
      if(checkIfElementExists(newRes, el)) newRes.push(el);
    });

    return newRes;
  }

  return argArr.reduce(reduceFcn);
  
}

sym([3, 3, 3, 2, 5], [2, 1, 5, 7], [3, 4, 6, 6], [1, 2, 3]);
```