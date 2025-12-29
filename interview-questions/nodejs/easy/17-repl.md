# Question 17: REPL kya hai Node.js mein?

## Answer

REPL stands for **R**ead-**E**val-**P**rint-**L**oop. Yeh ek interactive programming environment hai jahan aap JavaScript code directly execute kar sakte ho.

### Starting REPL:

```bash
# Terminal mein
node

# REPL prompt dikhega
>
```

### Basic REPL Usage:

```javascript
> 2 + 2
4

> const name = 'Node.js'
undefined

> console.log(`Hello ${name}`)
Hello Node.js
undefined

> Math.random()
0.7234567891234567

> const arr = [1, 2, 3, 4, 5]
undefined

> arr.map(x => x * 2)
[ 2, 4, 6, 8, 10 ]
```

### REPL Special Commands:

```javascript
> .help    // Show all REPL commands
> .break   // Exit multi-line expression
> .clear   // Clear context (reset)
> .editor  // Enter editor mode
> .exit    // Exit REPL
> .load    // Load JS file into REPL
> .save    // Save REPL session to file
```

### Multi-line Expressions:

```javascript
> function greet(name) {
... return `Hello, ${name}!`;
... }
undefined

> greet('World')
'Hello, World!'

// Using .editor for longer code
> .editor
// Entering editor mode (^D to finish, ^C to cancel)
function calculateSum(arr) {
    return arr.reduce((sum, num) => sum + num, 0);
}
// Press Ctrl+D to execute

> calculateSum([1, 2, 3, 4, 5])
15
```

### Using Modules in REPL:

```javascript
> const fs = require('fs')
undefined

> fs.readdirSync('.')
[ 'file1.js', 'file2.txt', 'node_modules' ]

> const _ = require('lodash')
undefined

> _.chunk([1, 2, 3, 4, 5], 2)
[ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]
```

### Special Variables:

```javascript
> 5 + 5
10

> _    // Underscore holds last result
10

> _ * 2
20
```

### Custom REPL (Programmatic):

```javascript
const repl = require('repl');

// Start custom REPL
const myRepl = repl.start({
    prompt: 'MyApp > ',
    useColors: true
});

// Add custom commands
myRepl.context.greet = (name) => `Hello, ${name}!`;
myRepl.context.db = require('./database');
```

### REPL Use Cases:
- Quick code testing
- Learning JavaScript
- Debugging
- Database queries (with drivers loaded)
- API testing

### Best Practices:
- ✅ Use REPL for quick experiments
- ✅ Load your modules with `.load`
- ✅ Save useful sessions with `.save`
- ✅ Custom REPL banaao for your app

> 💡 **Tip**: REPL mein async/await directly use kar sakte ho (Node 10+)!

---

**[← Previous](./16-environment-variables.md)** | **[Back to Easy Questions](./README.md)**
