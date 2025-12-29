# Question 10: process object kya hai Node.js mein?

## Answer

`process` ek global object hai jo current Node.js process ki information aur control provide karta hai. Yeh EventEmitter ka instance hai.

### Key Properties:

```javascript
// Process Information
console.log(process.pid);        // Process ID
console.log(process.ppid);       // Parent Process ID
console.log(process.version);    // Node.js version
console.log(process.versions);   // Dependencies versions
console.log(process.platform);   // OS platform (linux, win32, darwin)
console.log(process.arch);       // CPU architecture (x64, arm)
console.log(process.cwd());      // Current working directory
console.log(process.title);      // Process title
```

### Environment Variables:

```javascript
// Accessing environment variables
console.log(process.env.NODE_ENV);   // development/production
console.log(process.env.PORT);       // Port number
console.log(process.env.HOME);       // Home directory

// Setting environment variable
process.env.MY_VAR = 'my_value';

// Common usage
const port = process.env.PORT || 3000;
const isProduction = process.env.NODE_ENV === 'production';
```

### Command Line Arguments:

```javascript
// node app.js arg1 arg2 --name=value

console.log(process.argv);
// [
//   '/usr/bin/node',
//   '/path/to/app.js',
//   'arg1',
//   'arg2',
//   '--name=value'
// ]

// Extracting arguments
const args = process.argv.slice(2);
console.log(args); // ['arg1', 'arg2', '--name=value']
```

### Process Events:

```javascript
// Before exit
process.on('beforeExit', (code) => {
    console.log('Process beforeExit with code:', code);
});

// On exit
process.on('exit', (code) => {
    console.log('Process exit with code:', code);
    // Only synchronous code works here
});

// Uncaught exception
process.on('uncaughtException', (err) => {
    console.error('Uncaught Exception:', err);
    process.exit(1);
});

// Unhandled promise rejection
process.on('unhandledRejection', (reason, promise) => {
    console.error('Unhandled Rejection:', reason);
});
```

### Process Methods:

```javascript
// Exit process
process.exit(0);     // Success
process.exit(1);     // Error

// Memory usage
const memory = process.memoryUsage();
console.log(memory);
// {
//   rss: 4935680,        // Resident Set Size
//   heapTotal: 1826816,  // Total heap
//   heapUsed: 650472,    // Used heap
//   external: 49879      // C++ objects memory
// }

// CPU usage
const cpu = process.cpuUsage();
console.log(cpu);
// { user: 38579, system: 6986 }
```

### Best Practices:
- ✅ Graceful shutdown implement karo
- ✅ Environment variables use karo configuration ke liye
- ✅ Uncaught exceptions handle karo
- ❌ Direct `process.exit()` avoid karo production mein

> 💡 **Tip**: `process.env` se sensitive data (API keys, DB passwords) access karo!

---

**[← Previous](./09-dirname-filename.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./11-global-objects.md)**
