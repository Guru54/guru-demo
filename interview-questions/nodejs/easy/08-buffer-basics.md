# Question 8: Buffer kya hai Node.js mein?

## Answer

Buffer ek temporary storage area hai jo raw binary data store karta hai. Jab hum streams, files, ya network operations handle karte hain, tab Buffer use hota hai.

### Why Buffer?
- JavaScript originally binary data handle nahi kar sakta tha
- Node.js ne Buffer introduce kiya binary data ke liye
- Fixed-size memory allocation
- V8 heap ke bahar memory allocate hota hai

### Creating Buffers:

```javascript
// Different ways to create Buffer

// Method 1: From string
const buf1 = Buffer.from('Hello World');
console.log(buf1); // <Buffer 48 65 6c 6c 6f 20 57 6f 72 6c 64>

// Method 2: Allocate empty buffer
const buf2 = Buffer.alloc(10); // 10 bytes, filled with 0
console.log(buf2); // <Buffer 00 00 00 00 00 00 00 00 00 00>

// Method 3: Allocate unsafe (faster but may contain old data)
const buf3 = Buffer.allocUnsafe(10);

// Method 4: From array
const buf4 = Buffer.from([1, 2, 3, 4, 5]);
```

### Buffer Operations:

```javascript
const buf = Buffer.from('Hello');

// Length
console.log(buf.length); // 5

// Convert to string
console.log(buf.toString()); // 'Hello'
console.log(buf.toString('hex')); // '48656c6c6f'
console.log(buf.toString('base64')); // 'SGVsbG8='

// Access individual bytes
console.log(buf[0]); // 72 (ASCII for 'H')

// Write to buffer
const buf2 = Buffer.alloc(5);
buf2.write('Hi');
console.log(buf2.toString()); // 'Hi'

// Copy buffer
const target = Buffer.alloc(5);
buf.copy(target);
console.log(target.toString()); // 'Hello'

// Concatenate buffers
const combined = Buffer.concat([Buffer.from('Hello'), Buffer.from(' World')]);
console.log(combined.toString()); // 'Hello World'
```

### Real-world Use Cases:

```javascript
const fs = require('fs');

// File reading returns buffer
const fileBuffer = fs.readFileSync('image.png');
console.log(fileBuffer); // Binary data as buffer

// Sending binary data over network
const http = require('http');
http.createServer((req, res) => {
    const imageBuffer = fs.readFileSync('image.png');
    res.writeHead(200, { 'Content-Type': 'image/png' });
    res.end(imageBuffer);
});
```

### Common Pitfalls:
- ❌ `Buffer.allocUnsafe()` use karna sensitive data ke liye
- ❌ Buffer size exceed karna
- ✅ `Buffer.alloc()` prefer karo security ke liye
- ✅ Large files ke liye streams use karo

> 💡 **Tip**: Images, audio, video handle karte time Buffer essential hai!

---

**[← Previous](./07-event-loop-basics.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./09-dirname-filename.md)**
