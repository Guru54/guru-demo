# Question 11: Global objects Node.js mein kaunse hain?

## Answer

Node.js mein kuch objects globally available hote hain bina require kiye. Yeh objects har module mein accessible hain.

### True Global Objects:

```javascript
// Available everywhere without require

// 1. console - Logging
console.log('Normal log');
console.error('Error log');
console.warn('Warning log');
console.table([{a: 1}, {a: 2}]);
console.time('timer');
console.timeEnd('timer');

// 2. setTimeout, setInterval, setImmediate
setTimeout(() => console.log('After 1 second'), 1000);
setInterval(() => console.log('Every 1 second'), 1000);
setImmediate(() => console.log('Next event loop'));

// 3. clearTimeout, clearInterval, clearImmediate
const timer = setTimeout(() => {}, 1000);
clearTimeout(timer);

// 4. process - Current process info
console.log(process.pid);

// 5. Buffer - Binary data handling
const buf = Buffer.from('Hello');

// 6. global - Global namespace
global.myVar = 'accessible everywhere';
console.log(global.myVar);
```

### Module Scope "Globals" (Not truly global):

```javascript
// These appear global but are module-scoped

// __dirname - Current directory path
console.log(__dirname);

// __filename - Current file path
console.log(__filename);

// module - Current module object
console.log(module);

// exports - Shortcut for module.exports
exports.myFunction = () => {};

// require - Import modules
const fs = require('fs');
```

### global Object:

```javascript
// Similar to 'window' in browser

// Setting global variable
global.appName = 'My Application';

// Accessing anywhere
console.log(appName); // Works!
console.log(global.appName); // Also works!

// Checking if something is global
console.log(global.setTimeout); // [Function: setTimeout]
console.log(global.console);    // Console object
```

### URL and URLSearchParams (Node 10+):

```javascript
// Global URL parsing
const myURL = new URL('https://example.com/path?name=value');
console.log(myURL.hostname); // 'example.com'
console.log(myURL.pathname); // '/path'

const params = new URLSearchParams('name=John&age=25');
console.log(params.get('name')); // 'John'
```

### Common Pitfalls:
- ❌ Global variables pollution
- ❌ `global.` prefix har jagah use karna
- ✅ Module system use karo sharing ke liye
- ✅ Global pollution avoid karo

> 💡 **Tip**: Global variables kam se kam use karo - prefer modules!

---

**[← Previous](./10-process-object.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./12-stream-basics.md)**
