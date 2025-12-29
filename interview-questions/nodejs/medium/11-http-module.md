# Question 11: HTTP module deep dive - server kaise create karte hain?

## Answer

HTTP module Node.js ka core module hai jo HTTP servers aur clients create karne ke liye use hota hai.

### Basic HTTP Server:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World\n');
});

server.listen(3000, '127.0.0.1', () => {
    console.log('Server running at http://127.0.0.1:3000/');
});
```

### Request Object Properties:

```javascript
const server = http.createServer((req, res) => {
    console.log('Method:', req.method);        // GET, POST, etc.
    console.log('URL:', req.url);              // /path?query=value
    console.log('Headers:', req.headers);      // All headers
    console.log('HTTP Version:', req.httpVersion);
    
    // Parse URL
    const url = new URL(req.url, `http://${req.headers.host}`);
    console.log('Pathname:', url.pathname);
    console.log('Query:', url.searchParams);
});
```

### Handling Different Routes:

```javascript
const server = http.createServer((req, res) => {
    const url = new URL(req.url, `http://${req.headers.host}`);
    
    if (url.pathname === '/' && req.method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end('<h1>Home Page</h1>');
    }
    else if (url.pathname === '/api/users' && req.method === 'GET') {
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ users: [] }));
    }
    else if (url.pathname === '/api/users' && req.method === 'POST') {
        let body = '';
        req.on('data', chunk => body += chunk);
        req.on('end', () => {
            const user = JSON.parse(body);
            res.writeHead(201, { 'Content-Type': 'application/json' });
            res.end(JSON.stringify({ created: user }));
        });
    }
    else {
        res.writeHead(404, { 'Content-Type': 'text/plain' });
        res.end('Not Found');
    }
});
```

### Response Methods:

```javascript
const server = http.createServer((req, res) => {
    // Set status code
    res.statusCode = 200;
    
    // Set headers
    res.setHeader('Content-Type', 'application/json');
    res.setHeader('X-Custom-Header', 'value');
    
    // Or set all at once
    res.writeHead(200, {
        'Content-Type': 'application/json',
        'Cache-Control': 'no-cache'
    });
    
    // Write body
    res.write('Part 1\n');
    res.write('Part 2\n');
    
    // End response
    res.end('Final part');
});
```

### Serving Static Files:

```javascript
const http = require('http');
const fs = require('fs');
const path = require('path');

const mimeTypes = {
    '.html': 'text/html',
    '.css': 'text/css',
    '.js': 'application/javascript',
    '.json': 'application/json',
    '.png': 'image/png',
    '.jpg': 'image/jpeg'
};

const server = http.createServer((req, res) => {
    let filePath = path.join(__dirname, 'public', req.url === '/' ? 'index.html' : req.url);
    const ext = path.extname(filePath);
    const contentType = mimeTypes[ext] || 'application/octet-stream';
    
    fs.readFile(filePath, (err, content) => {
        if (err) {
            if (err.code === 'ENOENT') {
                res.writeHead(404);
                res.end('Not Found');
            } else {
                res.writeHead(500);
                res.end('Server Error');
            }
        } else {
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(content);
        }
    });
});
```

### HTTP Client:

```javascript
const http = require('http');

// GET request
http.get('http://api.example.com/data', (res) => {
    let data = '';
    res.on('data', chunk => data += chunk);
    res.on('end', () => {
        console.log(JSON.parse(data));
    });
}).on('error', (err) => {
    console.error('Error:', err.message);
});

// POST request
const postData = JSON.stringify({ name: 'John' });

const options = {
    hostname: 'api.example.com',
    port: 80,
    path: '/users',
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Content-Length': Buffer.byteLength(postData)
    }
};

const req = http.request(options, (res) => {
    let data = '';
    res.on('data', chunk => data += chunk);
    res.on('end', () => console.log(data));
});

req.on('error', (err) => console.error(err));
req.write(postData);
req.end();
```

### Best Practices:
- ✅ Error handling properly karo
- ✅ Express.js use karo complex apps ke liye
- ✅ Streaming use karo large responses ke liye
- ❌ Raw HTTP module production apps mein avoid karo

> 💡 **Tip**: HTTPS ke liye `https` module similarly use hota hai!

---

**[← Previous](./10-event-emitter.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./12-url-parsing.md)**
