# Experiment 1 – ExpressJS: Routing, HTTP Methods and Middleware

## 1(a) Define Routes, Handling Routes, Route Parameters, Query Parameters and URL Building

### Aim
To write a program using ExpressJS to demonstrate routing, HTTP methods, route parameters, query parameters and URL building.

### Description
ExpressJS is a web application framework for Node.js used to develop web applications and APIs. Routing defines how the server responds to different client requests.

- **Routing:** Defines URL paths and their responses.
- **Route Parameters:** Pass values through URLs using `req.params`.
- **Query Parameters:** Pass additional information through URLs using `req.query`.
- **HTTP Methods:** GET retrieves data, POST submits data, PUT updates data and DELETE removes data.
- **URL Building:** Used to construct URLs using JavaScript.

### Program (`app.js`)

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Home route
app.get('/', (req, res) => {
    res.send("Welcome to ExpressJS");
});

// Route parameter
app.get('/user/:id', (req, res) => {
    res.send("User ID: " + req.params.id);
});

// Query parameter
app.get('/search', (req, res) => {
    res.send("Search: " + req.query.name);
});

// URL building
app.get('/url', (req, res) => {
    const url = new URL('http://localhost:3000/user/101');
    res.send("Generated URL: " + url.href);
});

// POST method
app.post('/add', (req, res) => {
    res.send("Data added successfully");
});

// PUT method
app.put('/update', (req, res) => {
    res.send("Data updated successfully");
});

// DELETE method
app.delete('/delete', (req, res) => {
    res.send("Data deleted successfully");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Execution

```bash
npm init -y
npm install express
node app.js
```

### Output

| Request | Output |
|---|---|
| GET `/` | Welcome to ExpressJS |
| GET `/user/101` | User ID: 101 |
| GET `/search?name=Chaitu` | Search: Chaitu |
| GET `/url` | Generated URL: http://localhost:3000/user/101 |
| POST `/add` | Data added successfully |
| PUT `/update` | Data updated successfully |
| DELETE `/delete` | Data deleted successfully |

### Result
Thus, the ExpressJS program was successfully executed to demonstrate routing, HTTP methods, route parameters, query parameters and URL building.

---

## 1(b) Working of Middleware in ExpressJS

### Aim
To write a program using ExpressJS to demonstrate the working of middleware.

### Description
Middleware in ExpressJS is a function that executes during the request-response cycle. It has access to the request object (`req`), response object (`res`) and the `next()` function.

Middleware is used for logging, authentication, data processing and error handling.

**Working of Middleware:**

1. The client sends a request to the server.
2. Middleware receives the request.
3. It performs the required operation.
4. The `next()` function passes control to the next middleware or route handler.
5. The server sends a response to the client.

**Important Functions:**

- `app.use()` – Registers middleware.
- `req` – Contains request information.
- `res` – Sends a response to the client.
- `next()` – Passes control to the next function.

### Program (`middleware.js`)

```javascript
const express = require('express');
const app = express();

// Middleware
app.use((req, res, next) => {
    console.log("Middleware executed");
    next();
});

// Home route
app.get('/', (req, res) => {
    res.send("Welcome to ExpressJS");
});

// About route
app.get('/about', (req, res) => {
    res.send("This is About Page");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Execution

```bash
npm init -y
npm install express
node middleware.js
```

### Output

**Browser:** `http://localhost:3000/`

```text
Welcome to ExpressJS
```

**Terminal:**

```text
Server running on port 3000
Middleware executed
```

**Browser:** `http://localhost:3000/about`

```text
This is About Page
```

**Terminal:**

```text
Middleware executed
```

### Result
Thus, the ExpressJS program was successfully executed to demonstrate the working of middleware.
# Experiment 2: ExpressJS – Templating and Form Data

## 2(a) Write a program using Templating Engine (EJS)

### Aim
To write a program using the EJS templating engine in ExpressJS.

### Description
A templating engine is used to generate dynamic HTML pages. EJS (Embedded JavaScript) allows us to embed JavaScript code inside HTML using special tags such as `<%= %>`.

### Technologies Used
- Node.js
- Express.js
- EJS
- HTML

### Folder Structure

```text
Experiment-2A/
│
├── app.js
├── views/
│   └── index.ejs
└── package.json
```

### Installation

```bash
npm init -y
npm install express ejs
```

### Program

**File 1: app.js**

```javascript
const express = require('express');
const app = express();

// Set EJS as templating engine
app.set('view engine', 'ejs');

// Display dynamic page
app.get('/', (req, res) => {
    res.render('index', {
        name: 'Chaitanya',
        course: 'CSE'
    });
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

**File 2: views/index.ejs**

```html
<!DOCTYPE html>
<html>
<head>
    <title>EJS Example</title>
</head>
<body>
    <h1>Welcome <%= name %></h1>
    <h2>Course: <%= course %></h2>
</body>
</html>
```

### Execution

```bash
node app.js
```

Open the browser:

```text
http://localhost:3000
```

### Output

```text
Welcome Chaitanya

Course: CSE
```

### Explanation

1. `express` is imported to create the server.
2. `app.set('view engine', 'ejs')` configures EJS.
3. `res.render()` renders the EJS page.
4. `<%= %>` displays dynamic values in HTML.
5. `app.listen()` starts the server.

### Result
Thus, the program using the EJS templating engine was successfully executed.

---

## 2(b) Write a program to work with Form Data

### Aim
To write a program to work with form data using ExpressJS.

### Description
Form data is used to collect information from users. ExpressJS uses `express.urlencoded()` middleware to read the data submitted through HTML forms using the POST method.

### Technologies Used
- Node.js
- Express.js
- HTML
- JavaScript

### Folder Structure

```text
Experiment-2B/
│
├── app.js
├── form.html
└── package.json
```

### Installation

```bash
npm init -y
npm install express
```

### Program

**File 1: app.js**

```javascript
const express = require('express');
const app = express();

// Middleware to read form data
app.use(express.urlencoded({ extended: true }));

// Display form
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/form.html');
});

// Handle form submission
app.post('/submit', (req, res) => {
    const name = req.body.name;
    const age = req.body.age;

    res.send(`
        <h2>Form Submitted Successfully</h2>
        Name: ${name}<br>
        Age: ${age}
    `);
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

**File 2: form.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Form</title>
</head>
<body>
    <h2>Student Registration Form</h2>

    <form action="/submit" method="POST">
        Name: <input type="text" name="name"><br><br>

        Age: <input type="number" name="age"><br><br>

        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

### Execution

```bash
node app.js
```

Open the browser:

```text
http://localhost:3000
```

### Output

**Input:**
- Name: Rahul
- Age: 20

**Result:**

```text
Form Submitted Successfully

Name: Rahul
Age: 20
```

### Explanation

1. `express.urlencoded()` reads the submitted form data.
2. `res.sendFile()` displays the HTML form.
3. `app.get()` displays the form.
4. `app.post()` handles form submission.
5. `req.body` retrieves the submitted values.
6. `res.send()` displays the result.

### Result
Thus, the program to work with form data using ExpressJS was successfully executed.

---

## Important Differences

| 2(a) Templating | 2(b) Form Data |
|---|---|
| Uses EJS engine | Uses HTML form |
| `app.set()` | `express.urlencoded()` |
| `res.render()` | `res.sendFile()` |
| `.ejs` file | `.html` file |
| Displays dynamic content | Collects user input |
| Uses `<%= %>` | Uses `req.body` |

## GitHub Commit Message

```text
Added Experiment 2 - ExpressJS Templating and Form Data (2a and 2b)
```
# Experiment 5: ReactJS – JSX and Components

## 5(a) Write a Program for Writing Markup with JSX

### Aim
To write a program for writing markup using JSX in ReactJS.

### Description
JSX stands for JavaScript XML. It allows us to write HTML-like code inside JavaScript. It makes UI development easier, readable and maintainable.

### Technologies Used
- ReactJS
- JavaScript
- JSX
- HTML

### Program: App.js

```jsx
function App() {
    return (
        <div>
            <h1>Welcome to JSX</h1>
            <p>JSX makes writing UI easier!</p>
        </div>
    );
}

export default App;
```

### Execution

```bash
npx create-react-app myapp
cd myapp
npm start
```

Replace the code in `src/App.js` with the above program.

### Output

```text
Welcome to JSX

JSX makes writing UI easier!
```

### Explanation

1. `function App()` creates a functional component.
2. `return()` returns the JSX markup.
3. `<div>` acts as a parent container.
4. `<h1>` displays the heading.
5. `<p>` displays the paragraph.
6. `export default App` exports the component.

### Result
Thus, the program for writing markup using JSX in ReactJS was successfully executed.

---

## 5(b) Write a Program for Creating and Nesting Components (Function and Class)

### Aim
To write a program for creating and nesting function and class components in ReactJS.

### Description
Components are reusable building blocks of a React application.

There are two types of components:

1. **Function Component:** A JavaScript function that returns JSX.
2. **Class Component:** A JavaScript class that extends React.Component and uses the render() method to return JSX.

Component nesting means using one component inside another component.

### Technologies Used
- ReactJS
- JavaScript
- JSX

### Program: App.js

```jsx
import React from 'react';

// Function Component
function Greeting() {
    return <h2>Hello from Function Component</h2>;
}

// Class Component
class Welcome extends React.Component {
    render() {
        return (
            <div>
                <h2>Hello from Class Component</h2>
                <Greeting />
            </div>
        );
    }
}

// Main Component
function App() {
    return (
        <div>
            <h1>React Components Example</h1>
            <Welcome />
        </div>
    );
}

export default App;
```

### Execution

```bash
npx create-react-app myapp
cd myapp
npm start
```

Replace the code in `src/App.js` with the above program.

### Output

```text
React Components Example

Hello from Class Component

Hello from Function Component
```

### Explanation

1. **Greeting Component:** A function component that displays a message.
2. **Welcome Component:** A class component that displays a message and calls the Greeting component.
3. **render():** Used inside the class component to return JSX.
4. **App Component:** The main component that calls the Welcome component.
5. **Component Nesting:** One component is used inside another component.

### Component Nesting Structure

```text
App (Main Component)
    |
    └── Welcome (Class Component)
              |
              └── Greeting (Function Component)
```

### Difference Between Function and Class Components

| Function Component | Class Component |
|---|---|
| Uses JavaScript function | Uses JavaScript class |
| Returns JSX | Uses render() |
| Simple syntax | Comparatively lengthy syntax |
| Supports Hooks | Uses lifecycle methods and state |
| Example: Greeting | Example: Welcome |

### Result
Thus, the program for creating and nesting function and class components in ReactJS was successfully executed.

---

## Important Viva Questions

**1. What is JSX?**

JSX stands for JavaScript XML. It allows writing HTML-like code inside JavaScript.

**2. What is a React component?**

A component is a reusable building block of a React application.

**3. What are the types of components?**

Function components and class components.

**4. What is component nesting?**

Using one component inside another component.

**5. What is render() in React?**

The render() method returns JSX from a class component.

**6. What is the use of export default?**

It allows a component to be imported and used in another file.

## GitHub Commit Message

```text
Added Experiment 5 - JSX and React Components (5a and 5b)
```
# Experiment 6: ReactJS – Props, States, Styles and Display Data

## 6(a) Write a Program to Work with Props and States

### Aim
To write a ReactJS program to understand and work with props and states.

### Description

**Props:**
- Props are used to pass data from one component to another.
- Props are read-only.
- They help create reusable components.

**State:**
- State is data managed inside a component.
- State can be updated.
- It is used to make web pages interactive.

### Technologies Used
- ReactJS
- JavaScript
- JSX

### Program: App.js

```jsx
import React, { useState } from "react";

function App() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2 style={{ color: "green" }}>
                Hello, Students!
            </h2>

            <p>You clicked {count} times</p>

            <button onClick={() => setCount(count + 1)}>
                Click Me
            </button>
        </div>
    );
}

export default App;
```

### Execution

```bash
npm start
```

### Output

```text
Hello, Students!

You clicked 0 times

[Click Me]
```

After clicking the button, the count increases:

```text
You clicked 1 times
```

### Explanation

1. `useState(0)` initializes the count value to 0.
2. `count` stores the current state value.
3. `setCount()` updates the state.
4. `onClick` handles the button click event.
5. `count + 1` increases the count whenever the button is clicked.
6. React automatically updates the screen when the state changes.

### Important Concepts

| Concept | Description |
|---|---|
| Props | Pass data between components |
| State | Stores component data |
| useState() | Hook used to manage state |
| setCount() | Updates the state value |
| onClick | Handles button click events |

### Result
Thus, the ReactJS program to work with states was successfully executed.

---

## 6(b) Write a Program to Add Styles (CSS & Sass Styling) and Display Data

### Aim
To write a ReactJS program to apply styles and display data.

### Description

Styling is used to change the appearance of elements in ReactJS.

There are different types of styling:

1. **Inline Styling:** CSS is written directly inside JSX elements.
2. **External CSS:** CSS is written in a separate `.css` file and applied using `className`.

Styling helps make web pages attractive and improves the user interface.

### Technologies Used
- ReactJS
- JavaScript
- JSX
- CSS

### Program: App.js

```jsx
import React from "react";

function App() {
    return (
        <div style={{ textAlign: "center" }}>
            <h1 style={{ color: "blue" }}>
                Welcome to ReactJS
            </h1>

            <p style={{
                color: "green",
                fontSize: "18px",
                fontWeight: "bold"
            }}>
                Styling Example
            </p>

            <h2>Student Details</h2>

            <p>Name: Rahul</p>
            <p>Course: CSE</p>
        </div>
    );
}

export default App;
```

### Execution

```bash
npm start
```

### Output

```text
Welcome to ReactJS

Styling Example

Student Details

Name: Rahul
Course: CSE
```

### Explanation

1. `function App()` creates a functional component.
2. `return()` returns JSX elements.
3. `style={{ }}` is used to apply inline CSS.
4. `color` changes the text color.
5. `fontSize` changes the font size.
6. `fontWeight` makes the text bold.
7. Student details are displayed using JSX elements.

### Important Concepts

| Concept | Description |
|---|---|
| Inline CSS | Styling directly inside JSX |
| External CSS | Styling using a separate CSS file |
| style | Applies inline styles |
| className | Assigns CSS classes |
| fontSize | Changes text size |
| color | Changes text color |

### Result
Thus, the ReactJS program to apply styles and display data was successfully executed.

---

## Important Viva Questions

**1. What are Props in React?**

Props are used to pass data from one component to another. They are read-only.

**2. What is State in React?**

State is an object or value used to store and manage data inside a component.

**3. What is useState()?**

`useState()` is a React Hook used to create and update state variables.

**4. What is Inline CSS?**

Inline CSS is used to apply styles directly inside JSX elements.

**5. What is External CSS?**

External CSS is written in a separate `.css` file and imported into the React component.

**6. What is the difference between Props and State?**

| Props | State |
|---|---|
| Passed from parent | Managed inside component |
| Read-only | Can be updated |
| Used to pass data | Used to manage data |

## GitHub Commit Message

```text
Added Experiment 6 - Props, States and Styling (6a and 6b)
```
