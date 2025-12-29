# Question 15: Error handling Node.js mein kaise karte hain?

## Answer

Error handling Node.js mein bahut important hai. Different scenarios ke liye different approaches use hote hain.

### 1. Try-Catch (Synchronous):

```javascript
// Synchronous error handling
try {
    const data = JSON.parse('invalid json');
} catch (err) {
    console.error('Parse error:', err.message);
}

// Works for sync code only
try {
    const fs = require('fs');
    const data = fs.readFileSync('nonexistent.txt');
} catch (err) {
    console.error('File error:', err.code); // ENOENT
}
```

### 2. Callbacks (Error-First Pattern):

```javascript
const fs = require('fs');

// Error-first callback pattern
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        // Handle specific errors
        if (err.code === 'ENOENT') {
            console.error('File not found');
        } else {
            console.error('Unknown error:', err);
        }
        return;
    }
    console.log('Data:', data);
});
```

### 3. Promises (.catch()):

```javascript
const fs = require('fs').promises;

// Promise chain error handling
fs.readFile('file.txt', 'utf8')
    .then(data => {
        console.log('Data:', data);
    })
    .catch(err => {
        console.error('Error:', err.message);
    });
```

### 4. Async/Await (Try-Catch):

```javascript
async function readFiles() {
    try {
        const data1 = await fs.promises.readFile('file1.txt', 'utf8');
        const data2 = await fs.promises.readFile('file2.txt', 'utf8');
        return { data1, data2 };
    } catch (err) {
        console.error('Error reading files:', err.message);
        throw err; // Re-throw if needed
    }
}

// Call with error handling
readFiles()
    .then(data => console.log(data))
    .catch(err => console.error('Failed:', err));
```

### 5. Global Error Handlers:

```javascript
// Uncaught exceptions
process.on('uncaughtException', (err) => {
    console.error('Uncaught Exception:', err);
    // Cleanup and exit
    process.exit(1);
});

// Unhandled promise rejections
process.on('unhandledRejection', (reason, promise) => {
    console.error('Unhandled Rejection at:', promise, 'reason:', reason);
});
```

### 6. Custom Error Classes:

```javascript
class ValidationError extends Error {
    constructor(message) {
        super(message);
        this.name = 'ValidationError';
        this.statusCode = 400;
    }
}

class NotFoundError extends Error {
    constructor(resource) {
        super(`${resource} not found`);
        this.name = 'NotFoundError';
        this.statusCode = 404;
    }
}

// Usage
function validateUser(user) {
    if (!user.email) {
        throw new ValidationError('Email is required');
    }
}
```

### Best Practices:
- ✅ Always handle errors
- ✅ Use specific error types
- ✅ Log errors properly
- ✅ Return meaningful error messages
- ❌ Silent failures avoid karo
- ❌ Production mein stack traces expose mat karo

> 💡 **Tip**: Custom error classes banakar error handling structured rakho!

---

**[← Previous](./14-path-module.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./16-environment-variables.md)**
