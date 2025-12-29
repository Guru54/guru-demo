# Question 3: Middleware kya hai Express.js mein?

## Answer

Middleware functions woh functions hain jo request-response cycle mein access karte hain `req`, `res` objects ko, aur `next` function ko.

### Middleware Flow:

```
Request → Middleware 1 → Middleware 2 → Route Handler → Response
              ↓              ↓
          next()         next()
```

### Basic Middleware:

```javascript
const express = require('express');
const app = express();

// Simple logging middleware
app.use((req, res, next) => {
    console.log(`${new Date().toISOString()} - ${req.method} ${req.path}`);
    next(); // Call next middleware
});

// Route handler
app.get('/', (req, res) => {
    res.send('Hello World');
});
```

### Types of Middleware:

```javascript
// 1. Application-level middleware
app.use(express.json());

// 2. Router-level middleware
const router = express.Router();
router.use(authMiddleware);

// 3. Error-handling middleware
app.use((err, req, res, next) => {
    res.status(500).json({ error: err.message });
});

// 4. Built-in middleware
app.use(express.json());          // Parse JSON
app.use(express.urlencoded());    // Parse form data
app.use(express.static('public')); // Serve static files

// 5. Third-party middleware
const cors = require('cors');
const helmet = require('helmet');
app.use(cors());
app.use(helmet());
```

### Custom Middleware:

```javascript
// Logging middleware
const logger = (req, res, next) => {
    console.log(`[${new Date().toISOString()}] ${req.method} ${req.url}`);
    next();
};

// Auth middleware
const authenticate = (req, res, next) => {
    const token = req.headers.authorization;
    if (!token) {
        return res.status(401).json({ error: 'No token provided' });
    }
    // Verify token...
    req.user = { id: 1, name: 'John' };
    next();
};

// Request timing middleware
const timer = (req, res, next) => {
    req.startTime = Date.now();
    res.on('finish', () => {
        const duration = Date.now() - req.startTime;
        console.log(`Request took ${duration}ms`);
    });
    next();
};

// Usage
app.use(logger);
app.use(timer);
app.get('/protected', authenticate, (req, res) => {
    res.json({ user: req.user });
});
```

### Middleware Order Matters:

```javascript
// ❌ Wrong order - body won't be parsed
app.post('/data', (req, res) => {
    console.log(req.body); // undefined!
});
app.use(express.json());

// ✅ Correct order
app.use(express.json());
app.post('/data', (req, res) => {
    console.log(req.body); // Works!
});
```

### Conditional Middleware:

```javascript
// Apply middleware to specific routes
app.use('/api', authenticate);
app.use('/admin', [authenticate, adminOnly]);

// Conditional execution
const conditionalMiddleware = (req, res, next) => {
    if (req.path.startsWith('/public')) {
        return next(); // Skip for public routes
    }
    authenticate(req, res, next);
};
```

### Best Practices:
- ✅ Always call `next()` or send response
- ✅ Order middleware correctly
- ✅ Use specific paths when possible
- ✅ Keep middleware focused (single responsibility)
- ❌ Don't modify request after response sent

> 💡 **Tip**: Middleware chain debug karne ke liye `express-debug` package use karo!

---

**[← Previous](./02-creating-app.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./04-routing-basics.md)**
