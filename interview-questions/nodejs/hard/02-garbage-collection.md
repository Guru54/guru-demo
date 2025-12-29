# Question 2: Garbage Collection Node.js mein kaise kaam karta hai?

## Answer

V8 automatic memory management karta hai Garbage Collection (GC) through. Yeh unused objects ko detect karke memory free karta hai.

### Memory Structure:

```
┌─────────────────────────────────────────────────────┐
│                    V8 Heap                          │
├─────────────────────────┬───────────────────────────┤
│     New Space           │        Old Space          │
│   (Young Generation)    │     (Old Generation)      │
├──────────┬──────────────┼───────────────────────────┤
│ From     │ To           │ Old Pointer Space         │
│ Space    │ Space        │ Old Data Space            │
│          │              │ Large Object Space        │
│          │              │ Code Space                │
│          │              │ Map Space                 │
└──────────┴──────────────┴───────────────────────────┘
```

### Generational GC:

```javascript
// Objects start in New Space
let obj = { data: 'new object' }; // Allocated in New Space

// Survives multiple GC cycles → promoted to Old Space
// Old Space objects are collected less frequently
```

### Scavenge (Minor GC):

```javascript
// Fast collection for New Space
// Uses semi-space algorithm (From/To spaces)

// Steps:
// 1. New objects allocated in From space
// 2. When From space full, GC triggered
// 3. Live objects copied to To space
// 4. From and To spaces swapped
// 5. Old objects promoted to Old Space
```

### Mark-Sweep-Compact (Major GC):

```javascript
// For Old Space - three phases:

// 1. MARK: Find all reachable objects
// Starts from roots (global, stack, handles)
// Marks all reachable objects

// 2. SWEEP: Free unmarked memory
// Unmarked objects = garbage
// Their memory is freed

// 3. COMPACT: Defragment memory
// Move objects to eliminate holes
// Update all references
```

### Incremental Marking:

```javascript
// Breaks marking into small chunks
// Reduces pause times

// Tri-color marking:
// White: Not yet visited
// Grey: Visited but children not processed
// Black: Fully processed

// Write barriers track changes during marking
```

### Memory Monitoring:

```javascript
// Check memory usage
const v8 = require('v8');

console.log(v8.getHeapStatistics());
// {
//   total_heap_size: ...,
//   total_heap_size_executable: ...,
//   total_physical_size: ...,
//   used_heap_size: ...,
//   heap_size_limit: ...,
//   malloced_memory: ...,
//   peak_malloced_memory: ...,
//   does_zap_garbage: 0
// }

// Process memory
console.log(process.memoryUsage());
// {
//   rss: 4935680,      // Resident Set Size
//   heapTotal: 1826816, // V8 allocated heap
//   heapUsed: 650472,   // V8 used heap
//   external: 8272,     // C++ objects
//   arrayBuffers: 9386  // ArrayBuffer memory
// }
```

### Forcing Garbage Collection:

```bash
# Run with --expose-gc flag
node --expose-gc app.js
```

```javascript
// Force GC (development only!)
if (global.gc) {
    global.gc();
    console.log('GC completed');
} else {
    console.warn('Run with: node --expose-gc');
}

// Measure GC impact
function measureGC() {
    const before = process.memoryUsage().heapUsed;
    global.gc();
    const after = process.memoryUsage().heapUsed;
    console.log(`Freed: ${(before - after) / 1024 / 1024} MB`);
}
```

### GC Tuning:

```bash
# Heap size limits
node --max-old-space-size=4096 app.js  # 4GB old space
node --max-semi-space-size=64 app.js    # 64MB semi-space

# GC trace
node --trace-gc app.js
node --trace-gc-verbose app.js

# GC optimization
node --optimize-for-size app.js         # Less memory
node --max-heap-size=2048 app.js        # Total heap limit
```

### Memory Leak Patterns:

```javascript
// ❌ Accidental global
function leak() {
    leaked = 'oops'; // No 'let/const' = global!
}

// ❌ Closures holding references
function createClosure() {
    const hugeData = new Array(1000000);
    return function() {
        // hugeData retained even if not used
        return 'result';
    };
}

// ❌ Event listeners not removed
emitter.on('event', function handler() {});
// Must call: emitter.removeListener('event', handler)

// ❌ Circular references (pre-ES6)
// Modern V8 handles these, but still good to avoid
```

### Weak References:

```javascript
// WeakMap - keys are weakly held
const cache = new WeakMap();
let obj = { data: 'important' };
cache.set(obj, 'cached');

obj = null; // Object AND cache entry can be GC'd

// WeakRef (Node 14+)
let target = { data: 'important' };
const ref = new WeakRef(target);

target = null;
// Later...
const obj = ref.deref();
if (obj) {
    console.log(obj.data);
} else {
    console.log('Object was garbage collected');
}

// FinalizationRegistry
const registry = new FinalizationRegistry((value) => {
    console.log(`Object with ${value} was collected`);
});

let obj = { id: 123 };
registry.register(obj, obj.id);
obj = null; // When GC'd, callback fires
```

### Best Practices:
- ✅ Monitor memory in production
- ✅ Use WeakMap/WeakRef for caches
- ✅ Clean up event listeners
- ✅ Avoid closures retaining large data
- ❌ Don't rely on GC timing
- ❌ Avoid forcing GC in production

> 💡 **Tip**: Chrome DevTools memory profiler use karo heap snapshots ke liye!

---

**[← Previous](./01-v8-engine.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./03-libuv-thread-pool.md)**
