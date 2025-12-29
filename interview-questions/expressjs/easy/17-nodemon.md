# Question 17: nodemon kya hai aur development mein kaise use karte hain?

## Answer

nodemon ek utility hai jo file changes detect karke automatically Node.js server restart karta hai. Development mein bahut useful hai.

### Installation:

```bash
# Dev dependency (recommended)
npm install -D nodemon

# Or global
npm install -g nodemon
```

### Basic Usage:

```bash
# Direct use
npx nodemon app.js

# If globally installed
nodemon app.js

# With npm scripts
npm run dev
```

### package.json Setup:

```json
{
    "name": "my-app",
    "scripts": {
        "start": "node app.js",
        "dev": "nodemon app.js"
    },
    "devDependencies": {
        "nodemon": "^3.0.1"
    }
}
```

### nodemon.json Configuration:

```json
{
    "watch": ["src"],
    "ext": "js,json,ts",
    "ignore": ["node_modules", "test/*", "docs"],
    "exec": "node src/app.js",
    "env": {
        "NODE_ENV": "development",
        "PORT": "3000"
    },
    "delay": "500",
    "verbose": true
}
```

### Inline Configuration:

```bash
# Watch specific directories
nodemon --watch src --watch config app.js

# Watch specific extensions
nodemon --ext js,json,html app.js

# Ignore files
nodemon --ignore test/ --ignore docs/ app.js

# Delay restart
nodemon --delay 2 app.js

# Execute command
nodemon --exec "npm run lint && node" app.js
```

### With TypeScript:

```json
{
    "watch": ["src"],
    "ext": "ts",
    "exec": "ts-node src/app.ts"
}
```

```bash
nodemon --exec ts-node src/app.ts
```

### With Environment Variables:

```bash
# Using cross-env
npm install -D cross-env

# package.json
{
    "scripts": {
        "dev": "cross-env NODE_ENV=development nodemon app.js"
    }
}

# Or with .env
nodemon -r dotenv/config app.js
```

### Debug Mode:

```bash
# With inspect
nodemon --inspect app.js

# With inspect-brk (break on start)
nodemon --inspect-brk app.js
```

### Events:

```javascript
// nodemon.json
{
    "events": {
        "restart": "osascript -e 'display notification \"Server restarted\" with title \"nodemon\"'",
        "crash": "osascript -e 'display notification \"Server crashed\" with title \"nodemon\"'"
    }
}
```

### Graceful Shutdown:

```javascript
// app.js
process.once('SIGUSR2', function () {
    gracefulShutdown(function () {
        process.kill(process.pid, 'SIGUSR2');
    });
});

function gracefulShutdown(callback) {
    // Close database connections
    // Stop accepting new requests
    console.log('Shutting down gracefully...');
    callback();
}
```

### Common Issues:

```bash
# Too many restarts
# Use delay or ignore patterns

# File descriptor limits
ulimit -n 10000

# Windows issues
# Use legacyWatch
nodemon --legacy-watch app.js
```

### Alternatives:

```bash
# node --watch (Node 18+)
node --watch app.js

# tsx for TypeScript
npx tsx watch src/app.ts

# ts-node-dev
npx ts-node-dev src/app.ts
```

### Best Practices:
- ✅ Install as dev dependency
- ✅ Use nodemon.json for complex config
- ✅ Ignore test and build directories
- ✅ Set appropriate delay
- ❌ Don't use in production
- ❌ Don't watch node_modules

> 💡 **Tip**: Node.js 18+ mein `node --watch` built-in hai - simple cases ke liye try karo!

---

**[← Previous](./16-express-generator.md)** | **[Back to Easy Questions](./README.md)**
