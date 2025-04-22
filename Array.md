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
