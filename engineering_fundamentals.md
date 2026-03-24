# 🧠 Software Engineering Fundamentals
### A neuron-firing reference guide — from zero to senior

---

## TABLE OF CONTENTS
1. [How the Web Works](#how-the-web-works)
2. [JavaScript Fundamentals](#javascript-fundamentals)
3. [Asynchronous JavaScript](#asynchronous-javascript)
4. [The DOM](#the-dom)
5. [TypeScript Basics](#typescript-basics)
6. [React Core Concepts](#react-core-concepts)
7. [React Hooks Deep Dive](#react-hooks-deep-dive)
8. [React Context](#react-context)
9. [State Management](#state-management)
10. [CSS & Styling](#css--styling)
11. [APIs & HTTP](#apis--http)
12. [Data Structures](#data-structures)
13. [Algorithms & Complexity](#algorithms--complexity)
14. [Git & Version Control](#git--version-control)
15. [Databases](#databases)
16. [Authentication & Security](#authentication--security)
17. [Performance Optimization](#performance-optimization)
18. [Testing](#testing)
19. [System Design Basics](#system-design-basics)
20. [Production Mindset](#production-mindset)

---

## How the Web Works

### The Request-Response Cycle
When you type a URL and hit Enter, here is what actually happens:

```
1. Browser looks up the domain via DNS (Domain Name System)
   — DNS is like a phone book: it converts "google.com" → "142.250.80.46" (an IP address)

2. Browser opens a TCP connection to that IP address
   — TCP = Transmission Control Protocol, a reliable connection handshake

3. If the site is HTTPS, a TLS handshake happens
   — TLS encrypts the connection so nobody can read the traffic in transit

4. Browser sends an HTTP request:
   GET /search?q=hello HTTP/1.1
   Host: google.com

5. Server receives the request, processes it, and sends back a response:
   HTTP/1.1 200 OK
   Content-Type: text/html
   <html>...</html>

6. Browser receives the HTML, parses it, fetches linked CSS/JS, renders the page
```

### HTTP Status Codes (Memorize These)
```
2xx = Success
  200 OK              — Everything worked
  201 Created         — Resource was created (e.g. after a POST request)
  204 No Content      — Success but nothing to return (e.g. after a DELETE)

3xx = Redirect
  301 Moved Permanently  — URL has changed forever, update your bookmarks
  302 Found              — Temporary redirect

4xx = Client Error (you did something wrong)
  400 Bad Request        — Your request was malformed
  401 Unauthorized       — You need to log in first
  403 Forbidden          — You are logged in but not allowed
  404 Not Found          — Resource doesn't exist
  422 Unprocessable      — Request is valid but the data inside it is wrong
  429 Too Many Requests  — You are being rate limited, slow down

5xx = Server Error (server did something wrong)
  500 Internal Server Error  — Generic server crash
  502 Bad Gateway            — A proxy received a bad response from upstream
  503 Service Unavailable    — Server is down or overloaded
```

---

## JavaScript Fundamentals

### Variables
```javascript
// var   — OLD, avoid it. It is function-scoped and can be redeclared. Confusing.
// let   — Modern. Block-scoped. Can be reassigned. Use for values that change.
// const — Modern. Block-scoped. Cannot be reassigned. Use by default.

const name = "Alice";      // Will never change
let count = 0;             // Will change
count = count + 1;         // This is fine, let allows reassignment

// Block-scoped means the variable only exists inside the { } it was declared in
if (true) {
  let x = 5;
  const y = 10;
}
// console.log(x); // ERROR: x is not defined here — it died when the block ended
```

### Data Types
```javascript
// Primitive types — simple values, stored directly
const str    = "hello";          // String
const num    = 42;               // Number (all numbers, including decimals)
const bool   = true;             // Boolean
const empty  = null;             // Intentional absence of a value
const undef  = undefined;        // Variable declared but never assigned
const sym    = Symbol("id");     // Unique identifier, rarely needed by beginners

// Reference types — stored as a reference (pointer) to memory
const arr  = [1, 2, 3];          // Array: ordered list of values
const obj  = { name: "Alice" };  // Object: key-value pairs

// KEY INSIGHT: Primitives are copied by value, objects are copied by reference
let a = 5;
let b = a;
b = 10;
console.log(a); // Still 5 — a copy was made

let obj1 = { x: 1 };
let obj2 = obj1;            // obj2 points to the SAME object in memory
obj2.x = 99;
console.log(obj1.x);        // 99 — both variables point to the same object!
```

### Functions
```javascript
// Regular function declaration — hoisted (can be called before it appears in the file)
function greet(name) {
  return "Hello, " + name;
}

// Function expression — assigned to a variable, NOT hoisted
const greet = function(name) {
  return "Hello, " + name;
};

// Arrow function — shorter syntax, and "this" behaves differently (more on that later)
const greet = (name) => {
  return "Hello, " + name;
};

// If the function body is a single expression, you can omit the braces and return
const greet = (name) => "Hello, " + name;

// Default parameters — used when the caller doesn't pass that argument
const greet = (name = "Stranger") => "Hello, " + name;
greet();         // "Hello, Stranger"
greet("Alice");  // "Hello, Alice"
```

### Destructuring
```javascript
// Destructuring lets you pull values out of arrays and objects cleanly

// Object destructuring
const user = { name: "Alice", age: 30, city: "NYC" };
const { name, age } = user;
console.log(name); // "Alice"

// Rename while destructuring
const { name: userName } = user;
console.log(userName); // "Alice"

// Array destructuring
const colors = ["red", "green", "blue"];
const [first, second] = colors;
console.log(first);  // "red"
console.log(second); // "green"

// Destructuring in function parameters — very common in React
function UserCard({ name, age }) {  // Pulls name and age from the props object
  return `${name} is ${age}`;
}
```

### Spread & Rest
```javascript
// Spread (...) — expands an array or object into individual items

// Combining arrays
const a = [1, 2, 3];
const b = [4, 5, 6];
const combined = [...a, ...b]; // [1, 2, 3, 4, 5, 6]

// Copying an object (shallow copy — nested objects are still shared by reference)
const user = { name: "Alice", age: 30 };
const updatedUser = { ...user, age: 31 }; // { name: "Alice", age: 31 }
// The original user object is not modified

// Rest (...) — collects remaining items into an array
function sum(...numbers) {    // "numbers" is an array of all arguments passed
  return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3, 4); // 10
```

### Array Methods (The Big 5)
```javascript
const numbers = [1, 2, 3, 4, 5];

// .map() — transforms every item, returns a NEW array of the same length
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// .filter() — keeps only items where the condition is true, returns a NEW array
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// .reduce() — collapses the array into a single value
// (accumulator, currentItem) => nextAccumulator
const sum = numbers.reduce((total, n) => total + n, 0); // 0 is the starting value
// 15

// .find() — returns the FIRST item where the condition is true (or undefined)
const firstBig = numbers.find(n => n > 3);
// 4

// .forEach() — runs a function for each item, returns NOTHING
// Use this when you only care about side effects, not a new array
numbers.forEach(n => console.log(n));

// Chaining — these can be combined
const result = numbers
  .filter(n => n % 2 !== 0)   // Keep odd numbers: [1, 3, 5]
  .map(n => n * 10);           // Multiply each by 10: [10, 30, 50]
```

### Closures
```javascript
// A closure is when a function "remembers" variables from the scope it was created in,
// even after that outer scope has finished executing.

// This is one of the most powerful and confusing concepts in JavaScript.

function makeCounter() {
  let count = 0;             // This variable is "enclosed" in the returned function

  return function() {        // This inner function is the closure
    count++;                 // It still has access to 'count' even after makeCounter() returns
    return count;
  };
}

const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3

// Why this matters in React:
// Every time a component renders, its event handlers "close over" the current state values.
// This is why stale closures are a common React bug (covered in hooks section).
```

---

## Asynchronous JavaScript

### Why Async Exists
```javascript
// JavaScript runs on a single thread — it can only do one thing at a time.
// But fetching data from a server takes time (milliseconds to seconds).
// If JS waited synchronously, the entire browser would freeze.

// Solution: async operations. JS starts the task and moves on.
// When the task finishes, it comes back and handles the result.
```

### Promises
```javascript
// A Promise is an object representing the eventual completion or failure of an async operation.
// It has three states: pending, fulfilled (resolved), or rejected.

const promise = new Promise((resolve, reject) => {
  // Do some async work...
  const success = true;

  if (success) {
    resolve("It worked!");   // Fulfilled — pass the result forward
  } else {
    reject("It failed.");    // Rejected — pass the error forward
  }
});

// Consume the promise
promise
  .then(result => console.log(result))   // Runs if resolved
  .catch(error => console.error(error))  // Runs if rejected
  .finally(() => console.log("Done"));   // Runs either way
```

### Async / Await
```javascript
// async/await is syntactic sugar over Promises — it makes async code LOOK synchronous.
// This is the modern way to write async code. Prefer this over raw .then() chains.

// Mark the function as async — it always returns a Promise implicitly
async function fetchUser(id) {
  try {
    // await pauses execution HERE until the Promise resolves
    // The thread is NOT blocked — other code can run while waiting
    const response = await fetch(`https://api.example.com/users/${id}`);

    // response.json() is also async — it reads the response body
    const user = await response.json();

    return user;  // This becomes the resolved value of the Promise

  } catch (error) {
    // If fetch() or .json() throws, execution jumps here
    console.error("Failed to fetch user:", error);
    throw error;  // Re-throw so the caller knows it failed
  }
}

// Calling an async function always gives you a Promise back
fetchUser(1).then(user => console.log(user));

// Or use await again if you're already inside an async function
async function main() {
  const user = await fetchUser(1);
  console.log(user);
}
```

### Promise.all
```javascript
// Run multiple async operations IN PARALLEL and wait for ALL of them to finish.
// Much faster than awaiting them one by one.

async function loadDashboard() {
  // These three fetches start at the same time
  const [user, posts, comments] = await Promise.all([
    fetchUser(1),
    fetchPosts(1),
    fetchComments(1),
  ]);

  // We arrive here only when ALL THREE have completed
  return { user, posts, comments };
}

// Promise.allSettled — similar but doesn't fail if one rejects.
// Gives you the status and result/reason for each promise.
const results = await Promise.allSettled([fetchUser(1), fetchUser(999)]);
// results = [
//   { status: "fulfilled", value: { id: 1, name: "Alice" } },
//   { status: "rejected", reason: Error("Not found") }
// ]
```

---

## The DOM

### What the DOM Is
```javascript
// DOM = Document Object Model
// When the browser parses your HTML, it builds a tree of objects in memory.
// JavaScript can read and modify this tree to change what you see on screen.

// <div id="app">
//   <h1>Hello</h1>
//   <p>World</p>
// </div>

// Selecting elements
const app     = document.getElementById("app");
const heading = document.querySelector("h1");       // First match
const allParas = document.querySelectorAll("p");    // All matches (NodeList)

// Modifying elements
heading.textContent = "Hi there";         // Changes the text
heading.innerHTML   = "<strong>Hi</strong>"; // Parses HTML (careful — XSS risk)
heading.style.color = "red";             // Inline styles

// Creating and appending elements
const newEl = document.createElement("button");
newEl.textContent = "Click me";
app.appendChild(newEl);     // Adds it as the last child of #app

// Events
newEl.addEventListener("click", function(event) {
  // 'event' contains info about what happened (which key, mouse position, etc.)
  console.log("Button was clicked!", event.target);
});

// NOTE: In React you almost never touch the DOM directly.
// React manages the DOM for you via its virtual DOM diffing system.
```

---

## TypeScript Basics

### Why TypeScript
```javascript
// TypeScript is JavaScript + static types.
// Types catch bugs at COMPILE TIME (before you run the code) instead of at runtime.
// In production codebases, TypeScript is essentially required.
```

### Types & Interfaces
```typescript
// Basic types
const name: string = "Alice";
const age: number = 30;
const active: boolean = true;
const items: string[] = ["a", "b", "c"];  // Array of strings
const pair: [string, number] = ["Alice", 30]; // Tuple — fixed length, fixed types

// Union types — can be one of several types
let id: string | number = "abc";
id = 42; // Also valid

// Literal types — must be one of these exact values
type Direction = "north" | "south" | "east" | "west";
let heading: Direction = "north";
// heading = "up"; // ERROR

// Interface — defines the shape of an object
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;  // The ? means optional — this property might not exist
}

// Type alias — similar to interface, more flexible
type Point = {
  x: number;
  y: number;
};

// Functions with types
function greet(name: string): string {
  return "Hello, " + name;
}

// Generic types — a placeholder that gets filled in when you use the function
// T is just a name for "whatever type the caller uses"
function identity<T>(value: T): T {
  return value;
}
const num = identity<number>(42);   // T becomes number
const str = identity<string>("hi"); // T becomes string

// This is how React's useState is typed: useState<string>("") means state is a string
```

---

## React Core Concepts

### What React Is
```
React is a JavaScript library for building user interfaces.
The big idea: your UI is a function of your state.

  UI = f(state)

When state changes, React re-runs the function and efficiently updates the DOM.
You don't manually manipulate the DOM — React does it for you.
```

### Components
```jsx
// A React component is just a function that returns JSX.
// JSX looks like HTML but it compiles to JavaScript.

// Functional component
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
  // Curly braces {} let you escape from HTML into JavaScript
}

// Arrow function style (common in modern codebases)
const Welcome = ({ name }) => {   // Destructuring props directly
  return <h1>Hello, {name}</h1>;
};

// Usage — components are used like HTML tags
// Props are passed as attributes
function App() {
  return (
    <div>
      <Welcome name="Alice" />
      <Welcome name="Bob" />
    </div>
  );
}

// JSX Rules:
// 1. You must return a single root element (wrap in <div> or <> ... </> fragment)
// 2. class becomes className (class is a reserved word in JS)
// 3. All tags must be closed: <img /> not <img>
// 4. Event handlers are camelCase: onClick, onChange, onSubmit
```

### Props
```jsx
// Props are how parent components pass data DOWN to child components.
// Props are READ-ONLY — a child must NEVER modify its own props.
// Data flows ONE WAY: parent → child. This is called unidirectional data flow.

function Button({ label, onClick, disabled = false }) {
  // label, onClick, disabled are all received from the parent via props
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
}

function App() {
  const handleClick = () => alert("Clicked!");

  return (
    <Button
      label="Submit"
      onClick={handleClick}
      disabled={false}
    />
  );
}

// Special prop: children
// Whatever you put BETWEEN opening and closing component tags becomes props.children
function Card({ children, title }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      {children}         {/* Renders whatever was passed between <Card> tags */}
    </div>
  );
}

// Usage
<Card title="My Card">
  <p>This is the card content</p>
  <button>Click me</button>
</Card>
```

### Rendering Lists
```jsx
// To render a list of items, use .map() to convert data into JSX.
// Every item MUST have a unique "key" prop so React can track them.
// Never use the array index as a key if items can be reordered or deleted.

const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
  { id: 3, name: "Carol" },
];

function UserList() {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>   {/* key must be unique among siblings */}
          {user.name}
        </li>
      ))}
    </ul>
  );
}

// Conditional rendering
function Greeting({ isLoggedIn }) {
  // Option 1: Ternary operator
  return <div>{isLoggedIn ? <h1>Welcome back!</h1> : <h1>Please log in</h1>}</div>;
}

// Option 2: Short-circuit with &&
// If isLoggedIn is false, nothing renders (be careful: 0 && <X/> renders "0"!)
function Alert({ hasError }) {
  return <div>{hasError && <p className="error">Something went wrong</p>}</div>;
}
```

---

## React Hooks Deep Dive

### The Rules of Hooks
```
1. Only call hooks at the TOP LEVEL of a function — never inside loops, conditions, or
   nested functions. React relies on the ORDER hooks are called staying the same.

2. Only call hooks inside React function components (or custom hooks).
   Never in regular JS functions, event handlers, or class components.
```

### useState
```jsx
import { useState } from "react";

// useState is how you store data that, when changed, causes a re-render.
// Returns [currentValue, setterFunction]

function Counter() {
  // count is the current value (starts at 0)
  // setCount is the ONLY way to update it
  const [count, setCount] = useState(0);

  // WRONG: count = count + 1;  — Direct mutation, React won't know to re-render
  // RIGHT: setCount(count + 1) — React sees the change and re-renders

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

// Functional update form — use this when new state depends on old state
// Avoids stale closure bugs (see closure section)
setCount(prevCount => prevCount + 1);  // prevCount is guaranteed to be current

// Objects in state — always create a NEW object, don't mutate the existing one
const [user, setUser] = useState({ name: "Alice", age: 30 });

// WRONG: user.age = 31; setUser(user); — Mutating the same object reference
// RIGHT:
setUser(prevUser => ({ ...prevUser, age: 31 })); // Spread to copy, then override age

// Lazy initialization — if initial state is expensive to compute, pass a function
// The function runs only on the first render, not on every render
const [data, setData] = useState(() => expensiveComputation());
```

### useEffect
```jsx
import { useEffect } from "react";

// useEffect runs SIDE EFFECTS — things that happen outside the React render cycle.
// Examples: fetching data, setting up subscriptions, updating the document title.

// Anatomy:
useEffect(
  () => {
    // EFFECT: code that runs after render
    // Optionally return a cleanup function
    return () => {
      // CLEANUP: runs before the next effect runs, and when component unmounts
    };
  },
  [/* dependency array */]
);

// --- Dependency Array Variants ---

// 1. No dependency array — runs after EVERY render (rare, usually a bug)
useEffect(() => {
  console.log("Runs after every render");
});

// 2. Empty dependency array [] — runs ONCE after the first render (on mount)
// This is the equivalent of componentDidMount in class components
useEffect(() => {
  fetchData();  // Fetch initial data when the component first appears
}, []);

// 3. With dependencies — runs when the component mounts AND whenever a dependency changes
useEffect(() => {
  fetchUser(userId);  // Refetch whenever userId changes
}, [userId]);

// --- Real-world example with cleanup ---
useEffect(() => {
  // Set up a WebSocket subscription
  const subscription = api.subscribe(userId, handleNewData);

  // Cleanup: unsubscribe when userId changes or component unmounts
  // Without this, you'd accumulate stale subscriptions = memory leak
  return () => {
    subscription.unsubscribe();
  };
}, [userId]);

// COMMON MISTAKE: Forgetting dependencies
// If you use a variable inside useEffect but don't list it as a dependency,
// you get a stale closure — the effect uses the old value forever.
// The ESLint rule "react-hooks/exhaustive-deps" catches this.
```

### useRef
```jsx
import { useRef } from "react";

// useRef stores a mutable value that persists across renders WITHOUT causing a re-render.
// Unlike useState, changing a ref does NOT trigger a re-render.

// USE CASE 1: Accessing a DOM element directly
function TextInput() {
  const inputRef = useRef(null);  // null is the initial value

  const focusInput = () => {
    inputRef.current.focus();  // .current is where the actual value lives
  };

  return (
    <>
      <input ref={inputRef} type="text" />  {/* React sets inputRef.current to this DOM node */}
      <button onClick={focusInput}>Focus</button>
    </>
  );
}

// USE CASE 2: Storing a value that shouldn't trigger re-renders
// Example: storing a timer ID so you can clear it later
function Timer() {
  const [count, setCount] = useState(0);
  const timerIdRef = useRef(null);

  const start = () => {
    // Store the timer ID — changing this ref does NOT cause a re-render
    timerIdRef.current = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);
  };

  const stop = () => {
    clearInterval(timerIdRef.current);  // Access the stored ID
  };

  return <div>{count} <button onClick={start}>Start</button> <button onClick={stop}>Stop</button></div>;
}

// USE CASE 3: Tracking previous value
function usePreviousValue(value) {
  const prevRef = useRef();
  useEffect(() => {
    prevRef.current = value;  // After each render, store the current value
  });
  return prevRef.current;   // Returns what the value was BEFORE this render
}
```

### useMemo
```jsx
import { useMemo } from "react";

// useMemo memoizes (caches) the result of an expensive calculation.
// It only recalculates when one of its dependencies changes.
// Use it to avoid re-running expensive code on every render.

function ProductList({ products, filterText }) {
  // This filtering runs every render — if products is large and renders are frequent, this is slow
  // Without useMemo:
  // const filtered = products.filter(p => p.name.includes(filterText));

  // WITH useMemo: only recalculates when products or filterText changes
  const filtered = useMemo(
    () => products.filter(p => p.name.includes(filterText)),
    [products, filterText]  // Dependencies
  );

  return filtered.map(p => <div key={p.id}>{p.name}</div>);
}

// DON'T OVERUSE useMemo.
// It has overhead (storing the cache, comparing deps). For simple calculations, it's slower.
// Only use it when you can measure a real performance problem.
```

### useCallback
```jsx
import { useCallback } from "react";

// useCallback memoizes a FUNCTION (useMemo memoizes a VALUE).
// Without useCallback, every render creates a NEW function instance.
// This matters when passing callbacks to child components wrapped in React.memo.

function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  // Without useCallback: new function on every render → child re-renders even when only 'name' changes
  // WITH useCallback: same function reference if count hasn't changed → child doesn't re-render
  const handleIncrement = useCallback(() => {
    setCount(c => c + 1);
  }, []);  // Empty array: this function never needs to change

  return (
    <>
      <input value={name} onChange={e => setName(e.target.value)} />
      <MemoizedCounter onIncrement={handleIncrement} count={count} />
    </>
  );
}

// React.memo — prevents re-rendering if props haven't changed
const MemoizedCounter = React.memo(function Counter({ onIncrement, count }) {
  console.log("Counter rendered");  // Should only log when count changes, not when name changes
  return <button onClick={onIncrement}>{count}</button>;
});
```

### useReducer
```jsx
import { useReducer } from "react";

// useReducer is an alternative to useState for complex state logic.
// Instead of multiple useState calls, you have ONE state object and actions that modify it.
// Pattern: (currentState, action) → newState

// 1. Define the initial state
const initialState = { count: 0, step: 1 };

// 2. Define the reducer — a pure function that returns the next state
// A pure function: same inputs always produce same output, no side effects
function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return { ...state, count: state.count + state.step };
    case "DECREMENT":
      return { ...state, count: state.count - state.step };
    case "RESET":
      return initialState;
    case "SET_STEP":
      return { ...state, step: action.payload };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  // dispatch is the function you call to trigger an action
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count} (step: {state.step})</p>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
      <input
        type="number"
        value={state.step}
        onChange={e => dispatch({ type: "SET_STEP", payload: Number(e.target.value) })}
      />
    </div>
  );
}
```

### Custom Hooks
```jsx
// Custom hooks are functions that start with "use" and can call other hooks.
// They let you extract and REUSE stateful logic between components.

// Example: a custom hook for fetching data
function useFetch(url) {
  const [data, setData]       = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError]     = useState(null);

  useEffect(() => {
    setLoading(true);
    setError(null);

    fetch(url)
      .then(res => {
        if (!res.ok) throw new Error(`HTTP error: ${res.status}`);
        return res.json();
      })
      .then(data => setData(data))
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, [url]);

  return { data, loading, error };
}

// Usage — clean and reusable across any component
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <p>Loading...</p>;
  if (error)   return <p>Error: {error}</p>;
  return <h1>{user.name}</h1>;
}
```

---

## React Context

### What Problem Context Solves
```
Prop drilling: passing data through many component layers just to get it to a deeply nested child.

Without Context:
  App (has user)
    → Layout (passes user)
      → Sidebar (passes user)
        → UserAvatar (finally uses user)

With Context:
  App provides user via Context
  UserAvatar consumes it directly — no middle components involved
```

### Creating and Using Context
```jsx
import { createContext, useContext, useState } from "react";

// 1. Create the context — the default value is used when there's no Provider above
const ThemeContext = createContext("light");

// 2. Create a Provider component — wraps the part of the tree that needs the data
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const toggleTheme = () => setTheme(t => t === "light" ? "dark" : "light");

  // The value object is what consumers will receive
  // IMPORTANT: If you put an inline object here {{}}, it creates a new object every render
  // causing all consumers to re-render. Memoize it or use separate values.
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3. Consume in any descendant component
function ThemedButton() {
  const { theme, toggleTheme } = useContext(ThemeContext);
  // useContext subscribes this component to the context — it re-renders when the value changes

  return (
    <button
      style={{ background: theme === "light" ? "#fff" : "#333" }}
      onClick={toggleTheme}
    >
      Toggle Theme
    </button>
  );
}

// 4. Wrap your app (or the relevant subtree) in the Provider
function App() {
  return (
    <ThemeProvider>
      <ThemedButton />
    </ThemeProvider>
  );
}

// BEST PRACTICE: Create a custom hook to encapsulate the useContext call
// This gives you a nice error message if you forget the Provider
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }
  return context;
}
```

---

## State Management

### Local vs Global State
```
Local state  — useState/useReducer inside a component. Only that component cares about it.
              Example: whether a dropdown is open, form input values

Lifted state — useState in a common parent, passed down via props.
              Example: selected item in a list that two sibling components both need

Global state — lives outside components, any component can access/update it.
              Example: authenticated user, shopping cart, theme, notifications
```

### When to Reach for a State Library
```
Use local state + Context first. Only add a library (Zustand, Redux Toolkit, Jotai)
when you have:

1. Complex state with many actions (useReducer helps here too)
2. State that many disconnected components need
3. Need for time-travel debugging, persistence, or dev tools
4. Performance issues with Context (Context re-renders all consumers)
```

### Zustand (Modern, Minimal)
```javascript
import { create } from "zustand";

// Define a store — a function that receives set/get and returns state + actions
const useStore = create((set, get) => ({
  // State
  user: null,
  cart: [],

  // Actions — functions that call set() to update state
  setUser: (user) => set({ user }),

  addToCart: (item) => set(state => ({
    cart: [...state.cart, item]    // Always return a new array
  })),

  removeFromCart: (itemId) => set(state => ({
    cart: state.cart.filter(item => item.id !== itemId)
  })),

  // You can read other state via get()
  getCartTotal: () => {
    const { cart } = get();
    return cart.reduce((total, item) => total + item.price, 0);
  }
}));

// Usage in any component — select only what you need to minimize re-renders
function CartButton() {
  // This component ONLY re-renders when cart changes, not when user changes
  const cart = useStore(state => state.cart);
  const addToCart = useStore(state => state.addToCart);

  return <button onClick={() => addToCart({ id: 1, price: 10 })}>Add ({cart.length})</button>;
}
```

---

## CSS & Styling

### The Box Model
```css
/* Every HTML element is a rectangular box with these layers (outside-in): */

/* Margin   — space OUTSIDE the border (transparent, doesn't affect element size by default) */
/* Border   — the line around the element */
/* Padding  — space INSIDE the border, between border and content */
/* Content  — the actual text or child elements */

.box {
  width: 200px;    /* Content width */
  padding: 20px;   /* 20px on all sides inside the border */
  border: 2px solid black;
  margin: 10px;    /* 10px space outside the box */

  /* box-sizing: border-box — makes width INCLUDE padding and border.
     This is what you almost always want. Add it globally. */
  box-sizing: border-box;
}
```

### Flexbox
```css
/* Flexbox makes one-dimensional layouts easy (row OR column at a time) */

.container {
  display: flex;

  /* Main axis direction */
  flex-direction: row;       /* Default: left to right */
  flex-direction: column;    /* Top to bottom */

  /* Alignment on the MAIN axis (the direction of flex-direction) */
  justify-content: flex-start;   /* Pack to the start */
  justify-content: center;       /* Center */
  justify-content: flex-end;     /* Pack to the end */
  justify-content: space-between; /* Space between items, none at edges */
  justify-content: space-around;  /* Equal space around all items */

  /* Alignment on the CROSS axis (perpendicular to flex-direction) */
  align-items: stretch;    /* Default: stretch to fill the container */
  align-items: center;     /* Center on the cross axis */
  align-items: flex-start; /* Align to the start */

  /* Wrapping */
  flex-wrap: nowrap;   /* Default: cram everything in one line */
  flex-wrap: wrap;     /* Wrap to next line when items don't fit */

  gap: 16px;           /* Space between flex items */
}

.item {
  /* flex: grow shrink basis */
  flex: 1;          /* Shorthand: grow to fill available space, equally with siblings */
  flex: 0 0 200px;  /* Don't grow, don't shrink, always 200px wide */

  align-self: center; /* Override the container's align-items for this one item */
}
```

### CSS Grid
```css
/* Grid is for two-dimensional layouts (rows AND columns simultaneously) */

.container {
  display: grid;

  /* Define columns: three equal columns */
  grid-template-columns: 1fr 1fr 1fr;

  /* Or use repeat() shorthand */
  grid-template-columns: repeat(3, 1fr);  /* Same as above */

  /* 1fr = 1 fraction of the available space */
  /* Mix units: fixed sidebar + flexible main */
  grid-template-columns: 250px 1fr;

  /* Define rows */
  grid-template-rows: auto 1fr auto;  /* header, main, footer */

  gap: 16px;  /* Space between grid cells */
}

/* Place items manually */
.header {
  grid-column: 1 / -1;   /* Span from line 1 to the last line (-1 = last) */
}

.sidebar {
  grid-row: 2 / 3;        /* Occupy row 2 */
}

/* Responsive grid without media queries */
.responsive-grid {
  display: grid;
  /* auto-fill: create as many columns as fit; minmax: each column min 200px, max equal share */
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}
```

### Tailwind CSS (Utility-First)
```jsx
// Tailwind provides utility classes that map directly to CSS properties.
// Instead of writing CSS files, you apply classes directly in your JSX.

// p-4     = padding: 1rem (16px)
// m-2     = margin: 0.5rem
// flex    = display: flex
// gap-4   = gap: 1rem
// text-lg = font-size: 1.125rem
// font-bold = font-weight: 700
// bg-blue-500 = background-color: specific blue
// text-white  = color: white
// rounded-lg  = border-radius: 0.5rem
// shadow-md   = box-shadow: medium shadow
// hover:bg-blue-600 = bg-blue-600 ONLY on hover
// sm:flex  = display: flex ONLY on screens 640px and wider (responsive breakpoints)

function Button({ label }) {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition">
      {label}
    </button>
  );
}
```

---

## APIs & HTTP

### REST API Conventions
```
REST = Representational State Transfer. It's a set of conventions for designing APIs.

Resources are nouns, HTTP methods are verbs:

GET    /users         — List all users
GET    /users/123     — Get user with ID 123
POST   /users         — Create a new user (send data in the request body)
PUT    /users/123     — Replace user 123 entirely
PATCH  /users/123     — Partially update user 123
DELETE /users/123     — Delete user 123

Nested resources:
GET    /users/123/posts      — All posts by user 123
POST   /users/123/posts      — Create a post for user 123
```

### Fetching Data
```javascript
// The Fetch API is built into the browser for making HTTP requests

// GET request
async function getUsers() {
  const response = await fetch("https://api.example.com/users", {
    method: "GET",
    headers: {
      "Authorization": "Bearer <token>",  // Auth token if required
      "Content-Type": "application/json"
    }
  });

  if (!response.ok) {
    // response.ok is true for 2xx status codes
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();  // Parses the JSON response body
}

// POST request — sending data to create something
async function createUser(userData) {
  const response = await fetch("https://api.example.com/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(userData)  // Must stringify JS object to JSON
  });

  if (!response.ok) {
    const error = await response.json(); // Server might send error details
    throw new Error(error.message);
  }

  return response.json();
}
```

### React Query (TanStack Query)
```jsx
// React Query is the industry standard for server state management in React.
// It handles caching, loading/error states, refetching, and more automatically.

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

// Querying data
function UserProfile({ userId }) {
  const { data: user, isLoading, isError, error } = useQuery({
    queryKey: ["user", userId],   // Cache key — unique identifier for this data
    queryFn: () => fetchUser(userId),  // The function that fetches the data
    staleTime: 5 * 60 * 1000,    // Data is "fresh" for 5 minutes, don't refetch
  });

  if (isLoading) return <Spinner />;
  if (isError)   return <Error message={error.message} />;
  return <div>{user.name}</div>;
}

// Mutating data (create, update, delete)
function UpdateUser({ userId }) {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: (newData) => updateUser(userId, newData),
    onSuccess: () => {
      // Invalidate and refetch the user query so the UI shows fresh data
      queryClient.invalidateQueries({ queryKey: ["user", userId] });
    },
  });

  return (
    <button onClick={() => mutation.mutate({ name: "New Name" })}>
      {mutation.isPending ? "Saving..." : "Update Name"}
    </button>
  );
}
```

---

## Data Structures

### Arrays vs Objects (When to Use Which)
```javascript
// Array — use when ORDER matters or you have a list of similar items
const users = [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }];
users[0];             // Access by index — O(1) fast
users.find(u => u.id === 2); // Search — O(n), must scan the whole array

// Object / Map — use when you need fast LOOKUP by a key
const usersById = {
  1: { id: 1, name: "Alice" },
  2: { id: 2, name: "Bob" },
};
usersById[2];   // Access by key — O(1) fast, no scanning

// Converting an array to a lookup object — a very common performance optimization
const users = [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }];
const usersMap = users.reduce((acc, user) => {
  acc[user.id] = user;
  return acc;
}, {});
// Now: usersMap[1] → { id: 1, name: "Alice" }
```

### Map and Set
```javascript
// Map — like an object but keys can be any type, and it maintains insertion order
const map = new Map();
map.set("key", "value");
map.set(42, "a number key");
map.set(someObject, "an object key");
map.get("key");      // "value"
map.has("key");      // true
map.size;            // 3
map.delete("key");

// Set — like an array but all values are UNIQUE
const set = new Set([1, 2, 2, 3, 3, 3]);
console.log([...set]); // [1, 2, 3] — duplicates removed

// Great for deduplication
const unique = [...new Set(arrayWithDuplicates)];

// Great for O(1) "has this been seen?" lookups instead of O(n) array.includes()
const seen = new Set();
seen.add("alice@example.com");
seen.has("alice@example.com"); // true — O(1)
```

---

## Algorithms & Complexity

### Big O Notation
```
Big O describes how an algorithm's performance scales as input size grows.
It tells you the WORST CASE scenario.

O(1)       — Constant. Same speed regardless of input size.
             Example: array[0], object lookup by key

O(log n)   — Logarithmic. Doubles input → only one more step.
             Example: binary search, sorted tree lookup

O(n)       — Linear. Doubles input → doubles the work.
             Example: looping through an array once

O(n log n) — Linearithmic. Slightly worse than linear.
             Example: efficient sorting (merge sort, quicksort)

O(n²)      — Quadratic. Doubles input → 4x the work.
             Example: nested loops, bubble sort

O(2^n)     — Exponential. Adding one item → doubles the work. AVOID.

In interviews and production: if you have nested loops, ask yourself if there's
a way to restructure with a Map/Set to reduce O(n²) to O(n).
```

### Sorting
```javascript
// JavaScript's built-in .sort() sorts LEXICOGRAPHICALLY by default (alphabetical)
[10, 9, 2, 1, 100].sort();  // [1, 10, 100, 2, 9] ← WRONG for numbers!

// Always pass a comparator for numbers
[10, 9, 2, 1, 100].sort((a, b) => a - b);  // Ascending: [1, 2, 9, 10, 100]
[10, 9, 2, 1, 100].sort((a, b) => b - a);  // Descending: [100, 10, 9, 2, 1]

// Sort objects by a property
const users = [{ name: "Charlie" }, { name: "Alice" }, { name: "Bob" }];
users.sort((a, b) => a.name.localeCompare(b.name)); // Alphabetically
```

---

## Git & Version Control

### Core Concepts
```
Repository (repo) — a folder tracked by Git containing your code + its full history
Commit            — a snapshot of your code at a point in time, with a message
Branch            — a parallel line of development, doesn't affect other branches
Merge             — combining changes from one branch into another
Pull Request (PR) — a request to merge your branch into the main branch (with review)
```

### Essential Commands
```bash
# Setup
git clone <url>                  # Download a repository to your machine
git init                         # Initialize a new Git repo in the current folder

# Daily workflow
git status                       # See which files have changed
git add .                        # Stage ALL changed files for the next commit
git add src/components/Button.js # Stage a specific file
git commit -m "Add button component" # Save a snapshot with a message
git push origin main             # Upload your commits to the remote (GitHub)
git pull origin main             # Download and merge remote commits

# Branches
git checkout -b feature/login    # Create and switch to a new branch
git checkout main                # Switch to the main branch
git branch                       # List all local branches
git merge feature/login          # Merge a branch into the current branch

# Viewing history
git log --oneline                # One line per commit
git diff                         # See unstaged changes

# Undoing things
git restore <file>               # Discard changes to a file (DESTRUCTIVE, can't undo)
git reset HEAD~1                 # Undo the last commit but keep the file changes staged
git revert <commit-hash>         # Create a new commit that undoes a previous one (safe)
```

### Commit Message Best Practices
```
Use the imperative mood: "Add feature" not "Added feature"
Keep the first line under 72 characters
Reference ticket numbers when applicable

Good examples:
  feat: add user authentication flow
  fix: resolve infinite loop in useEffect
  refactor: extract validation logic into custom hook
  chore: update dependencies to latest versions
```

---

## Databases

### SQL Basics
```sql
-- SQL (Structured Query Language) — used to talk to relational databases
-- Examples: PostgreSQL, MySQL, SQLite

-- SELECT — retrieve data
SELECT * FROM users;                    -- All columns, all rows
SELECT name, email FROM users;          -- Specific columns
SELECT * FROM users WHERE age > 25;     -- Filter with WHERE
SELECT * FROM users ORDER BY name ASC;  -- Sort ascending
SELECT * FROM users LIMIT 10 OFFSET 20; -- Pagination: skip 20, get next 10

-- INSERT — create a record
INSERT INTO users (name, email, age)
VALUES ('Alice', 'alice@example.com', 30);

-- UPDATE — modify a record
UPDATE users SET age = 31 WHERE id = 1;
-- ALWAYS include WHERE when updating — without it, ALL rows are updated!

-- DELETE — remove a record
DELETE FROM users WHERE id = 1;
-- ALWAYS include WHERE when deleting — without it, ALL rows are deleted!

-- JOIN — combine rows from two tables based on a related column
-- users has an id; posts has a user_id that references users.id
SELECT users.name, posts.title
FROM posts
JOIN users ON posts.user_id = users.id;   -- INNER JOIN: only rows that match in both tables

SELECT users.name, posts.title
FROM users
LEFT JOIN posts ON posts.user_id = users.id; -- LEFT JOIN: all users, even those with no posts

-- Aggregate functions
SELECT COUNT(*) FROM users;              -- Total number of users
SELECT AVG(age) FROM users;             -- Average age
SELECT MAX(age), MIN(age) FROM users;   -- Oldest and youngest

-- GROUP BY — group rows and apply aggregates per group
SELECT user_id, COUNT(*) AS post_count
FROM posts
GROUP BY user_id
HAVING COUNT(*) > 5;  -- HAVING filters AFTER grouping (WHERE filters before)
```

### Indexes
```sql
-- An index is a data structure that makes lookups FAST at the cost of slower writes and more storage.
-- Without an index, every query scans the ENTIRE table (O(n)).
-- With an index, lookups can be O(log n) or O(1).

-- Create an index on a column you frequently query or join on
CREATE INDEX idx_users_email ON users(email);
-- Now: SELECT * FROM users WHERE email = 'x@y.com' is fast

-- Primary keys are automatically indexed.
-- Foreign keys should usually be indexed.
-- Columns in WHERE, JOIN, and ORDER BY clauses benefit from indexes.

-- DON'T over-index — every index slows down INSERT/UPDATE/DELETE
-- and takes storage space.
```

---

## Authentication & Security

### JWT (JSON Web Tokens)
```
A JWT is a compact, URL-safe token used to prove identity.
It has three base64-encoded parts separated by dots:

HEADER.PAYLOAD.SIGNATURE

Header:  { "alg": "HS256", "typ": "JWT" }
Payload: { "userId": 123, "email": "alice@example.com", "exp": 1700000000 }
Signature: HMAC of the above using a secret key (only the server knows the secret)

Flow:
1. User logs in with username/password
2. Server verifies credentials, creates a JWT signed with its secret
3. Server returns the JWT to the client
4. Client stores it (usually in memory or a cookie)
5. Client sends it in every subsequent request: Authorization: Bearer <token>
6. Server verifies the signature to trust the token's contents

NEVER store JWTs in localStorage — vulnerable to XSS attacks.
Use HttpOnly cookies — JavaScript can't read them, so XSS can't steal them.
```

### Common Security Vulnerabilities
```
XSS (Cross-Site Scripting)
  — Attacker injects malicious JS into your page via user input
  — Prevention: never use innerHTML with user data; React's JSX escapes by default

SQL Injection
  — Attacker manipulates a SQL query via user input
  — Example: input "'; DROP TABLE users; --" in a poorly written form
  — Prevention: ALWAYS use parameterized queries / prepared statements
    BAD:  `SELECT * FROM users WHERE name = '${userInput}'`
    GOOD: db.query("SELECT * FROM users WHERE name = $1", [userInput])

CSRF (Cross-Site Request Forgery)
  — Attacker tricks a user's browser into making an unintended request
  — Prevention: CSRF tokens, SameSite cookie attribute

Exposed Secrets
  — NEVER commit API keys, passwords, or secrets to Git
  — Use .env files and add them to .gitignore
  — Use environment variables: process.env.API_KEY
```

---

## Performance Optimization

### React Performance
```jsx
// 1. Avoid unnecessary re-renders

// React.memo — wraps a component. Only re-renders if props changed.
const ExpensiveChild = React.memo(({ data }) => {
  return <div>{data.name}</div>;
});

// 2. Code splitting — don't load all JS upfront
import { lazy, Suspense } from "react";

// The SettingsPage JS bundle is only downloaded when the user navigates to it
const SettingsPage = lazy(() => import("./pages/SettingsPage"));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <SettingsPage />
    </Suspense>
  );
}

// 3. Virtualize long lists — only render what's visible on screen
// Libraries: react-window, react-virtual
// Rendering 10,000 rows at once will freeze the browser.
// Virtualization renders only the ~20 currently visible rows.

// 4. Debouncing — delay execution until the user stops typing
import { useMemo } from "react";
import { debounce } from "lodash";

function SearchInput({ onSearch }) {
  // Creates a debounced function that waits 300ms after the last keystroke
  const debouncedSearch = useMemo(
    () => debounce(onSearch, 300),
    [onSearch]
  );

  return <input onChange={e => debouncedSearch(e.target.value)} />;
}
```

### Web Performance Metrics
```
Core Web Vitals — Google's metrics for user experience:

LCP (Largest Contentful Paint)
  — Time until the largest visible element loads
  — Good: < 2.5s

FID (First Input Delay) / INP (Interaction to Next Paint)
  — Time from first interaction to browser response
  — Good: < 100ms

CLS (Cumulative Layout Shift)
  — How much the page layout shifts unexpectedly while loading
  — Good: < 0.1 (elements shouldn't jump around)
```

---

## Testing

### Testing Pyramid
```
                /\
               /  \
              / E2E \         ← Few: Full browser tests (Cypress, Playwright)
             /--------\
            /Integration\     ← Some: Testing multiple units together
           /--------------\
          /   Unit Tests    \ ← Many: Testing individual functions/components
         /------------------\

More tests at the bottom (fast, cheap, isolated)
Fewer tests at the top (slow, expensive, realistic)
```

### Unit Testing with Vitest / Jest
```javascript
import { describe, it, expect } from "vitest";

// The function we're testing
function add(a, b) { return a + b; }

// describe — groups related tests
describe("add function", () => {

  // it / test — a single test case
  it("adds two positive numbers", () => {
    const result = add(2, 3);
    expect(result).toBe(5);   // Assertion: result must equal 5
  });

  it("handles negative numbers", () => {
    expect(add(-1, -1)).toBe(-2);
  });

  it("returns a number", () => {
    expect(typeof add(1, 2)).toBe("number");
  });
});

// Common matchers
expect(value).toBe(5);              // Strict equality (===)
expect(value).toEqual({ a: 1 });    // Deep equality (for objects/arrays)
expect(value).toBeTruthy();         // Truthy (not null/undefined/false/0/"")
expect(value).toBeFalsy();
expect(fn).toThrow("error message"); // Function throws an error
expect(mockFn).toHaveBeenCalled();   // Mock function was called
expect(mockFn).toHaveBeenCalledWith("arg1"); // Called with specific arguments
```

### Testing React Components
```jsx
import { render, screen, fireEvent } from "@testing-library/react";
import { describe, it, expect } from "vitest";

function Counter() {
  const [count, setCount] = React.useState(0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}

describe("Counter", () => {
  it("starts at 0", () => {
    render(<Counter />);
    // screen.getByText finds an element by its visible text
    expect(screen.getByText("Count: 0")).toBeInTheDocument();
  });

  it("increments when button is clicked", () => {
    render(<Counter />);
    const button = screen.getByRole("button", { name: "Increment" });
    fireEvent.click(button);
    expect(screen.getByText("Count: 1")).toBeInTheDocument();
  });
});

// Testing philosophy: "Test behavior, not implementation."
// Don't test that useState was called — test that the user SEES the right count.
```

---

## System Design Basics

### Caching
```
Caching stores the result of expensive operations so you can serve them fast next time.

Browser cache — static assets (JS, CSS, images) stored on the user's device
CDN (Content Delivery Network) — copies of static files on servers worldwide
   — User in Tokyo gets files from Tokyo, not your server in Virginia
Server-side cache — storing DB query results in memory (Redis)
   — Avoids hitting the database for the same query repeatedly

Cache Invalidation — the hard problem: when should you clear the cache?
   — Time-based: expire after N minutes
   — Event-based: clear when the underlying data changes

"There are only two hard things in computer science:
 cache invalidation and naming things." — Phil Karlton
```

### Load Balancing
```
A load balancer sits in front of multiple servers and distributes incoming requests.

  Client → Load Balancer → Server 1
                        → Server 2
                        → Server 3

Why: One server has limits. More traffic = more servers = need to spread the load.
Also provides redundancy: if Server 2 crashes, requests go to 1 and 3.

Strategies:
  Round robin  — send to servers in rotation (1, 2, 3, 1, 2, 3...)
  Least conn.  — send to the server with fewest active connections
  IP hash      — same user always goes to the same server (useful for sessions)
```

### Databases: SQL vs NoSQL
```
SQL (Relational) — PostgreSQL, MySQL
  ✓ Strong data integrity, relationships, ACID transactions
  ✓ Complex queries with JOINs
  ✓ Great when data structure is known and stable
  ✗ Harder to scale horizontally (splitting across many machines)
  ✗ Schema changes require migrations

NoSQL — MongoDB (document), Redis (key-value), DynamoDB (key-value/document)
  ✓ Flexible schema — store any shape of data
  ✓ Easier horizontal scaling
  ✓ Fast for simple lookups by key
  ✗ No JOINs, limited query flexibility
  ✗ Weaker consistency guarantees (eventually consistent)

Default to SQL (PostgreSQL). Switch to NoSQL only when you have a specific reason.
```

---

## Production Mindset

### Error Handling
```javascript
// Never let errors fail silently. Always handle or propagate them.

// API routes: catch errors and return meaningful responses
async function handler(req, res) {
  try {
    const user = await db.users.findById(req.params.id);

    if (!user) {
      return res.status(404).json({ error: "User not found" });  // 404, not 500
    }

    res.json(user);
  } catch (error) {
    console.error("Failed to fetch user:", error);  // Log for debugging
    res.status(500).json({ error: "Internal server error" }); // Never expose stack traces
  }
}

// React Error Boundaries — catch render errors and show a fallback UI
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    logErrorToService(error, info);  // Send to Sentry, Datadog, etc.
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong. Please refresh.</h1>;
    }
    return this.props.children;
  }
}
```

### Environment Variables
```bash
# .env — local secrets. NEVER commit this file to Git.
DATABASE_URL=postgresql://localhost:5432/myapp
API_KEY=secret_key_here
JWT_SECRET=super_secret

# .env.example — a template showing what variables exist, with fake values.
# COMMIT this file — it tells other developers what variables they need.
DATABASE_URL=postgresql://localhost:5432/your_db_name
API_KEY=your_api_key_here
JWT_SECRET=your_jwt_secret_here
```

```javascript
// Access in Node.js
const dbUrl = process.env.DATABASE_URL;

// In React / Vite — variables must be prefixed with VITE_ to be accessible
const apiUrl = import.meta.env.VITE_API_URL;
// NEVER put secrets here — this code runs in the browser and is publicly visible!
```

### Logging
```javascript
// Use structured logging in production — machines parse it, not humans
const logger = {
  info: (message, meta = {}) => console.log(JSON.stringify({ level: "info", message, ...meta, timestamp: new Date().toISOString() })),
  error: (message, meta = {}) => console.error(JSON.stringify({ level: "error", message, ...meta, timestamp: new Date().toISOString() })),
};

// Good log — tells you everything you need to debug
logger.info("User created", { userId: 123, email: "alice@example.com", duration_ms: 45 });

// Bad logs
console.log("it worked");           // What worked? Which user? When?
console.log(user);                  // Dumps the entire object — hard to search
console.log("Error: " + error);    // Lose the stack trace
```

### Code Review Checklist
```
Before submitting a PR, ask yourself:

□ Does every function do ONE thing?
□ Are variable and function names descriptive?
□ Is error handling in place for every async operation?
□ Are there no hardcoded secrets or URLs?
□ Did I remove all console.log() debug statements?
□ Are there unit tests for the new logic?
□ Could a new team member understand this code in 5 minutes?
□ Is there any duplicated logic that should be extracted?
□ Are database queries protected against injection?
□ Are there any N+1 query problems? (fetching N items then making N separate DB calls)
```

---

## Quick Reference Cheat Sheet

```
Array Methods at a Glance:
  .map()         → transform all items         → new array (same length)
  .filter()      → keep matching items         → new array (shorter or same)
  .reduce()      → collapse to one value       → single value
  .find()        → first match                 → item or undefined
  .some()        → any match?                  → boolean
  .every()       → all match?                  → boolean
  .includes()    → does it contain this?       → boolean
  .flat()        → flatten nested arrays       → new flattened array
  .flatMap()     → map then flatten            → new array

React Hooks at a Glance:
  useState       → store reactive data, triggers re-render on change
  useEffect      → run side effects after render (fetch, subscriptions)
  useRef         → store value without re-render, or reference DOM nodes
  useMemo        → cache expensive computed values
  useCallback    → cache functions to prevent child re-renders
  useContext     → consume a Context value
  useReducer     → useState for complex/multiple state updates

HTTP Methods at a Glance:
  GET            → read (idempotent — calling twice is same as once)
  POST           → create
  PUT            → replace entirely
  PATCH          → partial update
  DELETE         → remove

Git at a Glance:
  status         → what changed?
  add .          → stage everything
  commit -m ""   → save snapshot
  push           → upload to remote
  pull           → download from remote
  checkout -b    → new branch
  merge          → combine branches
```

---

*This document is a living reference. The best engineers don't memorize everything — they know the concepts deeply enough to recognize when to apply them and where to look when they don't.*
