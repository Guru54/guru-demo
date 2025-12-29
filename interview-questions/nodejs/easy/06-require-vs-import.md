# Question 6: require() aur import statement mein kya difference hai?

## Answer

Node.js mein modules import karne ke do tarike hain - CommonJS (`require`) aur ES Modules (`import`). Dono ka syntax aur behavior different hai.

### CommonJS (require):

```javascript
// Importing
const express = require('express');
const { Router } = require('express');
const myModule = require('./myModule');

// Exporting
module.exports = { functionName, variableName };
module.exports.myFunction = () => {};
exports.myVar = 'value';
```

### ES Modules (import):

```javascript
// Importing
import express from 'express';
import { Router } from 'express';
import * as myModule from './myModule.js';
import myDefault, { named } from './module.js';

// Exporting
export const myVar = 'value';
export function myFunction() {}
export default myClass;
```

### Key Differences:

| Feature | require (CommonJS) | import (ES Modules) |
|---------|-------------------|---------------------|
| Loading | Synchronous | Asynchronous |
| Hoisting | No | Yes (imports hoisted) |
| Syntax | Dynamic | Static |
| File Extension | Optional | Required (.js) |
| Top-level await | No | Yes |
| Conditional Import | Yes | No (static) |

### Setup for ES Modules:

```json
// package.json
{
    "type": "module"  // Enable ES Modules
}
```

```javascript
// Or use .mjs extension
// myModule.mjs
export const greet = () => 'Hello';
```

### Dynamic Import (Both support):

```javascript
// ES Module dynamic import
const module = await import('./myModule.js');

// CommonJS dynamic require
const module = require('./myModule');
```

### Common Pitfalls:
- ❌ ES Modules mein file extension bhoolna
- ❌ Mixed syntax use karna (require + import same file mein)
- ✅ Project mein ek standard follow karo
- ✅ Modern projects mein ES Modules prefer karo

> 💡 **Tip**: Naye projects mein ES Modules use karo - yeh JavaScript ka future hai!

---

**[← Previous](./05-sync-vs-async.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./07-event-loop-basics.md)**
