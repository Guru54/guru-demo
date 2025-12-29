# Question 12: URL aur Query String parsing kaise karte hain?

## Answer

Node.js mein URLs parse karne ke multiple ways hain. Modern approach URL class use karta hai.

### URL Class (Recommended):

```javascript
const myURL = new URL('https://user:pass@example.com:8080/path/name?query=value#hash');

console.log(myURL.protocol);  // 'https:'
console.log(myURL.username);  // 'user'
console.log(myURL.password);  // 'pass'
console.log(myURL.hostname);  // 'example.com'
console.log(myURL.port);      // '8080'
console.log(myURL.host);      // 'example.com:8080'
console.log(myURL.pathname);  // '/path/name'
console.log(myURL.search);    // '?query=value'
console.log(myURL.hash);      // '#hash'
console.log(myURL.href);      // Full URL
console.log(myURL.origin);    // 'https://example.com:8080'
```

### URLSearchParams:

```javascript
// From URL
const url = new URL('https://example.com?name=John&age=25&hobbies=reading&hobbies=coding');
const params = url.searchParams;

// Get values
console.log(params.get('name'));     // 'John'
console.log(params.get('age'));      // '25'
console.log(params.get('missing'));  // null
console.log(params.getAll('hobbies')); // ['reading', 'coding']

// Check existence
console.log(params.has('name'));  // true
console.log(params.has('email')); // false

// Iterate
for (const [key, value] of params) {
    console.log(`${key}: ${value}`);
}

params.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});

// Modify
params.set('name', 'Jane');
params.append('hobby', 'gaming');
params.delete('age');

console.log(params.toString()); // 'name=Jane&hobbies=reading&hobbies=coding&hobby=gaming'
```

### Creating URLs:

```javascript
// Build URL programmatically
const url = new URL('https://api.example.com');
url.pathname = '/users';
url.searchParams.set('page', '1');
url.searchParams.set('limit', '10');
url.searchParams.append('filter', 'active');

console.log(url.href);
// 'https://api.example.com/users?page=1&limit=10&filter=active'

// From base URL
const baseUrl = 'https://example.com/api/v1';
const endpoint = new URL('/users/123', baseUrl);
console.log(endpoint.href); // 'https://example.com/users/123'
```

### Legacy url Module:

```javascript
const url = require('url');

// Parse (Legacy - still works)
const parsed = url.parse('https://example.com/path?query=value', true);
console.log(parsed.hostname);  // 'example.com'
console.log(parsed.pathname);  // '/path'
console.log(parsed.query);     // { query: 'value' } (object when true)

// Format
const formatted = url.format({
    protocol: 'https',
    hostname: 'example.com',
    pathname: '/path',
    query: { name: 'John' }
});
console.log(formatted); // 'https://example.com/path?name=John'
```

### Query String Module:

```javascript
const querystring = require('querystring');

// Parse query string
const parsed = querystring.parse('name=John&age=25&colors=red&colors=blue');
console.log(parsed);
// { name: 'John', age: '25', colors: ['red', 'blue'] }

// Stringify object
const query = querystring.stringify({
    name: 'John Doe',
    items: ['a', 'b']
});
console.log(query);
// 'name=John%20Doe&items=a&items=b'

// Custom delimiters
const custom = querystring.parse('name:John;age:25', ';', ':');
console.log(custom); // { name: 'John', age: '25' }
```

### HTTP Server Example:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    const url = new URL(req.url, `http://${req.headers.host}`);
    
    console.log('Path:', url.pathname);
    console.log('Query params:', Object.fromEntries(url.searchParams));
    
    // Route handling
    if (url.pathname === '/api/search') {
        const query = url.searchParams.get('q');
        const page = parseInt(url.searchParams.get('page')) || 1;
        
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ query, page }));
    }
});

server.listen(3000);
```

### Best Practices:
- ✅ URL class use karo (modern approach)
- ✅ Always validate/sanitize URL inputs
- ✅ URL encoding/decoding handle karo
- ❌ Legacy url.parse() avoid karo new code mein

> 💡 **Tip**: `encodeURIComponent()` use karo special characters ke liye!

---

**[← Previous](./11-http-module.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./13-crypto-module.md)**
