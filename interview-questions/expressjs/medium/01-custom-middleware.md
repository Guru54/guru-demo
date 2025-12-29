# Question 1: Custom Middleware Patterns Express mein explain karo.

## Answer

Custom middleware create karke reusable functionality add kar sakte ho. Advanced patterns se maintainable code likha ja sakta hai.

### Basic Custom Middleware:

```javascript
// Simple logging middleware
const logger = (req, res, next) => {
    const start = Date.now();
    
    res.on('finish', () => {
        const duration = Date.now() - start;
        console.log(`${req.method} ${req.path} ${res.statusCode} - ${duration}ms`);
    });
    
    next();
};

app.use(logger);
```

### Configurable Middleware:

```javascript
// Factory pattern - returns middleware
const rateLimit = (options = {}) => {
    const { windowMs = 60000, max = 100 } = options;
    const requests = new Map();
    
    return (req, res, next) => {
        const ip = req.ip;
        const now = Date.now();
        
        // Clean old entries
        const userRequests = requests.get(ip) || [];
        const validRequests = userRequests.filter(time => now - time < windowMs);
        
        if (validRequests.length >= max) {
            return res.status(429).json({ error: 'Too many requests' });
        }
        
        validRequests.push(now);
        requests.set(ip, validRequests);
        
        next();
    };
};

// Usage with options
app.use(rateLimit({ windowMs: 60000, max: 50 }));
app.use('/api', rateLimit({ windowMs: 60000, max: 100 }));
```

### Async Middleware:

```javascript
// Async wrapper
const asyncHandler = (fn) => (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
};

// Async middleware
const loadUser = asyncHandler(async (req, res, next) => {
    const token = req.headers.authorization?.split(' ')[1];
    if (token) {
        req.user = await verifyToken(token);
    }
    next();
});

app.use(loadUser);
```

### Conditional Middleware:

```javascript
// Only run for certain paths
const conditionalMiddleware = (condition, middleware) => {
    return (req, res, next) => {
        if (condition(req)) {
            return middleware(req, res, next);
        }
        next();
    };
};

// Usage
const isApiRoute = (req) => req.path.startsWith('/api');
app.use(conditionalMiddleware(isApiRoute, apiKeyAuth));

// Skip for specific routes
const unless = (paths, middleware) => {
    return (req, res, next) => {
        if (paths.includes(req.path)) {
            return next();
        }
        middleware(req, res, next);
    };
};

app.use(unless(['/login', '/register'], authenticate));
```

### Composing Middleware:

```javascript
// Compose multiple middleware
const compose = (...middlewares) => {
    return (req, res, next) => {
        const dispatch = (i) => {
            const fn = middlewares[i];
            if (!fn) return next();
            
            try {
                fn(req, res, () => dispatch(i + 1));
            } catch (err) {
                next(err);
            }
        };
        dispatch(0);
    };
};

// Usage
const securityMiddleware = compose(
    helmet(),
    cors(),
    rateLimit({ max: 100 })
);

app.use(securityMiddleware);
```

### Request Enrichment:

```javascript
// Add custom properties to request
const enrichRequest = (req, res, next) => {
    req.requestId = uuidv4();
    req.startTime = Date.now();
    req.getElapsedTime = () => Date.now() - req.startTime;
    
    next();
};

// Add custom methods to response
const enrichResponse = (req, res, next) => {
    res.success = (data, status = 200) => {
        res.status(status).json({ success: true, data });
    };
    
    res.error = (message, status = 500) => {
        res.status(status).json({ success: false, error: message });
    };
    
    next();
};

app.use(enrichRequest);
app.use(enrichResponse);

// Usage in routes
app.get('/users', (req, res) => {
    console.log('Request ID:', req.requestId);
    res.success({ users: [] });
});
```

### Best Practices:
- ✅ Use factory pattern for configurable middleware
- ✅ Handle async errors properly
- ✅ Keep middleware focused (single purpose)
- ✅ Use composition for complex setups
- ❌ Don't forget to call next()
- ❌ Don't modify req/res after response sent

> 💡 **Tip**: Middleware library banao commonly used patterns ke liye!

---

**[← Back to Medium Questions](./README.md)** | **[Next →](./02-jwt-authentication.md)**
