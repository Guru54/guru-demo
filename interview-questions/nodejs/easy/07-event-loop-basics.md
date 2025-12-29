# Question 7: Event Loop kya hai? Simple words mein samjhao.

## Answer

Event Loop Node.js ka heart hai. Yeh woh mechanism hai jo Node.js ko single-threaded hote hue bhi multiple operations handle karne ki capability deta hai.

### Simple Explanation:
Imagine karo ek restaurant mein ek hi waiter hai (single thread). Woh order leta hai, kitchen ko deta hai, aur next customer ka order lene chala jaata hai. Jab khana ready ho jaata hai, woh serve karta hai. Yeh hai Event Loop!

### Event Loop Phases:

```
   ┌───────────────────────────┐
┌─>│         Timers            │  setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     Pending Callbacks     │  I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       Idle, Prepare       │  Internal use
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           Poll            │  Retrieve new I/O events
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │          Check            │  setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤     Close Callbacks       │  socket.on('close')
   └───────────────────────────┘
```

### Code Example:

```javascript
console.log('1: Start');

setTimeout(() => {
    console.log('2: Timeout callback');
}, 0);

setImmediate(() => {
    console.log('3: Immediate callback');
});

Promise.resolve().then(() => {
    console.log('4: Promise callback');
});

process.nextTick(() => {
    console.log('5: NextTick callback');
});

console.log('6: End');

// Output:
// 1: Start
// 6: End
// 5: NextTick callback
// 4: Promise callback
// 2: Timeout callback (or 3)
// 3: Immediate callback (or 2)
```

### Priority Order:
1. **Synchronous code** - Sabse pehle
2. **process.nextTick()** - Microtask queue
3. **Promises** - Microtask queue
4. **setTimeout/setInterval** - Timer phase
5. **setImmediate** - Check phase
6. **I/O callbacks** - Poll phase

### Real-world Analogy:

```
Event Loop = Restaurant Manager
Call Stack = Kitchen Counter
Callback Queue = Waiting Orders
Web APIs = Kitchen Staff
```

> 💡 **Tip**: Event Loop samajhna = Node.js samajhna. Isko deeply understand karo!

---

**[← Previous](./06-require-vs-import.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./08-buffer-basics.md)**
