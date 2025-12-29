# Question 17: Memory leaks kaise prevent karte hain Node.js mein?

## Answer

Memory leaks tab hota hai jab memory allocate hoti hai but release nahi hoti. Time ke saath application crash ho sakta hai.

### Common Causes of Memory Leaks:

### 1. Event Listeners Not Removed:

```javascript
// ❌ Memory leak
class Connection {
    constructor(socket) {
        this.socket = socket;
        
        // Listener added but never removed
        socket.on('data', this.onData.bind(this));
    }
    
    onData(data) {
        console.log(data);
    }
}

// ✅ Fixed
class Connection {
    constructor(socket) {
        this.socket = socket;
        this.boundOnData = this.onData.bind(this);
        socket.on('data', this.boundOnData);
    }
    
    onData(data) {
        console.log(data);
    }
    
    destroy() {
        this.socket.removeListener('data', this.boundOnData);
    }
}
```

### 2. Closures Retaining References:

```javascript
// ❌ Memory leak
function createLeak() {
    const hugeArray = new Array(1000000).fill('x');
    
    return function() {
        // hugeArray is retained even if not used!
        return 'Hello';
    };
}

// ✅ Fixed
function createNoLeak() {
    const hugeArray = new Array(1000000).fill('x');
    const result = processArray(hugeArray);
    
    return function() {
        return result; // Only result retained
    };
}
```

### 3. Global Variables:

```javascript
// ❌ Memory leak
global.cache = {};

function addToCache(key, value) {
    global.cache[key] = value; // Never cleaned!
}

// ✅ Fixed - Use Map with size limit
class LRUCache {
    constructor(maxSize = 100) {
        this.maxSize = maxSize;
        this.cache = new Map();
    }
    
    set(key, value) {
        if (this.cache.size >= this.maxSize) {
            const firstKey = this.cache.keys().next().value;
            this.cache.delete(firstKey);
        }
        this.cache.set(key, value);
    }
    
    get(key) {
        return this.cache.get(key);
    }
}
```

### 4. Timers Not Cleared:

```javascript
// ❌ Memory leak
class Poller {
    start() {
        this.interval = setInterval(() => {
            this.poll();
        }, 1000);
    }
    // No stop method!
}

// ✅ Fixed
class Poller {
    start() {
        this.interval = setInterval(() => {
            this.poll();
        }, 1000);
    }
    
    stop() {
        if (this.interval) {
            clearInterval(this.interval);
            this.interval = null;
        }
    }
}
```

### Detecting Memory Leaks:

```javascript
// Monitor memory usage
function logMemory() {
    const used = process.memoryUsage();
    console.log({
        rss: `${Math.round(used.rss / 1024 / 1024)} MB`,
        heapTotal: `${Math.round(used.heapTotal / 1024 / 1024)} MB`,
        heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)} MB`,
        external: `${Math.round(used.external / 1024 / 1024)} MB`
    });
}

setInterval(logMemory, 5000);

// Heap snapshot
const v8 = require('v8');
const fs = require('fs');

function takeHeapSnapshot() {
    const snapshotStream = v8.writeHeapSnapshot();
    console.log('Heap snapshot written to:', snapshotStream);
}

// Manual GC (run with --expose-gc flag)
if (global.gc) {
    global.gc();
} else {
    console.log('Run with: node --expose-gc script.js');
}
```

### Using WeakMap and WeakRef:

```javascript
// WeakMap - Keys are weakly held
const cache = new WeakMap();

let obj = { data: 'important' };
cache.set(obj, 'cached value');

obj = null; // Object can be garbage collected
// Cache entry also removed automatically

// WeakRef (Node 14+)
const ref = new WeakRef({ data: 'important' });

// Later
const obj = ref.deref();
if (obj) {
    console.log(obj.data);
} else {
    console.log('Object was garbage collected');
}
```

### Memory Leak Prevention Checklist:

```javascript
class SafeComponent {
    constructor() {
        this.listeners = [];
        this.timers = [];
    }
    
    addListener(emitter, event, handler) {
        emitter.on(event, handler);
        this.listeners.push({ emitter, event, handler });
    }
    
    addTimer(timer) {
        this.timers.push(timer);
    }
    
    destroy() {
        // Remove all listeners
        for (const { emitter, event, handler } of this.listeners) {
            emitter.removeListener(event, handler);
        }
        this.listeners = [];
        
        // Clear all timers
        for (const timer of this.timers) {
            clearTimeout(timer);
            clearInterval(timer);
        }
        this.timers = [];
    }
}
```

### Tools for Memory Analysis:
- Chrome DevTools (node --inspect)
- clinic.js
- memwatch-next
- heapdump

### Best Practices:
- ✅ Always remove event listeners
- ✅ Clear timers when done
- ✅ Use WeakMap for caches
- ✅ Implement destroy/cleanup methods
- ✅ Monitor memory in production
- ❌ Avoid global variables
- ❌ Don't keep unnecessary references

> 💡 **Tip**: `node --inspect` use karke Chrome DevTools mein memory profiling karo!

---

**[← Previous](./16-timers.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./18-debugging.md)**
