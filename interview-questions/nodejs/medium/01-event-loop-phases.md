# Question 1: Event Loop ke phases detail mein explain karo.

## Answer

Event Loop Node.js ka core mechanism hai. Isko samajhna Node.js ke behavior ko samajhne ke liye essential hai.

### Event Loop Phases:

```
   ┌───────────────────────────┐
┌─>│         timers            │ ← setTimeout, setInterval callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │ ← Deferred I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │ ← Internal use only
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────┴─────────────┐      │   incoming:   │
│  │           poll            │<─────┤  connections, │
│  └─────────────┬─────────────┘      │   data, etc.  │
│  ┌─────────────┴─────────────┐      └───────────────┘
│  │           check           │ ← setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks      │ ← socket.on('close')
   └───────────────────────────┘
```

### Phase 1: Timers

```javascript
// setTimeout aur setInterval callbacks execute hote hain
setTimeout(() => {
    console.log('Timer callback');
}, 100);

setInterval(() => {
    console.log('Interval callback');
}, 1000);
```

### Phase 2: Pending Callbacks

```javascript
// Deferred I/O callbacks (previous iteration se)
// TCP errors, some system operations
```

### Phase 3: Poll

```javascript
// Most I/O callbacks execute hote hain
const fs = require('fs');

fs.readFile('file.txt', (err, data) => {
    console.log('File read callback - Poll phase');
});

// Network callbacks
server.on('connection', (socket) => {
    console.log('Connection callback - Poll phase');
});
```

### Phase 4: Check

```javascript
// setImmediate callbacks
setImmediate(() => {
    console.log('Immediate callback - Check phase');
});
```

### Phase 5: Close Callbacks

```javascript
// Close events
socket.on('close', () => {
    console.log('Socket closed');
});
```

### Microtask Queues (Between Phases):

```javascript
// process.nextTick - Highest priority
process.nextTick(() => {
    console.log('1: nextTick');
});

// Promises - After nextTick
Promise.resolve().then(() => {
    console.log('2: Promise');
});

setTimeout(() => {
    console.log('3: setTimeout');
}, 0);

setImmediate(() => {
    console.log('4: setImmediate');
});

// Output Order:
// 1: nextTick
// 2: Promise
// 3: setTimeout (or 4)
// 4: setImmediate (or 3)
```

### setTimeout vs setImmediate:

```javascript
// Inside I/O callback - setImmediate first
const fs = require('fs');

fs.readFile('file.txt', () => {
    setTimeout(() => console.log('timeout'), 0);
    setImmediate(() => console.log('immediate'));
});
// Output:
// immediate
// timeout

// Outside I/O - Order not guaranteed
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
// Could be either order
```

### Best Practices:
- ✅ Heavy computation avoid karo main thread pe
- ✅ `setImmediate` use karo I/O callbacks mein
- ✅ `process.nextTick` sparingly use karo
- ❌ Event loop block mat karo

> 💡 **Tip**: Event loop visualizer tools use karo better understanding ke liye!

---

**[← Back to Medium Questions](./README.md)** | **[Next →](./02-promises-vs-callbacks.md)**
