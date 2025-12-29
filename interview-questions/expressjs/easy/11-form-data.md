# Question 11: Form Data kaise handle karte hain?

## Answer

HTML forms se submit hone wala data URL-encoded format mein aata hai. Express ka built-in middleware isko parse karta hai.

### URL-encoded Data:

```javascript
const express = require('express');
const app = express();

// Parse URL-encoded bodies
app.use(express.urlencoded({ extended: true }));

app.post('/submit', (req, res) => {
    console.log(req.body);
    // { name: 'John', email: 'john@example.com' }
    
    res.json({ received: req.body });
});
```

### HTML Form:

```html
<form action="/submit" method="POST">
    <input type="text" name="name" placeholder="Name">
    <input type="email" name="email" placeholder="Email">
    <button type="submit">Submit</button>
</form>
```

### Extended Option:

```javascript
// extended: true - Uses qs library (supports nested objects)
app.use(express.urlencoded({ extended: true }));

// Supports: user[name]=John&user[email]=john@example.com
// Parses to: { user: { name: 'John', email: 'john@example.com' } }

// extended: false - Uses querystring library (flat only)
app.use(express.urlencoded({ extended: false }));
```

### File Upload (Multipart):

```javascript
const multer = require('multer');

// Memory storage
const upload = multer({ storage: multer.memoryStorage() });

// Disk storage
const diskStorage = multer.diskStorage({
    destination: (req, file, cb) => {
        cb(null, 'uploads/');
    },
    filename: (req, file, cb) => {
        const uniqueName = Date.now() + '-' + file.originalname;
        cb(null, uniqueName);
    }
});

const diskUpload = multer({ storage: diskStorage });

// Single file upload
app.post('/upload', upload.single('avatar'), (req, res) => {
    console.log(req.file);
    // {
    //   fieldname: 'avatar',
    //   originalname: 'photo.jpg',
    //   mimetype: 'image/jpeg',
    //   buffer: <Buffer ...>,
    //   size: 12345
    // }
    
    res.json({ file: req.file });
});

// Multiple files
app.post('/uploads', upload.array('photos', 5), (req, res) => {
    console.log(req.files); // Array of files
    res.json({ files: req.files });
});

// Multiple fields
app.post('/form', upload.fields([
    { name: 'avatar', maxCount: 1 },
    { name: 'gallery', maxCount: 5 }
]), (req, res) => {
    console.log(req.files.avatar);
    console.log(req.files.gallery);
    res.json({ files: req.files });
});
```

### File Upload HTML:

```html
<!-- Single file -->
<form action="/upload" method="POST" enctype="multipart/form-data">
    <input type="file" name="avatar">
    <button type="submit">Upload</button>
</form>

<!-- Multiple files -->
<form action="/uploads" method="POST" enctype="multipart/form-data">
    <input type="file" name="photos" multiple>
    <button type="submit">Upload</button>
</form>
```

### File Validation:

```javascript
const upload = multer({
    storage: multer.diskStorage({
        destination: 'uploads/',
        filename: (req, file, cb) => {
            cb(null, Date.now() + path.extname(file.originalname));
        }
    }),
    limits: {
        fileSize: 5 * 1024 * 1024 // 5MB
    },
    fileFilter: (req, file, cb) => {
        const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
        if (allowedTypes.includes(file.mimetype)) {
            cb(null, true);
        } else {
            cb(new Error('Invalid file type'), false);
        }
    }
});

app.post('/upload', upload.single('image'), (req, res) => {
    res.json({ file: req.file });
});

// Error handling
app.use((err, req, res, next) => {
    if (err instanceof multer.MulterError) {
        return res.status(400).json({ error: err.message });
    }
    next(err);
});
```

### Best Practices:
- ✅ Use `extended: true` for nested objects
- ✅ Validate file types and sizes
- ✅ Use unique filenames
- ✅ Store files outside project directory
- ❌ Don't trust file extensions
- ❌ Don't store sensitive files publicly

> 💡 **Tip**: Large files ke liye cloud storage (S3, GCS) use karo!

---

**[← Previous](./10-json-handling.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./12-use-vs-get.md)**
