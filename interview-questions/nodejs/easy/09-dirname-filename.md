# Question 9: __dirname aur __filename kya hai?

## Answer

Yeh dono Node.js ke built-in variables hain jo current file aur directory ki path information dete hain.

### Definitions:
- `__dirname`: Current file ki directory ka absolute path
- `__filename`: Current file ka absolute path (including filename)

### Basic Example:

```javascript
// File: /home/user/project/src/app.js

console.log(__dirname);
// Output: /home/user/project/src

console.log(__filename);
// Output: /home/user/project/src/app.js
```

### Common Use Cases:

```javascript
const path = require('path');
const fs = require('fs');

// 1. File paths construct karna
const configPath = path.join(__dirname, 'config', 'settings.json');
console.log(configPath);
// Output: /home/user/project/src/config/settings.json

// 2. Static files serve karna
const publicPath = path.join(__dirname, '..', 'public');

// 3. Relative file reading
const data = fs.readFileSync(path.join(__dirname, 'data.json'));

// 4. Template directory
const viewsDir = path.join(__dirname, 'views');
```

### ES Modules mein (Alternative):

```javascript
// ES Modules mein __dirname available nahi hai
// Use this instead:

import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

console.log(__dirname);
console.log(__filename);
```

### path.join() vs Direct Concatenation:

```javascript
// ❌ Bad Practice
const filePath = __dirname + '/config/settings.json';

// ✅ Good Practice
const filePath = path.join(__dirname, 'config', 'settings.json');

// path.join handles:
// - Different OS path separators (/ vs \)
// - Relative path resolution
// - Extra slashes removal
```

### Real-world Example:

```javascript
const express = require('express');
const path = require('path');

const app = express();

// Serve static files
app.use(express.static(path.join(__dirname, 'public')));

// Set views directory
app.set('views', path.join(__dirname, 'views'));

// API endpoint
app.get('/config', (req, res) => {
    const configPath = path.join(__dirname, 'config.json');
    res.sendFile(configPath);
});
```

### Best Practices:
- ✅ Always use `path.join()` with `__dirname`
- ✅ ES Modules mein polyfill use karo
- ❌ Hardcoded paths avoid karo
- ❌ Direct string concatenation avoid karo

> 💡 **Tip**: Cross-platform compatibility ke liye humesha `path.join()` use karo!

---

**[← Previous](./08-buffer-basics.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./10-process-object.md)**
