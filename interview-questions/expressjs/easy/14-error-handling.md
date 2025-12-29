# Question 14: Error Handling basics Express mein explain karo.

## Answer

Express mein errors ko properly handle karna important hai user experience aur debugging ke liye.

### Basic Error Handling:

```javascript
app.get('/users/:id', (req, res, next) => {
    const user = users.find(u => u.id === req.params.id);
    
    if (!user) {
        // Create error and pass to error handler
        const error = new Error('User not found');
        error.status = 404;
        return next(error);
    }
    
    res.json(user);
});
```

### Error Handling Middleware:

```javascript
// Error handler - has 4 parameters!
app.use((err, req, res, next) => {
    console.error(err.stack);
    
    res.status(err.status || 500).json({
        error: {
            message: err.message,
            status: err.status || 500
        }
    });
});
```

### Async Error Handling:

```javascript
// ❌ Without try-catch - errors not caught
app.get('/users/:id', async (req, res) => {
    const user = await User.findById(req.params.id); // If throws, crashes!
    res.json(user);
});

// ✅ With try-catch
app.get('/users/:id', async (req, res, next) => {
    try {
        const user = await User.findById(req.params.id);
        if (!user) {
            const error = new Error('User not found');
            error.status = 404;
            throw error;
        }
        res.json(user);
    } catch (err) {
        next(err);
    }
});

// ✅ Better - Async wrapper
const asyncHandler = (fn) => (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
};

app.get('/users/:id', asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) {
        const error = new Error('User not found');
        error.status = 404;
        throw error;
    }
    res.json(user);
}));
```

### Custom Error Class:

```javascript
class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
        this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
        this.isOperational = true;
        
        Error.captureStackTrace(this, this.constructor);
    }
}

// Usage
app.get('/users/:id', asyncHandler(async (req, res) => {
    const user = await User.findById(req.params.id);
    if (!user) {
        throw new AppError('User not found', 404);
    }
    res.json(user);
}));
```

### Complete Error Handler:

```javascript
// Development error handler
const devErrorHandler = (err, req, res, next) => {
    res.status(err.statusCode || 500).json({
        status: err.status,
        error: err,
        message: err.message,
        stack: err.stack
    });
};

// Production error handler
const prodErrorHandler = (err, req, res, next) => {
    if (err.isOperational) {
        res.status(err.statusCode).json({
            status: err.status,
            message: err.message
        });
    } else {
        console.error('ERROR:', err);
        res.status(500).json({
            status: 'error',
            message: 'Something went wrong'
        });
    }
};

// Use based on environment
app.use((err, req, res, next) => {
    err.statusCode = err.statusCode || 500;
    err.status = err.status || 'error';
    
    if (process.env.NODE_ENV === 'development') {
        devErrorHandler(err, req, res, next);
    } else {
        prodErrorHandler(err, req, res, next);
    }
});
```

### 404 Handler:

```javascript
// After all routes
app.use((req, res, next) => {
    const error = new AppError(`Cannot find ${req.originalUrl}`, 404);
    next(error);
});

// Error handler
app.use(errorHandler);
```

### Best Practices:
- ✅ Use centralized error handling
- ✅ Create custom error classes
- ✅ Use async wrapper for async routes
- ✅ Log errors properly
- ✅ Hide stack traces in production
- ❌ Don't expose sensitive info in errors

> 💡 **Tip**: express-async-errors package use karo automatic async error handling ke liye!

---

**[← Previous](./13-express-router.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./15-environment-variables.md)**
