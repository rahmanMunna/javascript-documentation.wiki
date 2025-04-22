# JavaScript Arrays - In-Depth Guide

## 🧠 What is an Array?
An array is a **special type of object** used to store ordered collections. Arrays are flexible, allowing you to store different types of data in one collection.

```js
let name = ['Rahim', 'Karim', 'Yousuf', 'Monem'];
console.log(typeof name); // object
Accessing Elements
console.log(name['1']); // Karim
console.log(name[1]);    // Karim

🔁 Array Traversal Techniques
🚫 Avoid: for...in Loop (Not Recommended)
The for...in loop is intended for iterating over objects and does not guarantee order in arrays.
for (let key in name) {
    console.log(key); // Returns index as string
    console.log(name[key]);
}

✅ Recommended Methods
1. Classic for loop
js
Copy
Edit
for (let i = 0; i < name.length; i++) {
    console.log(name[i]);
}
2. for...of loop
js
Copy
Edit
for (let value of name) {
    console.log(value);
}
3. .forEach()
js
Copy
Edit
name.forEach((element, index, array) => {
    console.log(`${index}: ${element}`);
});
Note: Cannot break or return a new array.

Used for iteration and side effects.

Modify values using .forEach()
js
Copy
Edit
name.forEach((element, idx, arr) => {
    arr[idx] = element + ' Modified';
});
console.log(name);
🧪 Arrays Are Dynamic and Mutable
js
Copy
Edit
let arr1 = ['string', 1, 2, 7.5, true];
let arr2 = arr1;
arr2.push('New Value');
console.log(arr1); // arr1 also changed

arr1 = [10, 20];
console.log(arr2); // Still has old reference
Object.freeze() to make immutable
js
Copy
Edit
arr1 = Object.freeze(arr1);
// arr1.push(30); // ❌ Error
🧠 Arrays Can Contain Anything
An array can hold any data type, including numbers, strings, objects, and even functions.

js
Copy
Edit
let arr = [
  1,
  'string',
  true,
  function(param) { console.log('Function says:', param); },
  (x) => console.log('Arrow function:', x),
  { id: 1, name: 'John' },
  [1, 2, 3],
  function() { console.log('No param function'); }
];

arr[3]('Hello');        // Call regular function
arr[4]('Arrow Call');   // Call arrow function
arr[7]();               // Call anonymous function
🛠 Array Methods
🔧 Methods That Modify the Original Array
let a = [1, 2, 3];
a.push(4);       // [1, 2, 3, 4]
a.pop();         // [1, 2, 3]
a.unshift(0);    // [0, 1, 2, 3]
a.shift();       // [1, 2, 3]
🧼 Methods That Do Not Modify the Original Array

let b = [1, 2, 3];
let c = b.concat([4, 5]);     // [1, 2, 3, 4, 5]
let d = b.slice(0, 2);        // [1, 2]
let str = b.join('-');        // '1-2-3'
console.log(b.includes(2));   // true
⚠ reverse() modifies the array:


let r = [1, 2, 3];
r.reverse();
console.log(r); // [3, 2, 1]
🧠 Callback-Based Methods
1. .forEach() - Just Iterate

['a', 'b'].forEach((el, i) => console.log(i, el));
2. .map() - Transform Elements

let nums = [1, 2, 3];
let squared = nums.map(n => n * n); // [1, 4, 9]
3. .filter() - Match Elements

let even = nums.filter(n => n % 2 === 0); // [2]
4. .find() - First Match
let firstEven = nums.find(n => n % 2 === 0); // 2
5. .findIndex() - First Match Index

let index = nums.findIndex(n => n > 2); // 2
