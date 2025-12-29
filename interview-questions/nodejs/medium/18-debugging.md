# Question 18: Node.js debugging techniques explain karo.

## Answer

Debugging Node.js applications ke multiple ways hain - built-in debugger se lekar advanced profiling tools tak.

### Console Methods:

```javascript
// Basic logging
console.log('Info message');
console.error('Error message');
console.warn('Warning message');

// Formatted output
console.log('User: %s, Age: %d', 'John', 25);

// Object inspection
console.dir(object, { depth: null, colors: true });

// Table format
console.table([
    { name: 'John', age: 25 },
    { name: 'Jane', age: 30 }
]);

// Timing
console.time('operation');
// ... do something
console.timeEnd('operation'); // operation: 123.456ms

// Stack trace
console.trace('Trace message');

// Assertion
console.assert(1 === 2, 'This will print');

// Grouping
console.group('User Details');
console.log('Name: John');
console.log('Age: 25');
console.groupEnd();
```

### Built-in Debugger:

```bash
# Start debugger
node inspect app.js

# Or with break on first line
node --inspect-brk app.js
```

```javascript
// In code
function calculate(a, b) {
    debugger; // Breakpoint
    return a + b;
}
```

### Chrome DevTools:

```bash
# Start with inspector
node --inspect app.js

# Break on start
node --inspect-brk app.js

# Open in Chrome:
# chrome://inspect
```

### VS Code Debugging:

```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Debug App",
            "program": "${workspaceFolder}/app.js",
            "env": {
                "NODE_ENV": "development"
            }
        },
        {
            "type": "node",
            "request": "attach",
            "name": "Attach to Process",
            "port": 9229
        }
    ]
}
```

### Debug Module:

```javascript
const debug = require('debug');

// Create debuggers
const dbApp = debug('app');
const dbDb = debug('app:db');
const dbHttp = debug('app:http');

dbApp('Application starting');
dbDb('Connected to database');
dbHttp('Request received: %s %s', 'GET', '/api/users');

// Run with:
// DEBUG=app* node app.js
// DEBUG=app:db node app.js
// DEBUG=* node app.js
```

### Error Stack Traces:

```javascript
// Better stack traces
Error.stackTraceLimit = 50; // Default is 10

// Custom error with extra info
class AppError extends Error {
    constructor(message, code, details) {
        super(message);
        this.name = 'AppError';
        this.code = code;
        this.details = details;
        Error.captureStackTrace(this, this.constructor);
    }
}

// Long stack traces for async
require('longjohn'); // Development only
```

### Memory Debugging:

```javascript
// Memory usage
function logMemory(label) {
    const used = process.memoryUsage();
    console.log(`${label}:`, {
        rss: `${Math.round(used.rss / 1024 / 1024)} MB`,
        heapUsed: `${Math.round(used.heapUsed / 1024 / 1024)} MB`
    });
}

// Heap snapshot
const v8 = require('v8');
v8.writeHeapSnapshot(); // Creates .heapsnapshot file
```

### Performance Profiling:

```javascript
// CPU profiling
const { Session } = require('inspector');
const fs = require('fs');

const session = new Session();
session.connect();

session.post('Profiler.enable', () => {
    session.post('Profiler.start', () => {
        // Run your code here
        
        setTimeout(() => {
            session.post('Profiler.stop', (err, { profile }) => {
                fs.writeFileSync('profile.cpuprofile', JSON.stringify(profile));
            });
        }, 5000);
    });
});
```

### Async Stack Traces:

```javascript
// Node 12+
// Run with: node --async-stack-traces app.js

async function a() {
    await b();
}

async function b() {
    await c();
}

async function c() {
    throw new Error('Async error');
}

a().catch(console.error);
// Shows full async call stack
```

### Debugging Production:

```javascript
// Conditional debugging
const isDebug = process.env.DEBUG === 'true';

function debug(...args) {
    if (isDebug) {
        console.log('[DEBUG]', new Date().toISOString(), ...args);
    }
}

// Safe production logging
const pino = require('pino');
const logger = pino({
    level: process.env.LOG_LEVEL || 'info',
    transport: {
        target: 'pino-pretty',
        options: { colorize: true }
    }
});

logger.info({ userId: 123 }, 'User logged in');
logger.error({ err }, 'Request failed');
```

### Debugging Tools:
- **ndb**: Enhanced debugging experience
- **clinic.js**: Performance profiling
- **0x**: Flame graphs
- **why-is-node-running**: Find active handles

### Best Practices:
- ✅ Use debug module for dev logging
- ✅ Use structured logging (pino, winston)
- ✅ Set appropriate stack trace limits
- ✅ Use source maps in production
- ❌ Don't leave console.log in production
- ❌ Don't expose sensitive data in logs

> 💡 **Tip**: `node --trace-warnings` use karo deprecation warnings trace karne ke liye!

---

**[← Previous](./17-memory-leaks.md)** | **[Back to Medium Questions](./README.md)**
