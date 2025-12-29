# Question 4: Express.js mein Routing basics explain karo.

## Answer

Routing define karta hai ki application different endpoints (URLs) aur HTTP methods par kaise respond kare.

### Basic Routing:

```javascript
const express = require('express');
const app = express();

// HTTP Methods
app.get('/', (req, res) => {
    res.send('GET request');
});

app.post('/users', (req, res) => {
    res.send('POST request');
});

app.put('/users/:id', (req, res) => {
    res.send('PUT request');
});

app.delete('/users/:id', (req, res) => {
    res.send('DELETE request');
});

app.patch('/users/:id', (req, res) => {
    res.send('PATCH request');
});
```

### Route Methods:

| Method | Use Case |
|--------|----------|
| GET | Retrieve data |
| POST | Create new resource |
| PUT | Replace resource |
| PATCH | Partial update |
| DELETE | Remove resource |

### Route Paths:

```javascript
// String paths
app.get('/about', handler);
app.get('/users/profile', handler);

// String patterns
app.get('/ab?cd', handler);     // acd or abcd
app.get('/ab+cd', handler);     // abcd, abbcd, abbbcd, etc.
app.get('/ab*cd', handler);     // ab<anything>cd
app.get('/ab(cd)?e', handler);  // abe or abcde

// Regular expressions
app.get(/.*fly$/, handler);     // butterfly, dragonfly, etc.
```

### Route Parameters:

```javascript
// Single parameter
app.get('/users/:id', (req, res) => {
    console.log(req.params.id); // '123'
    res.send(`User ${req.params.id}`);
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
    console.log(req.params);
    // { userId: '123', postId: '456' }
});

// Optional parameters (using ?)
app.get('/posts/:year/:month?', (req, res) => {
    // month is optional
    res.json(req.params);
});
```

### Route Handlers:

```javascript
// Single handler
app.get('/single', (req, res) => {
    res.send('Single handler');
});

// Multiple handlers
app.get('/multiple', 
    (req, res, next) => {
        console.log('Handler 1');
        next();
    },
    (req, res) => {
        res.send('Handler 2');
    }
);

// Array of handlers
const handlers = [
    (req, res, next) => { console.log('A'); next(); },
    (req, res, next) => { console.log('B'); next(); },
    (req, res) => { res.send('Done'); }
];
app.get('/array', handlers);
```

### app.route() - Chained Routes:

```javascript
app.route('/books')
    .get((req, res) => {
        res.send('Get all books');
    })
    .post((req, res) => {
        res.send('Add a book');
    })
    .put((req, res) => {
        res.send('Update all books');
    });
```

### app.all() - All Methods:

```javascript
// Runs for all HTTP methods
app.all('/secret', (req, res, next) => {
    console.log('Accessing secret section...');
    next();
});
```

### Best Practices:
- ✅ Use RESTful conventions
- ✅ Group related routes
- ✅ Use route parameters for dynamic segments
- ✅ Use Router for modular routes
- ❌ Avoid deeply nested routes

> 💡 **Tip**: Express Router use karo routes organize karne ke liye!

---

**[← Previous](./03-middleware-basics.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./05-route-parameters.md)**
