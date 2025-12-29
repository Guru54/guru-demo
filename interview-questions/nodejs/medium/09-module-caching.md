# Question 9: Module Caching kya hai Node.js mein?

## Answer

Node.js modules ko cache karta hai first require ke baad. Same module dobara require karne par cached version return hota hai.

### How Caching Works:

```javascript
// counter.js
console.log('Module loaded!');
let count = 0;

module.exports = {
    increment: () => ++count,
    getCount: () => count
};
```

```javascript
// app.js
const counter1 = require('./counter'); // "Module loaded!" prints
const counter2 = require('./counter'); // Nothing prints (cached!)

console.log(counter1 === counter2); // true - same reference!

counter1.increment();
console.log(counter1.getCount()); // 1
console.log(counter2.getCount()); // 1 - same instance!
```

### Viewing the Cache:

```javascript
console.log(require.cache);
// {
//   '/path/to/counter.js': Module { ... },
//   '/path/to/app.js': Module { ... }
// }

// Check specific module
console.log(require.cache[require.resolve('./counter')]);
```

### Clearing Cache:

```javascript
// Clear specific module
delete require.cache[require.resolve('./counter')];

// Now it will reload
const counter = require('./counter'); // "Module loaded!" again

// Clear all cache
Object.keys(require.cache).forEach(key => {
    delete require.cache[key];
});
```

### Cache by Resolved Path:

```javascript
// These are the same module (same resolved path)
require('./counter');
require('./counter.js');
require('/absolute/path/counter');

// These might be different if different paths
require('./folder/../counter'); // Same
require('counter'); // Different (from node_modules)
```

### Singleton Pattern Using Cache:

```javascript
// database.js
class Database {
    constructor() {
        console.log('Creating database connection...');
        this.connection = null;
    }
    
    connect(url) {
        if (!this.connection) {
            this.connection = `Connected to ${url}`;
        }
        return this.connection;
    }
}

// Export singleton instance
module.exports = new Database();
```

```javascript
// user-service.js
const db = require('./database');
db.connect('mongodb://localhost');

// product-service.js
const db = require('./database'); // Same instance!
console.log(db.connection); // Already connected
```

### Breaking the Cache (Hot Reloading):

```javascript
function requireUncached(module) {
    delete require.cache[require.resolve(module)];
    return require(module);
}

// Development hot reload
const config = requireUncached('./config');

// Watch for changes
const fs = require('fs');
fs.watch('./config.js', () => {
    console.log('Config changed, reloading...');
    const newConfig = requireUncached('./config');
    // Update app with new config
});
```

### Circular Dependencies:

```javascript
// a.js
console.log('a.js loading...');
exports.done = false;
const b = require('./b'); // b loads here
console.log('in a, b.done =', b.done);
exports.done = true;
console.log('a.js done');

// b.js
console.log('b.js loading...');
exports.done = false;
const a = require('./a'); // Gets partial export!
console.log('in b, a.done =', a.done); // false (not done yet)
exports.done = true;
console.log('b.js done');

// Running a.js outputs:
// a.js loading...
// b.js loading...
// in b, a.done = false
// b.js done
// in a, b.done = true
// a.js done
```

### Best Practices:
- ✅ Cache use karo for singletons
- ✅ Understand circular dependency behavior
- ✅ Hot reload only in development
- ❌ Production mein cache clear mat karo frequently
- ❌ Side effects module load pe avoid karo

> 💡 **Tip**: ES Modules bhi cached hote hain similarly!

---

**[← Previous](./08-custom-streams.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./10-event-emitter.md)**
