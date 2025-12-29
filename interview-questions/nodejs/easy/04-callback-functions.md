# Question 4: Callback function kya hai? Example ke saath explain karo.

## Answer

Callback ek function hai jo dusre function mein as argument pass hota hai aur baad mein execute hota hai. Node.js mein callbacks extensively use hote hain asynchronous operations handle karne ke liye.

### Basic Callback Example:

```javascript
function greet(name, callback) {
    console.log('Hello ' + name);
    callback();
}

greet('Rahul', function() {
    console.log('Callback executed!');
});

// Output:
// Hello Rahul
// Callback executed!
```

### Asynchronous Callback (File Reading):

```javascript
const fs = require('fs');

// Asynchronous file read with callback
fs.readFile('example.txt', 'utf8', (err, data) => {
    if (err) {
        console.error('Error reading file:', err);
        return;
    }
    console.log('File content:', data);
});

console.log('This runs first!');

// Output:
// This runs first!
// File content: [file contents]
```

### Error-First Callback Pattern:

```javascript
// Node.js ka standard pattern
function fetchData(callback) {
    // Simulating async operation
    setTimeout(() => {
        const error = null;
        const data = { name: 'John', age: 25 };
        
        // First parameter: error, Second: data
        callback(error, data);
    }, 1000);
}

fetchData((err, data) => {
    if (err) {
        console.error('Error:', err);
        return;
    }
    console.log('Data:', data);
});
```

### Callback Hell Problem:

```javascript
// ❌ Callback Hell - Avoid this!
fs.readFile('file1.txt', (err, data1) => {
    fs.readFile('file2.txt', (err, data2) => {
        fs.readFile('file3.txt', (err, data3) => {
            // Deeply nested - hard to read!
        });
    });
});
```

### Common Pitfalls:
- ❌ Callback hell create karna
- ❌ Error handling forget karna
- ✅ Error-first pattern follow karo
- ✅ Promises ya async/await use karo complex cases mein

> 💡 **Tip**: Modern Node.js mein Promises aur async/await prefer karo callbacks ke jagah!

---

**[← Previous](./03-package-json-vs-lock.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./05-sync-vs-async.md)**
