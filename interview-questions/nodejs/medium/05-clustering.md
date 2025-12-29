# Question 5: Clustering in Node.js kya hai aur kaise implement karte hain?

## Answer

Clustering multiple Node.js processes create karta hai jo same port share karte hain. Yeh multi-core CPUs ka full utilization allow karta hai.

### Why Clustering?
- Node.js single-threaded hai
- Single process sirf ek CPU core use karta hai
- Clustering se multiple cores use ho sakte hain
- Load balancing automatically handle hoti hai

### Basic Clustering:

```javascript
const cluster = require('cluster');
const http = require('http');
const numCPUs = require('os').cpus().length;

if (cluster.isMaster) {
    console.log(`Master ${process.pid} is running`);
    console.log(`Forking ${numCPUs} workers...`);
    
    // Fork workers
    for (let i = 0; i < numCPUs; i++) {
        cluster.fork();
    }
    
    // Handle worker exit
    cluster.on('exit', (worker, code, signal) => {
        console.log(`Worker ${worker.process.pid} died`);
        console.log('Starting a new worker...');
        cluster.fork(); // Auto-restart
    });
    
} else {
    // Workers share the TCP connection
    http.createServer((req, res) => {
        res.writeHead(200);
        res.end(`Hello from Worker ${process.pid}\n`);
    }).listen(8000);
    
    console.log(`Worker ${process.pid} started`);
}
```

### Communication Between Master and Workers:

```javascript
if (cluster.isMaster) {
    const worker = cluster.fork();
    
    // Send message to worker
    worker.send({ type: 'config', data: { port: 3000 } });
    
    // Receive from worker
    worker.on('message', (msg) => {
        console.log('Master received:', msg);
    });
    
    // Broadcast to all workers
    for (const id in cluster.workers) {
        cluster.workers[id].send({ type: 'broadcast', data: 'Hello all!' });
    }
    
} else {
    // Worker receives message
    process.on('message', (msg) => {
        console.log('Worker received:', msg);
        
        // Send back to master
        process.send({ status: 'processed', workerId: process.pid });
    });
}
```

### Graceful Shutdown:

```javascript
if (cluster.isMaster) {
    // Graceful shutdown
    process.on('SIGTERM', () => {
        console.log('Master received SIGTERM');
        
        for (const id in cluster.workers) {
            cluster.workers[id].send('shutdown');
            cluster.workers[id].disconnect();
        }
    });
    
} else {
    const server = http.createServer((req, res) => {
        res.end('Hello');
    }).listen(8000);
    
    process.on('message', (msg) => {
        if (msg === 'shutdown') {
            // Close server gracefully
            server.close(() => {
                console.log(`Worker ${process.pid} closed`);
                process.exit(0);
            });
        }
    });
}
```

### Using PM2 (Recommended for Production):

```bash
# Install PM2
npm install -g pm2

# Start with cluster mode
pm2 start app.js -i max  # Use all CPUs
pm2 start app.js -i 4    # Use 4 instances

# Cluster management
pm2 list          # List all processes
pm2 monit         # Monitor
pm2 logs          # View logs
pm2 reload all    # Zero-downtime reload
pm2 stop all      # Stop all
pm2 delete all    # Delete all
```

### PM2 Ecosystem File:

```javascript
// ecosystem.config.js
module.exports = {
    apps: [{
        name: 'my-app',
        script: './app.js',
        instances: 'max',
        exec_mode: 'cluster',
        env: {
            NODE_ENV: 'development'
        },
        env_production: {
            NODE_ENV: 'production'
        }
    }]
};

// Run: pm2 start ecosystem.config.js --env production
```

### Best Practices:
- ✅ PM2 use karo production mein
- ✅ Graceful shutdown implement karo
- ✅ Worker crashes automatically restart karo
- ✅ Stateless design rakho (session external store karo)
- ❌ In-memory state share mat karo workers ke beech

> 💡 **Tip**: Kubernetes ya Docker Swarm use karo for advanced clustering!

---

**[← Previous](./04-child-processes.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./06-worker-threads.md)**
