# Question 9: Static files kaise serve karte hain Express mein?

## Answer

Static files (CSS, JavaScript, images) serve karne ke liye Express ka built-in `express.static()` middleware use hota hai.

### Basic Setup:

```javascript
const express = require('express');
const path = require('path');
const app = express();

// Serve static files from 'public' directory
app.use(express.static('public'));

// Now these files are accessible:
// public/css/style.css → http://localhost:3000/css/style.css
// public/js/app.js → http://localhost:3000/js/app.js
// public/images/logo.png → http://localhost:3000/images/logo.png
```

### With Virtual Path Prefix:

```javascript
// Files at /static/* URL
app.use('/static', express.static('public'));

// public/css/style.css → http://localhost:3000/static/css/style.css
// public/images/logo.png → http://localhost:3000/static/images/logo.png
```

### Absolute Path (Recommended):

```javascript
// Use __dirname for absolute path
app.use(express.static(path.join(__dirname, 'public')));

// With prefix
app.use('/static', express.static(path.join(__dirname, 'public')));
```

### Multiple Static Directories:

```javascript
// Express looks in order
app.use(express.static('public'));
app.use(express.static('files'));
app.use(express.static('uploads'));

// First match wins
```

### Options:

```javascript
app.use(express.static('public', {
    // Set browser cache max-age (1 day)
    maxAge: '1d',
    
    // Enable ETag
    etag: true,
    
    // Enable Last-Modified
    lastModified: true,
    
    // Default file for directories
    index: 'index.html',
    
    // Enable directory listing
    // (Not recommended for production)
    // Use serve-index package instead
    
    // Dot files handling
    dotfiles: 'ignore', // 'allow', 'deny', 'ignore'
    
    // Custom headers
    setHeaders: (res, path, stat) => {
        res.set('X-Served-By', 'Express');
    }
}));
```

### Directory Structure:

```
project/
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   ├── images/
│   │   └── logo.png
│   └── index.html
├── app.js
└── package.json
```

### HTML Referencing:

```html
<!-- In your HTML files -->
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <img src="/images/logo.png" alt="Logo">
    <script src="/js/app.js"></script>
</body>
</html>
```

### Serving SPAs:

```javascript
// Serve static files
app.use(express.static(path.join(__dirname, 'build')));

// Handle client-side routing
app.get('*', (req, res) => {
    res.sendFile(path.join(__dirname, 'build', 'index.html'));
});
```

### Best Practices:
- ✅ Use absolute paths with `__dirname`
- ✅ Set appropriate cache headers
- ✅ Use CDN in production
- ✅ Compress files (gzip)
- ❌ Don't serve node_modules directly
- ❌ Don't serve sensitive files

> 💡 **Tip**: Production mein nginx/CDN use karo static files ke liye!

---

**[← Previous](./08-response-object.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./10-json-handling.md)**
