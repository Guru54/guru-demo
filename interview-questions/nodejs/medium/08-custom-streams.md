# Question 8: Custom Streams kaise banate hain?

## Answer

Node.js mein custom streams banake apni specific requirements ke according data process kar sakte ho.

### Custom Readable Stream:

```javascript
const { Readable } = require('stream');

// Method 1: Subclassing
class Counter extends Readable {
    constructor(max, options) {
        super(options);
        this.max = max;
        this.current = 0;
    }
    
    _read() {
        if (this.current < this.max) {
            this.push(`Count: ${this.current++}\n`);
        } else {
            this.push(null); // End stream
        }
    }
}

const counter = new Counter(5);
counter.pipe(process.stdout);

// Method 2: Using constructor directly
const readable = new Readable({
    read() {
        this.push('Hello\n');
        this.push('World\n');
        this.push(null);
    }
});

readable.pipe(process.stdout);
```

### Custom Writable Stream:

```javascript
const { Writable } = require('stream');

// Collect all chunks
class ArrayWriter extends Writable {
    constructor(options) {
        super(options);
        this.data = [];
    }
    
    _write(chunk, encoding, callback) {
        this.data.push(chunk.toString());
        callback(); // Signal completion
    }
    
    _final(callback) {
        console.log('Final data:', this.data);
        callback();
    }
}

const writer = new ArrayWriter();
writer.write('Hello');
writer.write('World');
writer.end();
```

### Custom Transform Stream:

```javascript
const { Transform } = require('stream');

// Uppercase transformer
class UpperCase extends Transform {
    _transform(chunk, encoding, callback) {
        const upper = chunk.toString().toUpperCase();
        this.push(upper);
        callback();
    }
}

// JSON Parser
class JSONParser extends Transform {
    constructor(options) {
        super({ ...options, objectMode: true });
        this.buffer = '';
    }
    
    _transform(chunk, encoding, callback) {
        this.buffer += chunk.toString();
        
        const lines = this.buffer.split('\n');
        this.buffer = lines.pop(); // Keep incomplete line
        
        for (const line of lines) {
            if (line.trim()) {
                try {
                    this.push(JSON.parse(line));
                } catch (err) {
                    return callback(err);
                }
            }
        }
        callback();
    }
    
    _flush(callback) {
        if (this.buffer.trim()) {
            try {
                this.push(JSON.parse(this.buffer));
            } catch (err) {
                return callback(err);
            }
        }
        callback();
    }
}

// Usage
process.stdin
    .pipe(new JSONParser())
    .on('data', (obj) => {
        console.log('Parsed:', obj);
    });
```

### Custom Duplex Stream:

```javascript
const { Duplex } = require('stream');

class Echo extends Duplex {
    constructor(options) {
        super(options);
        this.data = [];
    }
    
    _write(chunk, encoding, callback) {
        this.data.push(chunk);
        callback();
    }
    
    _read(size) {
        if (this.data.length > 0) {
            this.push(this.data.shift());
        } else {
            this.push(null);
        }
    }
}
```

### Object Mode Streams:

```javascript
const { Transform } = require('stream');

// Object mode - for objects, not buffers
const objectTransform = new Transform({
    objectMode: true,
    transform(obj, encoding, callback) {
        // Process object
        const result = {
            ...obj,
            processed: true,
            timestamp: Date.now()
        };
        this.push(result);
        callback();
    }
});

// Push objects directly
objectTransform.write({ id: 1, name: 'Test' });
objectTransform.on('data', (data) => {
    console.log('Received object:', data);
});
```

### Async Iterator Streams:

```javascript
const { Readable } = require('stream');

// Create from async generator
async function* generateData() {
    for (let i = 0; i < 5; i++) {
        await new Promise(r => setTimeout(r, 100));
        yield `Data ${i}\n`;
    }
}

const readable = Readable.from(generateData());
readable.pipe(process.stdout);

// Consuming stream as async iterator
async function consume() {
    for await (const chunk of readable) {
        console.log('Chunk:', chunk.toString());
    }
}
```

### Best Practices:
- ✅ `callback()` always call karo `_write` mein
- ✅ `null` push karo stream end karne ke liye
- ✅ Object mode use karo when dealing with objects
- ✅ Error handling properly karo
- ❌ Large data synchronously process mat karo

> 💡 **Tip**: `_flush` method implement karo Transform mein for cleanup!

---

**[← Previous](./07-stream-backpressure.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./09-module-caching.md)**
