# Question 7: Stream Backpressure kya hai aur kaise handle karte hain?

## Answer

Backpressure tab hota hai jab data produce hone ki speed consume hone ki speed se zyada ho. Memory overflow prevent karne ke liye backpressure handling zaroori hai.

### Understanding Backpressure:

```
Producer (Fast) ──────────────────→ Consumer (Slow)
                ↓
        Buffer fills up
                ↓
        Memory pressure
                ↓
        System crash! 💥
```

### Basic Problem:

```javascript
const fs = require('fs');

// ❌ No backpressure handling
const readable = fs.createReadStream('huge-file.txt');
const writable = fs.createWriteStream('output.txt');

readable.on('data', (chunk) => {
    // If writable is slow, buffer fills up!
    writable.write(chunk);
});

// ✅ Using pipe (handles backpressure automatically)
readable.pipe(writable);
```

### Manual Backpressure Handling:

```javascript
const fs = require('fs');

const readable = fs.createReadStream('huge-file.txt');
const writable = fs.createWriteStream('output.txt');

readable.on('data', (chunk) => {
    // write() returns false if buffer is full
    const canContinue = writable.write(chunk);
    
    if (!canContinue) {
        // Pause reading until drain
        readable.pause();
    }
});

writable.on('drain', () => {
    // Buffer drained, resume reading
    readable.resume();
});

readable.on('end', () => {
    writable.end();
});
```

### Handling in HTTP Responses:

```javascript
const http = require('http');
const fs = require('fs');

http.createServer((req, res) => {
    const readable = fs.createReadStream('large-file.mp4');
    
    // ✅ Using pipe
    readable.pipe(res);
    
    // OR ✅ Manual handling
    readable.on('data', (chunk) => {
        const ok = res.write(chunk);
        if (!ok) {
            readable.pause();
        }
    });
    
    res.on('drain', () => {
        readable.resume();
    });
    
    readable.on('end', () => {
        res.end();
    });
}).listen(3000);
```

### Transform Stream with Backpressure:

```javascript
const { Transform } = require('stream');

const slowTransform = new Transform({
    transform(chunk, encoding, callback) {
        // Simulate slow processing
        setTimeout(() => {
            this.push(chunk.toString().toUpperCase());
            callback();
        }, 100);
    },
    
    // Control internal buffer size
    highWaterMark: 16384 // 16KB
});

readable
    .pipe(slowTransform)
    .pipe(writable);
```

### Custom Readable with Backpressure:

```javascript
const { Readable } = require('stream');

class DataGenerator extends Readable {
    constructor(options) {
        super(options);
        this.counter = 0;
        this.max = 1000000;
    }
    
    _read(size) {
        if (this.counter >= this.max) {
            this.push(null); // End stream
            return;
        }
        
        // push() returns false when buffer full
        let ok = true;
        while (ok && this.counter < this.max) {
            const data = `Data ${this.counter++}\n`;
            ok = this.push(data);
        }
    }
}

const generator = new DataGenerator({ highWaterMark: 1024 });
generator.pipe(process.stdout);
```

### pipeline() - Modern Approach:

```javascript
const { pipeline } = require('stream');
const { promisify } = require('util');
const pipelineAsync = promisify(pipeline);

// Handles backpressure and cleanup automatically
async function processFile() {
    try {
        await pipelineAsync(
            fs.createReadStream('input.txt'),
            zlib.createGzip(),
            fs.createWriteStream('output.txt.gz')
        );
        console.log('Pipeline succeeded');
    } catch (err) {
        console.error('Pipeline failed:', err);
    }
}
```

### Best Practices:
- ✅ `.pipe()` ya `pipeline()` use karo
- ✅ `highWaterMark` appropriately set karo
- ✅ `drain` event handle karo manual handling mein
- ❌ Ignore mat karo `write()` return value

> 💡 **Tip**: `stream.pipeline()` use karo - yeh error handling bhi karta hai!

---

**[← Previous](./06-worker-threads.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./08-custom-streams.md)**
