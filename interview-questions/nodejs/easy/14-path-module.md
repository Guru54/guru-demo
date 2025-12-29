# Question 14: path module kya hai aur kaise use karte hain?

## Answer

`path` module file paths handle karne ke liye use hota hai. Yeh cross-platform compatibility ensure karta hai (Windows vs Linux paths).

### Importing path Module:

```javascript
const path = require('path');
```

### Common Methods:

```javascript
// 1. path.join() - Paths combine karna
const fullPath = path.join('/home', 'user', 'docs', 'file.txt');
console.log(fullPath); // '/home/user/docs/file.txt'

const relativePath = path.join('folder', '..', 'other', 'file.txt');
console.log(relativePath); // 'other/file.txt'

// 2. path.resolve() - Absolute path banana
const absolute = path.resolve('folder', 'file.txt');
console.log(absolute); // '/current/working/dir/folder/file.txt'

// 3. path.basename() - Filename extract karna
console.log(path.basename('/home/user/file.txt')); // 'file.txt'
console.log(path.basename('/home/user/file.txt', '.txt')); // 'file'

// 4. path.dirname() - Directory name extract karna
console.log(path.dirname('/home/user/file.txt')); // '/home/user'

// 5. path.extname() - Extension extract karna
console.log(path.extname('file.txt')); // '.txt'
console.log(path.extname('file.config.json')); // '.json'
console.log(path.extname('file')); // ''

// 6. path.parse() - Path ko parts mein todna
const parsed = path.parse('/home/user/docs/file.txt');
console.log(parsed);
// {
//   root: '/',
//   dir: '/home/user/docs',
//   base: 'file.txt',
//   ext: '.txt',
//   name: 'file'
// }

// 7. path.format() - Parts se path banana
const formatted = path.format({
    dir: '/home/user',
    base: 'file.txt'
});
console.log(formatted); // '/home/user/file.txt'

// 8. path.isAbsolute() - Check if absolute path
console.log(path.isAbsolute('/home/user')); // true
console.log(path.isAbsolute('user/docs')); // false

// 9. path.relative() - Relative path nikalna
console.log(path.relative('/home/user/docs', '/home/user/pics'));
// '../pics'

// 10. path.normalize() - Path clean karna
console.log(path.normalize('/home//user/../user/./docs'));
// '/home/user/docs'
```

### Platform-specific Separators:

```javascript
console.log(path.sep);     // '/' on Linux, '\\' on Windows
console.log(path.delimiter); // ':' on Linux, ';' on Windows
```

### Practical Examples:

```javascript
const path = require('path');
const fs = require('fs');

// Static files directory
const publicDir = path.join(__dirname, 'public');

// Config file path
const configPath = path.resolve(__dirname, 'config', 'settings.json');

// Get all JavaScript files
const jsFiles = fs.readdirSync(__dirname)
    .filter(file => path.extname(file) === '.js');

// Create file path from user input (safe)
function safeFilePath(userInput) {
    const filename = path.basename(userInput); // Removes directory traversal
    return path.join(__dirname, 'uploads', filename);
}
```

### Best Practices:
- ✅ Always use `path.join()` instead of string concatenation
- ✅ Use `path.resolve()` for absolute paths
- ✅ Validate user input paths for security
- ❌ Hardcode path separators nahi use karo

> 💡 **Tip**: Cross-platform apps ke liye `path` module essential hai!

---

**[← Previous](./13-fs-module.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./15-error-handling.md)**
