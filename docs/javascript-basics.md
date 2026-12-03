# JavaScript Basics: Variables, Data Types, and Numbers

These notes cover the JavaScript fundamentals I am currently learning.

## 1. What is JavaScript?

JavaScript is a programming language used to make web pages interactive. It can also run outside the browser, for example with Node.js.

## 2. Variables

A variable stores a value that a program can use later.

```js
let age = 19;
const name = "Suren";

console.log(name);
console.log(age);
```

- `let` declares a variable whose value can be reassigned.
- `const` declares a variable that cannot be reassigned.
- Use `const` by default when you do not need reassignment; use `let` when the value needs to change.

Example:

```js
let score = 10;
score = 15; // Allowed

const country = "India";
// country = "Japan"; // Error: reassignment is not allowed
```

## 3. Basic data types

JavaScript has several built-in data types.

| Type | Example | Meaning |
| --- | --- | --- |
| String | `"Hello"` | Text |
| Number | `42`, `3.14` | Integers and decimal numbers |
| Boolean | `true`, `false` | A true/false value |
| Undefined | `let result;` | A declared variable without an assigned value |
| Null | `let selected = null;` | An intentional absence of a value |
| BigInt | `123n` | Integers larger than the Number type can safely represent |
| Symbol | `Symbol("id")` | A unique identifier |

JavaScript is dynamically typed, so a variable can hold values of different types at different times.

```js
let value = 25;
value = "twenty-five";

console.log(typeof value); // "string"
```

The `typeof` operator tells you the type of a value. One special case: `typeof null` returns `"object"` for historical reasons.

## 4. Numbers and arithmetic

JavaScript uses the `Number` type for ordinary integers and decimal numbers.

```js
const a = 10;
const b = 3;

console.log(a + b); // 13
console.log(a - b); // 7
console.log(a * b); // 30
console.log(a / b); // 3.333...
console.log(a % b); // 1 (remainder)
console.log(a ** b); // 1000 (power)
```

### Increment and decrement

```js
let count = 5;

count++; // count is now 6
count--; // count is now 5
```

### Order of operations

JavaScript follows normal mathematical precedence: multiplication and division happen before addition and subtraction. Use parentheses to make the intended order clear.

```js
const first = 2 + 3 * 4;   // 14
const second = (2 + 3) * 4; // 20
```

## 5. Converting values to numbers

Use `Number()` when you need to convert a value to a number.

```js
const input = "42";
const converted = Number(input);

console.log(converted + 8); // 50
```

If the text cannot be converted into a valid number, the result is `NaN` (Not-a-Number).

```js
console.log(Number("hello")); // NaN
console.log(Number.isNaN(Number("hello"))); // true
```

## 6. Quick practice

Try these before checking the answers:

1. What does `typeof "100"` return?
2. What is the result of `17 % 5`?
3. Which keyword should you use for a value that should not be reassigned?
4. What is the result of `(4 + 2) * 3`?

### Answers

1. `"string"`
2. `2`
3. `const`
4. `18`

---

*Learning note: Keep experimenting with small examples in the browser console or a JavaScript editor. Understanding why each output appears is more useful than memorising it.*
