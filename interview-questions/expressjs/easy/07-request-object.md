# Question 7: Request Object (req) ke important properties explain karo.

## Answer

Request object (`req`) HTTP request ki saari information contain karta hai - headers, body, URL, etc.

### Key Properties:

```javascript
app.post('/api/users', (req, res) => {
    // URL and Path
    console.log(req.url);        // '/api/users?active=true'
    console.log(req.path);       // '/api/users'
    console.log(req.originalUrl);// '/api/users?active=true'
    console.log(req.baseUrl);    // '' (or '/api' if using router)
    
    // HTTP Method
    console.log(req.method);     // 'POST'
    
    // Protocol and Host
    console.log(req.protocol);   // 'http' or 'https'
    console.log(req.hostname);   // 'localhost'
    console.log(req.host);       // 'localhost:3000'
    
    // IP Address
    console.log(req.ip);         // '127.0.0.1'
    console.log(req.ips);        // ['client', 'proxy1', 'proxy2']
});
```

### Request Headers:

```javascript
app.get('/api/data', (req, res) => {
    // All headers
    console.log(req.headers);
    // {
    //   'host': 'localhost:3000',
    //   'content-type': 'application/json',
    //   'authorization': 'Bearer token123'
    // }
    
    // Specific header
    console.log(req.get('Content-Type'));    // 'application/json'
    console.log(req.get('Authorization'));    // 'Bearer token123'
    console.log(req.header('User-Agent'));    // Browser info
    
    // Check Accept header
    console.log(req.accepts('json'));         // 'json' or false
    console.log(req.accepts(['html', 'json'])); // 'json'
});
```

### Request Body:

```javascript
// Middleware required!
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.post('/api/users', (req, res) => {
    // JSON body
    console.log(req.body);
    // { name: 'John', email: 'john@example.com' }
    
    const { name, email } = req.body;
});
```

### Parameters and Query:

```javascript
// URL: /users/123?include=posts&include=comments
app.get('/users/:id', (req, res) => {
    // Route parameters
    console.log(req.params);
    // { id: '123' }
    
    // Query string
    console.log(req.query);
    // { include: ['posts', 'comments'] }
});
```

### Cookies:

```javascript
const cookieParser = require('cookie-parser');
app.use(cookieParser());

app.get('/dashboard', (req, res) => {
    console.log(req.cookies);
    // { sessionId: 'abc123', preferences: 'dark' }
    
    console.log(req.signedCookies);
    // Signed cookies (if any)
});
```

### Session:

```javascript
const session = require('express-session');
app.use(session({ secret: 'key', resave: false, saveUninitialized: true }));

app.get('/profile', (req, res) => {
    console.log(req.session);
    // { userId: 123, views: 5 }
    
    req.session.views = (req.session.views || 0) + 1;
});
```

### Useful Methods:

```javascript
app.get('/api/data', (req, res) => {
    // Check if AJAX request
    console.log(req.xhr);        // true/false
    
    // Check content type
    console.log(req.is('json')); // 'json' or false
    console.log(req.is('html')); // 'html' or false
    
    // Check if fresh (caching)
    console.log(req.fresh);      // true if cache is valid
    console.log(req.stale);      // opposite of fresh
    
    // Check secure (HTTPS)
    console.log(req.secure);     // true if HTTPS
});
```

### Complete Example:

```javascript
app.post('/api/orders', (req, res) => {
    // Log request details
    console.log({
        method: req.method,
        path: req.path,
        params: req.params,
        query: req.query,
        body: req.body,
        headers: {
            contentType: req.get('content-type'),
            authorization: req.get('authorization')
        },
        ip: req.ip
    });
    
    res.json({ received: true });
});
```

### Best Practices:
- ✅ Body parse karne ke liye middleware use karo
- ✅ Headers case-insensitive access karo
- ✅ Validate all incoming data
- ✅ Use `req.ip` with trust proxy for real IP
- ❌ Don't trust `req.body` without validation

> 💡 **Tip**: Custom properties add kar sakte ho: `req.user = userData`

---

**[← Previous](./06-query-strings.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./08-response-object.md)**
