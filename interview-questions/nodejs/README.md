# 🟢 Node.js Interview Questions

> **Complete Node.js Interview Preparation Guide** | Beginner se Advanced tak!

Node.js ek powerful JavaScript runtime hai jo Chrome's V8 JavaScript engine par built hai. Yeh guide aapko Node.js interviews ke liye thoroughly prepare karega.

---

## 📚 Quick Navigation

| Difficulty | Questions | Topics Covered |
|------------|-----------|----------------|
| [🟢 Easy](./easy/) | 17 Questions | Basics, Fundamentals, Core Concepts |
| [🟡 Medium](./medium/) | 18 Questions | Practical Scenarios, Intermediate Concepts |
| [🔴 Hard](./hard/) | 17 Questions | Advanced Concepts, Optimization, Architecture |

---

## 🎯 Topics Covered

### Core Concepts
- Event Loop and Event-Driven Architecture
- Asynchronous Programming (Callbacks, Promises, Async/Await)
- Non-blocking I/O
- Single-threaded Nature

### Modules and Package Management
- CommonJS vs ES Modules
- NPM (Node Package Manager)
- Package.json Configuration
- Module Caching

### Streams and Buffers
- Readable and Writable Streams
- Transform Streams
- Buffer Operations
- Stream Piping

### File System Operations
- Reading and Writing Files
- Directory Operations
- File Watching
- Path Module

### Process Management
- Process Object
- Child Processes
- Clustering
- Worker Threads

### Performance and Optimization
- Memory Management
- Garbage Collection
- Performance Monitoring
- Profiling

### Security
- Security Best Practices
- Input Validation
- Environment Variables
- Common Vulnerabilities

### Error Handling
- Error Types
- Try-Catch Patterns
- Async Error Handling
- Custom Errors

---

## 💡 Key Concepts to Remember

### 1. Event Loop
```
   ┌───────────────────────────┐
┌─>│           timers          │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │
   └───────────────────────────┘
```

### 2. Async Patterns Evolution
```javascript
// Callbacks (Old Way)
fs.readFile('file.txt', (err, data) => {
    if (err) throw err;
    console.log(data);
});

// Promises (Better)
fs.promises.readFile('file.txt')
    .then(data => console.log(data))
    .catch(err => console.error(err));

// Async/Await (Best)
async function readFile() {
    try {
        const data = await fs.promises.readFile('file.txt');
        console.log(data);
    } catch (err) {
        console.error(err);
    }
}
```

---

## 🔗 Official Resources

- [Node.js Official Documentation](https://nodejs.org/docs/)
- [Node.js Guides](https://nodejs.org/en/docs/guides/)
- [Node.js API Reference](https://nodejs.org/api/)

---

**[← Back to Main](../README.md)**
