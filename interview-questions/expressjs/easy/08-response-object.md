# Question 8: Response Object (res) ke important methods explain karo.

## Answer

Response object (`res`) HTTP response bhejne ke liye use hota hai. Yeh various methods provide karta hai different types ke responses ke liye.

### Sending Responses:

```javascript
// Plain text
app.get('/text', (req, res) => {
    res.send('Hello World');
});

// JSON
app.get('/json', (req, res) => {
    res.json({ message: 'Hello', status: 'success' });
});

// HTML
app.get('/html', (req, res) => {
    res.send('<h1>Hello World</h1>');
});

// Send file
app.get('/file', (req, res) => {
    res.sendFile('/path/to/file.pdf');
});

// Download file
app.get('/download', (req, res) => {
    res.download('/path/to/file.pdf', 'report.pdf');
});
```

### Status Codes:

```javascript
// Set status
res.status(200).json({ data: 'OK' });
res.status(201).json({ created: true });
res.status(400).json({ error: 'Bad Request' });
res.status(404).json({ error: 'Not Found' });
res.status(500).json({ error: 'Server Error' });

// Status with send
res.sendStatus(200); // Sends 'OK'
res.sendStatus(404); // Sends 'Not Found'
res.sendStatus(500); // Sends 'Internal Server Error'
```

### Headers:

```javascript
// Set single header
res.set('Content-Type', 'application/json');
res.set('X-Custom-Header', 'value');

// Set multiple headers
res.set({
    'Content-Type': 'application/json',
    'X-Custom-Header': 'value',
    'Cache-Control': 'no-store'
});

// Append to header
res.append('Set-Cookie', 'foo=bar');
res.append('Set-Cookie', 'baz=qux');

// Get header value
const type = res.get('Content-Type');
```

### Cookies:

```javascript
// Set cookie
res.cookie('name', 'value');

// Cookie with options
res.cookie('session', 'abc123', {
    maxAge: 900000,      // 15 minutes
    httpOnly: true,       // No JS access
    secure: true,         // HTTPS only
    sameSite: 'strict',   // CSRF protection
    domain: '.example.com',
    path: '/'
});

// Signed cookie
res.cookie('user', 'john', { signed: true });

// Clear cookie
res.clearCookie('name');
res.clearCookie('session', { path: '/admin' });
```

### Redirects:

```javascript
// Basic redirect
res.redirect('/login');

// With status code
res.redirect(301, '/new-url');  // Permanent
res.redirect(302, '/temp-url'); // Temporary (default)

// Redirect back
res.redirect('back');

// External redirect
res.redirect('https://google.com');
```

### Rendering Views:

```javascript
// Set view engine
app.set('view engine', 'ejs');
app.set('views', './views');

// Render template
app.get('/profile', (req, res) => {
    res.render('profile', {
        name: 'John',
        email: 'john@example.com'
    });
});
```

### Response Methods Summary:

| Method | Description |
|--------|-------------|
| `res.send()` | Send response (auto content-type) |
| `res.json()` | Send JSON response |
| `res.sendFile()` | Send file |
| `res.download()` | Prompt file download |
| `res.redirect()` | Redirect to URL |
| `res.render()` | Render template |
| `res.status()` | Set status code |
| `res.set()` | Set headers |
| `res.cookie()` | Set cookie |
| `res.end()` | End response |

### Chaining Methods:

```javascript
app.get('/api/data', (req, res) => {
    res
        .status(200)
        .set('Cache-Control', 'no-store')
        .cookie('visited', 'true')
        .json({ data: 'Hello' });
});
```

### Best Practices:
- ✅ Always set appropriate status code
- ✅ Use `res.json()` for API responses
- ✅ Set security headers
- ✅ Use httpOnly for sensitive cookies
- ❌ Don't send response twice

> 💡 **Tip**: Response ke baad code execute hota hai but response nahi jaata - early return karo!

---

**[← Previous](./07-request-object.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./09-static-files.md)**
