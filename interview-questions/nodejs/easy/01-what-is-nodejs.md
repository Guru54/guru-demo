# Question 1: Node.js kya hai? Isko explain karo.

## Answer

Node.js ek **open-source, cross-platform JavaScript runtime environment** hai jo Chrome ke V8 JavaScript engine par built hai. Yeh JavaScript ko browser ke bahar bhi run karne ki capability deta hai.

### Key Points:
- **Server-side JavaScript**: Browser ke bahar JavaScript execute karna possible
- **Event-driven**: Events par based architecture
- **Non-blocking I/O**: Asynchronous operations support karta hai
- **Single-threaded**: Ek hi thread use karta hai with event loop

### Code Example:

```javascript
// Simple Node.js Server Example
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello World from Node.js!');
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

### Real-world Use Cases:
- REST APIs banana
- Real-time applications (Chat apps, Gaming)
- Microservices architecture
- Command-line tools

### Best Practices:
- Always use latest LTS version
- Proper error handling implement karo
- Environment variables use karo sensitive data ke liye

> 💡 **Tip**: Node.js ka main advantage yeh hai ki frontend aur backend dono mein same language (JavaScript) use kar sakte ho!

---

**[← Back to Easy Questions](./README.md)** | **[Next Question →](./02-what-is-npm.md)**
