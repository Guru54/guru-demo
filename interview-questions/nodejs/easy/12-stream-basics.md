# Question 12: Stream kya hai Node.js mein? Types explain karo.

## Answer

Stream ek abstract interface hai jo data ko chunks mein handle karta hai. Large data efficiently process karne ke liye streams essential hain.

### Why Streams?
- Memory efficient - Pura data memory mein load nahi hota
- Time efficient - Process shuru ho sakta hai pehle chunk aate hi
- Composable - Pipe karke combine kar sakte hain

### Four Types of Streams:

```javascript
const fs = require('fs');
const { Transform, Duplex } = require('stream');

// 1. READABLE STREAM - Data read karne ke liye
const readable = fs.createReadStream('input.txt');
readable.on('data', (chunk) => {
    console.log('Received chunk:', chunk.length, 'bytes');
});
readable.on('end', () => console.log('Reading complete'));

// 2. WRITABLE STREAM - Data write karne ke liye
const writable = fs.createWriteStream('output.txt');
writable.write('Hello ');
writable.write('World!');
writable.end();

// 3. DUPLEX STREAM - Both read and write
// Example: TCP socket
const net = require('net');
const socket = net.connect(80, 'example.com');
// socket.write() - writable
// socket.on('data') - readable

// 4. TRANSFORM STREAM - Modify data while passing
const upperCaseTransform = new Transform({
    transform(chunk, encoding, callback) {
        this.push(chunk.toString().toUpperCase());
        callback();
    }
});
```

### Stream Events:

```javascript
const readable = fs.createReadStream('file.txt');

// Readable events
readable.on('data', (chunk) => console.log('Data:', chunk));
readable.on('end', () => console.log('End'));
readable.on('error', (err) => console.error('Error:', err));
readable.on('close', () => console.log('Closed'));

const writable = fs.createWriteStream('file.txt');

// Writable events
writable.on('finish', () => console.log('Writing complete'));
writable.on('error', (err) => console.error('Error:', err));
writable.on('drain', () => console.log('Ready for more data'));
```

### Piping Streams:

```javascript
const fs = require('fs');
const zlib = require('zlib');

// Simple pipe
const readable = fs.createReadStream('input.txt');
const writable = fs.createWriteStream('output.txt');
readable.pipe(writable);

// Chained pipes
fs.createReadStream('file.txt')
    .pipe(zlib.createGzip())
    .pipe(fs.createWriteStream('file.txt.gz'));
```

### Stream Comparison:

| Type | Example | Use Case |
|------|---------|----------|
| Readable | fs.createReadStream | File reading, HTTP response |
| Writable | fs.createWriteStream | File writing, HTTP request |
| Duplex | net.Socket | TCP sockets |
| Transform | zlib.createGzip | Compression, encryption |

> 💡 **Tip**: Large files (videos, logs) handle karte time always streams use karo!

---

**[← Previous](./11-global-objects.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./13-fs-module.md)**
