# Question 5: Node.js Performance Optimization techniques explain karo.

## Answer

Performance optimization multi-faceted hai - code level se infrastructure level tak. Systematic approach zaroori hai.

### 1. Code Level Optimizations:

```javascript
// ❌ Slow - Creating objects in loop
function slow() {
    const results = [];
    for (let i = 0; i < 10000; i++) {
        results.push({ index: i, value: i * 2 });
    }
    return results;
}

// ✅ Fast - Pre-allocate array
function fast() {
    const results = new Array(10000);
    for (let i = 0; i < 10000; i++) {
        results[i] = { index: i, value: i * 2 };
    }
    return results;
}

// ❌ Slow - String concatenation
let str = '';
for (let i = 0; i < 10000; i++) {
    str += 'item' + i;
}

// ✅ Fast - Array join
const parts = [];
for (let i = 0; i < 10000; i++) {
    parts.push('item' + i);
}
const str = parts.join('');
```

### 2. Avoid Blocking Event Loop:

```javascript
// ❌ Blocking
function processLargeData(data) {
    for (let i = 0; i < data.length; i++) {
        heavyComputation(data[i]);
    }
}

// ✅ Non-blocking - Batch processing
async function processLargeDataAsync(data, batchSize = 100) {
    for (let i = 0; i < data.length; i += batchSize) {
        const batch = data.slice(i, i + batchSize);
        batch.forEach(item => heavyComputation(item));
        
        // Yield to event loop
        await new Promise(resolve => setImmediate(resolve));
    }
}

// ✅ Worker Threads for CPU-intensive
const { Worker } = require('worker_threads');

function runInWorker(data) {
    return new Promise((resolve, reject) => {
        const worker = new Worker('./worker.js', { workerData: data });
        worker.on('message', resolve);
        worker.on('error', reject);
    });
}
```

### 3. Caching:

```javascript
// In-memory cache
const NodeCache = require('node-cache');
const cache = new NodeCache({ stdTTL: 600 }); // 10 min

async function getCachedData(key) {
    let data = cache.get(key);
    if (data) return data;
    
    data = await fetchFromDatabase(key);
    cache.set(key, data);
    return data;
}

// Redis cache
const Redis = require('ioredis');
const redis = new Redis();

async function getCachedUser(userId) {
    const cached = await redis.get(`user:${userId}`);
    if (cached) return JSON.parse(cached);
    
    const user = await User.findById(userId);
    await redis.setex(`user:${userId}`, 3600, JSON.stringify(user));
    return user;
}

// Memoization
function memoize(fn) {
    const cache = new Map();
    return function(...args) {
        const key = JSON.stringify(args);
        if (cache.has(key)) return cache.get(key);
        
        const result = fn.apply(this, args);
        cache.set(key, result);
        return result;
    };
}
```

### 4. Connection Pooling:

```javascript
// Database connection pool
const { Pool } = require('pg');

const pool = new Pool({
    host: 'localhost',
    database: 'mydb',
    max: 20,              // Maximum connections
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 2000
});

// Reuse connections
async function query(sql, params) {
    const client = await pool.connect();
    try {
        return await client.query(sql, params);
    } finally {
        client.release();
    }
}

// HTTP agent pooling
const http = require('http');
const agent = new http.Agent({
    keepAlive: true,
    maxSockets: 100,
    maxFreeSockets: 10
});

http.get({ hostname: 'api.example.com', agent });
```

### 5. Streaming:

```javascript
// ❌ Loading entire file in memory
const data = fs.readFileSync('large-file.json');
const parsed = JSON.parse(data);

// ✅ Streaming
const { pipeline } = require('stream');
const JSONStream = require('JSONStream');

pipeline(
    fs.createReadStream('large-file.json'),
    JSONStream.parse('*'),
    new Transform({
        objectMode: true,
        transform(obj, enc, cb) {
            // Process each object
            cb(null, processObject(obj));
        }
    }),
    fs.createWriteStream('output.json'),
    (err) => {
        if (err) console.error('Pipeline failed:', err);
    }
);
```

### 6. Compression:

```javascript
const compression = require('compression');
const express = require('express');

const app = express();

// Gzip compression
app.use(compression({
    level: 6,
    threshold: 1024, // Only compress > 1KB
    filter: (req, res) => {
        if (req.headers['x-no-compression']) return false;
        return compression.filter(req, res);
    }
}));
```

### 7. Monitoring and Profiling:

```javascript
// Event loop monitoring
const { monitorEventLoopDelay } = require('perf_hooks');

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setInterval(() => {
    console.log('Event loop lag:', h.percentile(99) / 1e6, 'ms');
    h.reset();
}, 10000);

// Memory monitoring
setInterval(() => {
    const usage = process.memoryUsage();
    console.log({
        heapUsed: Math.round(usage.heapUsed / 1024 / 1024) + 'MB',
        rss: Math.round(usage.rss / 1024 / 1024) + 'MB'
    });
}, 30000);

// Using clinic.js
// npx clinic doctor -- node app.js
// npx clinic flame -- node app.js
```

### 8. Production Settings:

```bash
# V8 optimization flags
node --optimize-for-size --max-old-space-size=4096 app.js

# Cluster mode with PM2
pm2 start app.js -i max

# UV thread pool
UV_THREADPOOL_SIZE=16 node app.js
```

### Performance Checklist:
- ✅ Use clustering/worker threads
- ✅ Implement caching (Redis, in-memory)
- ✅ Use connection pooling
- ✅ Stream large data
- ✅ Enable compression
- ✅ Monitor event loop lag
- ❌ Avoid sync operations
- ❌ Don't block event loop

> 💡 **Tip**: "Measure first, optimize second" - profiling ke bina optimize mat karo!

---

**[← Previous](./04-native-addons.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./06-microservices.md)**
