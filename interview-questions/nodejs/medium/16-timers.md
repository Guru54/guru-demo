# Question 16: Timers in Node.js - setTimeout, setInterval, setImmediate, process.nextTick explain karo.

## Answer

Node.js mein different types ke timers hain jo different purposes serve karte hain aur event loop ke different phases mein execute hote hain.

### setTimeout:

```javascript
// Execute once after delay
const timeoutId = setTimeout(() => {
    console.log('Executed after 1 second');
}, 1000);

// With arguments
setTimeout((a, b) => {
    console.log(a + b); // 30
}, 1000, 10, 20);

// Cancel timeout
clearTimeout(timeoutId);

// Promise wrapper
function delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function example() {
    console.log('Start');
    await delay(1000);
    console.log('After 1 second');
}
```

### setInterval:

```javascript
// Execute repeatedly
let count = 0;
const intervalId = setInterval(() => {
    count++;
    console.log(`Count: ${count}`);
    
    if (count >= 5) {
        clearInterval(intervalId);
    }
}, 1000);

// Self-correcting interval
function accurateInterval(callback, interval) {
    let expected = Date.now() + interval;
    
    function step() {
        const drift = Date.now() - expected;
        callback();
        expected += interval;
        setTimeout(step, Math.max(0, interval - drift));
    }
    
    setTimeout(step, interval);
}
```

### setImmediate:

```javascript
// Execute after I/O callbacks (Check phase)
setImmediate(() => {
    console.log('setImmediate callback');
});

console.log('Synchronous code');

// Output:
// Synchronous code
// setImmediate callback

// setImmediate vs setTimeout(0)
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
// Order not guaranteed outside I/O!

// Inside I/O callback - setImmediate first
const fs = require('fs');
fs.readFile('file.txt', () => {
    setTimeout(() => console.log('timeout'), 0);
    setImmediate(() => console.log('immediate'));
});
// Output: immediate, timeout (guaranteed)
```

### process.nextTick:

```javascript
// Execute before any I/O (microtask queue)
process.nextTick(() => {
    console.log('nextTick callback');
});

console.log('Synchronous code');

// Output:
// Synchronous code
// nextTick callback

// Priority order
process.nextTick(() => console.log('1: nextTick'));
Promise.resolve().then(() => console.log('2: Promise'));
setImmediate(() => console.log('3: setImmediate'));
setTimeout(() => console.log('4: setTimeout'), 0);

// Output: 1, 2, 4/3 (setTimeout and setImmediate order varies)
```

### Execution Order:

```javascript
console.log('1: Start');

setTimeout(() => console.log('2: setTimeout'), 0);

setImmediate(() => console.log('3: setImmediate'));

Promise.resolve().then(() => console.log('4: Promise'));

process.nextTick(() => console.log('5: nextTick'));

console.log('6: End');

// Output:
// 1: Start
// 6: End
// 5: nextTick
// 4: Promise
// 2: setTimeout (or 3)
// 3: setImmediate (or 2)
```

### Recursive Scheduling:

```javascript
// ❌ Can starve I/O
function recursiveNextTick() {
    process.nextTick(recursiveNextTick);
}
// Don't do this!

// ✅ Use setImmediate for recursive operations
function recursiveImmediate() {
    setImmediate(() => {
        // Do work
        recursiveImmediate();
    });
}

// ✅ Or use setTimeout
function recursiveTimeout() {
    setTimeout(() => {
        // Do work
        recursiveTimeout();
    }, 0);
}
```

### Timer Utilities:

```javascript
const { setTimeout: setTimeoutPromise } = require('timers/promises');

// Promise-based setTimeout
async function example() {
    console.log('Start');
    await setTimeoutPromise(1000);
    console.log('After 1 second');
}

// With AbortController
const controller = new AbortController();
const signal = controller.signal;

setTimeoutPromise(5000, 'result', { signal })
    .then(console.log)
    .catch(err => {
        if (err.name === 'AbortError') {
            console.log('Timeout was cancelled');
        }
    });

// Cancel after 1 second
setTimeout(() => controller.abort(), 1000);
```

### Best Practices:
- ✅ `setImmediate` use karo recursive operations ke liye
- ✅ `process.nextTick` sparingly use karo
- ✅ Always clear timers when not needed
- ✅ Promise wrappers use karo async/await ke saath
- ❌ Recursive `nextTick` avoid karo

> 💡 **Tip**: `ref()` aur `unref()` methods use karke timer ko process exit pe impact control kar sakte ho!

---

**[← Previous](./15-os-module.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./17-memory-leaks.md)**
