## Question
Return the number of total permutations of the provided string that don't have repeated consecutive letters. Assume that all characters in the provided string are each unique.

For example, aab should return 2 because it has 6 total permutations (aab, aab, aba, aba, baa, baa), but only 2 of them (aba and aba) don't have the same letter (in this case a) repeating.




## Approach

First, we need an array of permutation which refers to all possible combinations of elements. <br>



## Answer (Spoil Alert!!)
![](https://github.com/hoonblizz/freeCodeCampQuestions/blob/master/warning.gif)


### Version 1
```
function permAlone(str) {

  var permutation = [], usedChars = [];

  function recursion (inputArr) {
    
    for(var i = 0; i < inputArr.length; i++) {

      // Insert target char
      var pickedChar = inputArr.splice(i, 1)[0];
      usedChars.push(pickedChar);

      // if end of string, push to permutation
      if (inputArr.length < 1) {
        permutation.push(usedChars.slice());
      }

      recursion(inputArr);

      // cleaning
      inputArr.splice(i, 0, pickedChar); // insert pickedChar
      usedChars.pop();

    }

    return permutation;
  }

  var resArr = recursion( str.split('') );

  // find repeatings
  var filteredArr = [];
  resArr.forEach(el => {

    var repeat = false;

    for(var i = 0; i < el.length; i++) {
      // if current is the same as previous one, mark true
      if (i > 0 && el[i] == el[i - 1]) {
        repeat = true; break;
      }
    }

    if ( !repeat ) filteredArr.push(el);
  });
  

  return filteredArr.length;
}

permAlone('aab');

```