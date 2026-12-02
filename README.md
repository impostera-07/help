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
