# Question 6: Worker Threads kya hain aur kab use karne chahiye?

## Answer

Worker Threads JavaScript code ko parallel threads mein run karne ki capability dete hain. CPU-intensive tasks ke liye ideal hai.

### Worker Threads vs Child Processes:

| Feature | Worker Threads | Child Processes |
|---------|---------------|-----------------|
| Memory | Shared (transferable) | Separate |
| Overhead | Low | High |
| Communication | Fast (SharedArrayBuffer) | IPC (slower) |
| Use Case | CPU-intensive JS | Any process/command |

### Basic Usage:

```javascript
// main.js
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
    // Main thread
    console.log('Main thread starting');
    
    const worker = new Worker(__filename, {
        workerData: { number: 1000000 }
    });
    
    worker.on('message', (result) => {
        console.log('Result from worker:', result);
    });
    
    worker.on('error', (err) => {
        console.error('Worker error:', err);
    });
    
    worker.on('exit', (code) => {
        console.log(`Worker exited with code ${code}`);
    });
    
} else {
    // Worker thread
    const { number } = workerData;
    
    // CPU intensive task
    let sum = 0;
    for (let i = 0; i < number; i++) {
        sum += i;
    }
    
    parentPort.postMessage(sum);
}
```

### Separate Worker File:

```javascript
// main.js
const { Worker } = require('worker_threads');
const path = require('path');

function runWorker(data) {
    return new Promise((resolve, reject) => {
        const worker = new Worker(path.join(__dirname, 'worker.js'), {
            workerData: data
        });
        
        worker.on('message', resolve);
        worker.on('error', reject);
        worker.on('exit', (code) => {
            if (code !== 0) {
                reject(new Error(`Worker stopped with code ${code}`));
            }
        });
    });
}

// Usage
async function main() {
    try {
        const result = await runWorker({ input: [1, 2, 3, 4, 5] });
        console.log('Result:', result);
    } catch (error) {
        console.error('Error:', error);
    }
}

main();

// worker.js
const { parentPort, workerData } = require('worker_threads');

const { input } = workerData;
const result = input.map(x => x * x);

parentPort.postMessage(result);
```

### Worker Pool Pattern:

```javascript
const { Worker } = require('worker_threads');
const os = require('os');

class WorkerPool {
    constructor(workerPath, poolSize = os.cpus().length) {
        this.workerPath = workerPath;
        this.poolSize = poolSize;
        this.workers = [];
        this.freeWorkers = [];
        this.queue = [];
        
        this.init();
    }
    
    init() {
        for (let i = 0; i < this.poolSize; i++) {
            const worker = new Worker(this.workerPath);
            this.workers.push(worker);
            this.freeWorkers.push(worker);
            
            worker.on('message', (result) => {
                worker.currentResolve(result);
                this.freeWorkers.push(worker);
                this.processQueue();
            });
        }
    }
    
    processQueue() {
        if (this.queue.length > 0 && this.freeWorkers.length > 0) {
            const { data, resolve } = this.queue.shift();
            const worker = this.freeWorkers.pop();
            worker.currentResolve = resolve;
            worker.postMessage(data);
        }
    }
    
    runTask(data) {
        return new Promise((resolve) => {
            if (this.freeWorkers.length > 0) {
                const worker = this.freeWorkers.pop();
                worker.currentResolve = resolve;
                worker.postMessage(data);
            } else {
                this.queue.push({ data, resolve });
            }
        });
    }
    
    destroy() {
        for (const worker of this.workers) {
            worker.terminate();
        }
    }
}

// Usage
const pool = new WorkerPool('./worker.js', 4);

async function main() {
    const results = await Promise.all([
        pool.runTask({ n: 1000000 }),
        pool.runTask({ n: 2000000 }),
        pool.runTask({ n: 3000000 }),
        pool.runTask({ n: 4000000 })
    ]);
    
    console.log('All results:', results);
    pool.destroy();
}
```

### SharedArrayBuffer (Shared Memory):

```javascript
// main.js
const { Worker } = require('worker_threads');

const sharedBuffer = new SharedArrayBuffer(4); // 4 bytes
const sharedArray = new Int32Array(sharedBuffer);

const worker = new Worker('./worker.js', {
    workerData: { sharedBuffer }
});

// Main thread can read worker's updates
setInterval(() => {
    console.log('Shared value:', sharedArray[0]);
}, 100);

// worker.js
const { workerData } = require('worker_threads');
const sharedArray = new Int32Array(workerData.sharedBuffer);

// Update shared memory
let counter = 0;
setInterval(() => {
    Atomics.store(sharedArray, 0, counter++);
}, 50);
```

### When to Use:
- ✅ Heavy computations (crypto, image processing)
- ✅ Data parsing (large JSON, CSV)
- ✅ Machine learning inference
- ❌ I/O operations (use async/await instead)

### Best Practices:
- ✅ Worker pool use karo for efficiency
- ✅ Transferable objects use karo large data ke liye
- ✅ Error handling properly implement karo
- ❌ Too many workers create mat karo

> 💡 **Tip**: piscina library use karo production-grade worker pools ke liye!

---

**[← Previous](./05-clustering.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./07-stream-backpressure.md)**
