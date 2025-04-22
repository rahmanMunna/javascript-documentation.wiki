# JavaScript Arrays - In-Depth Guide

## 🧠 What is an Array?

An array is a **special type of object** used to store ordered collections. Arrays are flexible, allowing you to store different types of data in one collection.

---

## 🔁 Array Traversal Techniques

### 🚫 Avoid: `for...in` Loop (Not Recommended)

The `for...in` loop is intended for iterating over **object properties** and does not guarantee the order of elements in an array. It may also return indices as strings rather than numbers, leading to potential issues when working with arrays.

```js
for (let key in name) {
    console.log(key); // Returns index as string
    console.log(name[key]);
}
