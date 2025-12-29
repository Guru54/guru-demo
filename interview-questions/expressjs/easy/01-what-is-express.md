# Question 1: Express.js kya hai? Explain karo.

## Answer

Express.js ek **minimal and flexible Node.js web application framework** hai jo web applications aur APIs banane ke liye use hota hai.

### Key Features:
- **Minimal**: Lightweight, unopinionated
- **Fast**: High performance
- **Flexible**: Extensive middleware ecosystem
- **Robust**: Battle-tested in production

### Basic Example:

```javascript
const express = require('express');
const app = express();

// Route handler
app.get('/', (req, res) => {
    res.send('Hello World!');
});

// Start server
app.listen(3000, () => {
    console.log('Server running on http://localhost:3000');
});
```

### Why Express.js?

| Feature | Description |
|---------|-------------|
| Middleware | Request/response processing pipeline |
| Routing | URL-based request handling |
| Template Engines | Dynamic HTML generation |
| Error Handling | Centralized error management |
| Static Files | Easy file serving |

### Express vs Plain Node.js:

```javascript
// Plain Node.js
const http = require('http');
const server = http.createServer((req, res) => {
    if (req.url === '/' && req.method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'text/plain' });
        res.end('Hello World');
    }
});

// Express.js - Much cleaner!
const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hello World'));
```

### Real-world Use Cases:
- REST APIs
- Web applications
- Microservices
- Backend for SPAs
- Proxy servers

### Best Practices:
- ✅ Use middleware for common tasks
- ✅ Organize routes in separate files
- ✅ Use environment variables
- ❌ Don't put business logic in routes

> 💡 **Tip**: Express.js sikhne ke baad NestJS explore karo for enterprise applications!

---

**[← Back to Easy Questions](./README.md)** | **[Next Question →](./02-creating-app.md)**
