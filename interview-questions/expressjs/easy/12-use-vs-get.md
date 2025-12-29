# Question 12: app.use() vs app.get() mein kya difference hai?

## Answer

`app.use()` aur `app.get()` dono routing ke liye use hote hain lekin unka behavior different hai.

### app.use() - Middleware Registration:

```javascript
// Matches ALL HTTP methods
// Matches path prefix (not exact)

// Runs for all requests
app.use((req, res, next) => {
    console.log('Middleware for all requests');
    next();
});

// Runs for /api and all sub-paths
app.use('/api', (req, res, next) => {
    console.log('API middleware');
    next();
});

// /api → matches
// /api/users → matches
// /api/users/123 → matches
```

### app.get() - Route Handler:

```javascript
// Only GET method
// Exact path match

app.get('/users', (req, res) => {
    res.json({ users: [] });
});

// /users → matches
// /users/ → matches (trailing slash ignored)
// /users/123 → does NOT match
```

### Key Differences:

| Feature | app.use() | app.get() |
|---------|-----------|-----------|
| HTTP Methods | All | Only GET |
| Path Matching | Prefix | Exact |
| next() | Usually called | Often final |
| Purpose | Middleware | Route handler |

### Path Matching Examples:

```javascript
// app.use() - Prefix matching
app.use('/api', handler);
// Matches: /api, /api/, /api/users, /api/users/1

// app.get() - Exact matching
app.get('/api', handler);
// Matches: /api, /api/
// Does NOT match: /api/users, /api/users/1
```

### Combining Both:

```javascript
const express = require('express');
const app = express();

// Middleware for all routes
app.use(express.json());
app.use(logger);

// Middleware for specific path prefix
app.use('/api', authenticate);

// Route handlers
app.get('/api/users', getAllUsers);
app.get('/api/users/:id', getUser);
app.post('/api/users', createUser);

// Mount router
const userRouter = require('./routes/users');
app.use('/api/users', userRouter);
```

### Method-specific Middleware:

```javascript
// All methods with use
app.use('/resource', (req, res, next) => {
    console.log(`${req.method} /resource`);
    next();
});

// Only specific method
app.get('/resource', handleGet);
app.post('/resource', handlePost);
app.put('/resource', handlePut);
app.delete('/resource', handleDelete);

// All methods with all()
app.all('/resource', (req, res, next) => {
    console.log('All methods - exact path');
    next();
});
```

### Router Mounting:

```javascript
// users.js
const router = express.Router();

router.get('/', getAllUsers);      // GET /api/users
router.get('/:id', getUser);       // GET /api/users/:id
router.post('/', createUser);      // POST /api/users

module.exports = router;

// app.js
const userRouter = require('./routes/users');
app.use('/api/users', userRouter);  // Mount at prefix
```

### Common Patterns:

```javascript
// Error handling middleware (4 params)
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: err.message });
});

// 404 handler (after all routes)
app.use((req, res) => {
    res.status(404).json({ error: 'Not Found' });
});
```

### Best Practices:
- ✅ `app.use()` for middleware and routers
- ✅ `app.get/post/etc` for specific routes
- ✅ Keep middleware order correct
- ✅ 404 handler at the end
- ❌ Don't forget next() in middleware

> 💡 **Tip**: `app.all()` use karo jab all methods handle karne ho exact path par!

---

**[← Previous](./11-form-data.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./13-express-router.md)**
