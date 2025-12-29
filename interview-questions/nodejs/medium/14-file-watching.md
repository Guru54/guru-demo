# Question 14: File watching kaise implement karte hain?

## Answer

Node.js mein file system changes monitor karne ke multiple ways hain. Development tools, live reload, aur config watchers ke liye useful hai.

### fs.watch() - Basic:

```javascript
const fs = require('fs');

// Watch a file
fs.watch('config.json', (eventType, filename) => {
    console.log(`Event: ${eventType}`);
    console.log(`File: ${filename}`);
});

// Watch a directory
fs.watch('./src', { recursive: true }, (eventType, filename) => {
    console.log(`${eventType}: ${filename}`);
});
```

### fs.watchFile() - Polling Based:

```javascript
const fs = require('fs');

// Poll-based watching (works on all platforms)
fs.watchFile('data.json', { interval: 1000 }, (curr, prev) => {
    if (curr.mtime !== prev.mtime) {
        console.log('File modified!');
        console.log('Previous mtime:', prev.mtime);
        console.log('Current mtime:', curr.mtime);
    }
});

// Stop watching
fs.unwatchFile('data.json');
```

### Comparison:

| Feature | fs.watch() | fs.watchFile() |
|---------|-----------|----------------|
| Method | OS events | Polling |
| Performance | Better | Worse |
| Reliability | Less (OS dependent) | More |
| Network files | No | Yes |
| CPU usage | Lower | Higher |

### Practical File Watcher:

```javascript
const fs = require('fs');
const path = require('path');

class FileWatcher {
    constructor(directory, options = {}) {
        this.directory = directory;
        this.recursive = options.recursive || false;
        this.debounceTime = options.debounce || 100;
        this.watchers = new Map();
        this.timers = new Map();
    }
    
    start(callback) {
        this.callback = callback;
        this.watchDirectory(this.directory);
        console.log(`Watching ${this.directory}...`);
    }
    
    watchDirectory(dir) {
        const watcher = fs.watch(dir, { recursive: this.recursive }, 
            (eventType, filename) => {
                if (filename) {
                    this.debounce(filename, eventType);
                }
            }
        );
        
        watcher.on('error', (err) => {
            console.error('Watch error:', err);
        });
        
        this.watchers.set(dir, watcher);
    }
    
    debounce(filename, eventType) {
        if (this.timers.has(filename)) {
            clearTimeout(this.timers.get(filename));
        }
        
        this.timers.set(filename, setTimeout(() => {
            this.callback(eventType, filename);
            this.timers.delete(filename);
        }, this.debounceTime));
    }
    
    stop() {
        for (const watcher of this.watchers.values()) {
            watcher.close();
        }
        this.watchers.clear();
        this.timers.clear();
    }
}

// Usage
const watcher = new FileWatcher('./src', { recursive: true, debounce: 200 });

watcher.start((eventType, filename) => {
    console.log(`[${eventType}] ${filename}`);
    
    // Reload config, restart server, etc.
    if (filename.endsWith('.json')) {
        console.log('Reloading configuration...');
    }
});

// Graceful shutdown
process.on('SIGINT', () => {
    watcher.stop();
    process.exit(0);
});
```

### Using Chokidar (Recommended):

```javascript
const chokidar = require('chokidar');

// Simple usage
const watcher = chokidar.watch('./src', {
    ignored: /(^|[\/\\])\../,  // Ignore dotfiles
    persistent: true,
    ignoreInitial: true
});

watcher
    .on('add', path => console.log(`File added: ${path}`))
    .on('change', path => console.log(`File changed: ${path}`))
    .on('unlink', path => console.log(`File removed: ${path}`))
    .on('addDir', path => console.log(`Directory added: ${path}`))
    .on('unlinkDir', path => console.log(`Directory removed: ${path}`))
    .on('error', error => console.error(`Error: ${error}`))
    .on('ready', () => console.log('Ready for changes'));

// Advanced options
const advancedWatcher = chokidar.watch(['src/**/*.js', 'config/*.json'], {
    ignored: /node_modules/,
    persistent: true,
    depth: 99,
    awaitWriteFinish: {
        stabilityThreshold: 2000,
        pollInterval: 100
    }
});
```

### Hot Reload Example:

```javascript
const chokidar = require('chokidar');

function loadConfig() {
    delete require.cache[require.resolve('./config.json')];
    return require('./config.json');
}

let config = loadConfig();

chokidar.watch('./config.json').on('change', () => {
    console.log('Config changed, reloading...');
    try {
        config = loadConfig();
        console.log('Config reloaded:', config);
    } catch (err) {
        console.error('Failed to reload config:', err);
    }
});
```

### Best Practices:
- ✅ Chokidar use karo production mein
- ✅ Debouncing implement karo
- ✅ Error handling properly karo
- ✅ Cleanup watchers on exit
- ❌ Too many watchers avoid karo

> 💡 **Tip**: nodemon internally chokidar use karta hai file watching ke liye!

---

**[← Previous](./13-crypto-module.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./15-os-module.md)**
