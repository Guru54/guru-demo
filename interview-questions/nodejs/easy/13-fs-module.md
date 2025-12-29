# Question 13: fs module kya hai aur common methods explain karo.

## Answer

`fs` (File System) module Node.js ka core module hai jo file operations ke liye use hota hai. Yeh synchronous aur asynchronous dono methods provide karta hai.

### Importing fs Module:

```javascript
const fs = require('fs');
const fsPromises = require('fs').promises; // Promise-based
```

### Reading Files:

```javascript
// Asynchronous (Recommended)
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        console.error('Error:', err);
        return;
    }
    console.log('Content:', data);
});

// Synchronous (Blocking)
try {
    const data = fs.readFileSync('file.txt', 'utf8');
    console.log('Content:', data);
} catch (err) {
    console.error('Error:', err);
}

// Promise-based (Modern)
async function readFile() {
    try {
        const data = await fsPromises.readFile('file.txt', 'utf8');
        console.log('Content:', data);
    } catch (err) {
        console.error('Error:', err);
    }
}
```

### Writing Files:

```javascript
// Write (overwrites existing content)
fs.writeFile('file.txt', 'Hello World', (err) => {
    if (err) throw err;
    console.log('File written!');
});

// Append (adds to existing content)
fs.appendFile('file.txt', '\nNew Line', (err) => {
    if (err) throw err;
    console.log('Content appended!');
});

// Synchronous versions
fs.writeFileSync('file.txt', 'Hello World');
fs.appendFileSync('file.txt', '\nNew Line');
```

### Directory Operations:

```javascript
// Create directory
fs.mkdir('new-folder', { recursive: true }, (err) => {
    if (err) throw err;
    console.log('Directory created!');
});

// Read directory contents
fs.readdir('./', (err, files) => {
    if (err) throw err;
    console.log('Files:', files);
});

// Remove directory
fs.rmdir('folder', { recursive: true }, (err) => {
    if (err) throw err;
    console.log('Directory removed!');
});
```

### File Information:

```javascript
// Get file stats
fs.stat('file.txt', (err, stats) => {
    if (err) throw err;
    console.log('Is File:', stats.isFile());
    console.log('Is Directory:', stats.isDirectory());
    console.log('Size:', stats.size, 'bytes');
    console.log('Created:', stats.birthtime);
    console.log('Modified:', stats.mtime);
});

// Check if file exists
fs.access('file.txt', fs.constants.F_OK, (err) => {
    console.log(err ? 'Does not exist' : 'Exists');
});
```

### Best Practices:
- ✅ Async methods use karo production mein
- ✅ Errors properly handle karo
- ✅ Large files ke liye streams use karo
- ❌ Synchronous methods avoid karo server code mein

> 💡 **Tip**: `fs.promises` API use karo cleaner async/await code ke liye!

---

**[← Previous](./12-stream-basics.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./14-path-module.md)**
