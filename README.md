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
