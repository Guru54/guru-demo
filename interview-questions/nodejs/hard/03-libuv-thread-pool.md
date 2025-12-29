# Question 3: libuv aur Thread Pool kaise kaam karta hai?

## Answer

libuv ek cross-platform asynchronous I/O library hai jo Node.js ka core hai. Yeh event loop aur thread pool manage karta hai.

### Node.js Architecture:

```
┌─────────────────────────────────────────────────┐
│                Your JavaScript                   │
├─────────────────────────────────────────────────┤
│                  Node.js APIs                    │
├─────────────────────────────────────────────────┤
│              Node.js Bindings (C++)              │
├───────────────────────┬─────────────────────────┤
│       V8 Engine       │        libuv            │
│    (JS Execution)     │   (Async I/O + Events)  │
├───────────────────────┴─────────────────────────┤
│                  Operating System                │
└─────────────────────────────────────────────────┘
```

### libuv Components:

```
┌─────────────────────────────────────────────────┐
│                     libuv                        │
├─────────────────────────────────────────────────┤
│                   Event Loop                     │
├────────────────────────┬────────────────────────┤
│    OS Async APIs       │      Thread Pool       │
│    (epoll, kqueue,     │     (Default: 4)       │
│     IOCP)              │                        │
├────────────────────────┴────────────────────────┤
│ • TCP/UDP sockets      │ • File I/O            │
│ • Timers               │ • DNS lookups         │
│ • Signals              │ • Crypto operations   │
│ • Child processes      │ • Compression         │
│ • TTY                  │ • Custom C++ addons   │
└─────────────────────────────────────────────────┘
```

### Thread Pool Operations:

```javascript
// These operations use the thread pool:

const fs = require('fs');
const crypto = require('crypto');
const dns = require('dns');
const zlib = require('zlib');

// 1. File System (async)
fs.readFile('file.txt', callback); // Uses thread pool

// 2. Crypto (heavy operations)
crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', callback);

// 3. DNS lookup
dns.lookup('google.com', callback); // Thread pool

// 4. Compression
zlib.gzip(buffer, callback);
```

### Thread Pool Size:

```bash
# Default is 4 threads
# Set via environment variable
UV_THREADPOOL_SIZE=8 node app.js

# Maximum is 1024
UV_THREADPOOL_SIZE=128 node app.js
```

```javascript
// Check thread pool size in code
console.log(process.env.UV_THREADPOOL_SIZE || 4);

// Set before requiring crypto/fs
process.env.UV_THREADPOOL_SIZE = 8;
```

### Thread Pool Demonstration:

```javascript
const crypto = require('crypto');

const start = Date.now();

// Run 8 hash operations with 4 thread pool
for (let i = 0; i < 8; i++) {
    crypto.pbkdf2('password', 'salt', 100000, 64, 'sha512', () => {
        console.log(`Hash ${i}: ${Date.now() - start}ms`);
    });
}

// Output (with 4 threads):
// Hash 0: 500ms  }
// Hash 1: 502ms  } Batch 1 (parallel)
// Hash 2: 503ms  }
// Hash 3: 505ms  }
// Hash 4: 1000ms }
// Hash 5: 1002ms } Batch 2 (parallel)
// Hash 6: 1003ms }
// Hash 7: 1005ms }
```

### OS Async (No Thread Pool):

```javascript
const https = require('https');

// Network I/O uses OS async, NOT thread pool
https.get('https://api.example.com', (res) => {
    // Uses epoll/kqueue/IOCP
});

// Can handle 10000+ concurrent connections
// Not limited by thread pool size!
```

### Event Loop Phases (libuv):

```javascript
// libuv manages these phases:

// 1. Timers - setTimeout, setInterval
// 2. Pending callbacks - Deferred I/O callbacks
// 3. Idle, prepare - Internal
// 4. Poll - New I/O events, execute callbacks
// 5. Check - setImmediate callbacks
// 6. Close - socket.on('close')

// Between phases: process.nextTick, Promises
```

### Custom libuv Work:

```cpp
// Native addon using libuv work queue
#include <uv.h>

// Work request structure
typedef struct {
    uv_work_t request;
    int result;
    // ... other data
} my_work_t;

// Runs in thread pool
void work_cb(uv_work_t* req) {
    my_work_t* work = (my_work_t*)req->data;
    // Heavy computation here
    work->result = expensive_operation();
}

// Runs in main thread after work completes
void after_work_cb(uv_work_t* req, int status) {
    my_work_t* work = (my_work_t*)req->data;
    // Return result to JavaScript
    // ...
}
```

### Monitoring libuv:

```javascript
const { monitorEventLoopDelay } = require('perf_hooks');

// Monitor event loop lag
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setInterval(() => {
    console.log({
        min: h.min / 1e6,    // ms
        max: h.max / 1e6,    // ms
        mean: h.mean / 1e6,  // ms
        p99: h.percentile(99) / 1e6
    });
    h.reset();
}, 5000);

// Active handles and requests
console.log('Active handles:', process._getActiveHandles().length);
console.log('Active requests:', process._getActiveRequests().length);
```

### Performance Implications:

```javascript
// ❌ Thread pool starvation
const crypto = require('crypto');

// All 4 threads busy with crypto
for (let i = 0; i < 100; i++) {
    crypto.pbkdf2Sync('pass', 'salt', 100000, 64, 'sha512');
}
// File I/O will wait for threads!

// ✅ Increase thread pool for heavy crypto
process.env.UV_THREADPOOL_SIZE = 16;

// ✅ Or use async and queue management
const queue = [];
const MAX_CONCURRENT = 4;

async function processQueue() {
    while (queue.length > 0 && running < MAX_CONCURRENT) {
        running++;
        const task = queue.shift();
        await task();
        running--;
    }
}
```

### Best Practices:
- ✅ Tune thread pool size for your workload
- ✅ Monitor event loop lag
- ✅ Use Worker Threads for CPU work
- ✅ Prefer network I/O (OS async) over file I/O
- ❌ Don't block event loop with sync operations
- ❌ Don't set thread pool too high (diminishing returns)

> 💡 **Tip**: For CPU-bound tasks, Worker Threads are better than increasing thread pool!

---

**[← Previous](./02-garbage-collection.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./04-native-addons.md)**
