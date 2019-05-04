## Question
Compare and update the inventory stored in a 2D array against a second 2D array of a fresh delivery. Update the current existing inventory item quantities (in arr1). If an item cannot be found, add the new item and quantity into the inventory array. The returned inventory array should be in alphabetical order by item.

## Approach

One thing to notice, update quantity means the sum of quantities. <br>

Let A, B arrays. A is current inventory and B is updating inventory. <br>
We are updating A => Meaning that we should loop B and for each B element, check if the element exists in A. <br>

For example, <br>
```
A = [ [21, "Bowling Ball"] ]
B = [ [67, "Bowling Ball"], [7, "Toothpaste"] ]
```
So we must start looping B then check if 'Bowling Ball' exists in A. <br>
If yes, update A at the index of 'Bowling Ball' with sum of values. <br>
If no, push as a new value in A. <br><br>
In this sense, the result of this will be, <br>

```[88, "Bowling Ball"], [7, "Toothpaste"]```

<br>

When it's done, sort in alphabetic order. 
<br>

## Answer (Spoil Alert!!)
![](https://github.com/hoonblizz/freeCodeCampQuestions/blob/master/warning.gif)


### Version 1
```
function updateInventory(arr1, arr2) {

    var cpyArr1 = arr1.slice(); // deep copy array

    // loop arr2 then find element exists in arr1
    arr2.forEach(el1 => {

        // Filtering where name is the same
        const arr1Temp = cpyArr1.filter(el2 => {
            return el2[1] == el1[1];
        });
        
        // arr1Temp is an array. Check if it's not empty.
        if( arr1Temp.length > 0 ) {

            // We assume there is the element at this point
            var getIndex = cpyArr1.indexOf(arr1Temp[0]);

            // replace element
            cpyArr1[getIndex][0] = cpyArr1[getIndex][0] + el1[0];   

        } else {
            // if not existed, add one
            cpyArr1.push(el1);
        }
        
    });

    // Order in alphabetic order
    cpyArr1.sort((el1, el2) => {
        if( el1[1] < el2[1] ) return -1;
        else return 1
        return 0;
    });

    return cpyArr1;
}

updateInventory(
[[21, "Bowling Ball"], [2, "Dirty Sock"], [1, "Hair Pin"], [5, "Microphone"]], 
[[2, "Hair Pin"], [3, "Half-Eaten Apple"], [67, "Bowling Ball"], [7, "Toothpaste"]]
)
```