# Question 16: Express Generator kya hai aur kaise use karte hain?

## Answer

Express Generator ek command-line tool hai jo Express applications ka scaffolding create karta hai.

### Installation:

```bash
# Global install
npm install -g express-generator

# Or use npx (no install needed)
npx express-generator
```

### Basic Usage:

```bash
# Create app with default template (Jade/Pug)
express myapp

# With specific view engine
express --view=ejs myapp
express --view=hbs myapp    # Handlebars
express --view=pug myapp    # Pug

# No view engine (API only)
express --no-view myapp

# With CSS preprocessor
express --css=sass myapp
express --css=less myapp

# With git
express --git myapp
```

### Generated Structure:

```
myapp/
├── bin/
│   └── www              # Server entry point
├── public/
│   ├── images/
│   ├── javascripts/
│   └── stylesheets/
│       └── style.css
├── routes/
│   ├── index.js         # Home routes
│   └── users.js         # User routes
├── views/
│   ├── error.pug
│   ├── index.pug
│   └── layout.pug
├── app.js               # Express app setup
└── package.json
```

### Generated app.js:

```javascript
var createError = require('http-errors');
var express = require('express');
var path = require('path');
var cookieParser = require('cookie-parser');
var logger = require('morgan');

var indexRouter = require('./routes/index');
var usersRouter = require('./routes/users');

var app = express();

// View engine setup
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'pug');

// Middleware
app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());
app.use(express.static(path.join(__dirname, 'public')));

// Routes
app.use('/', indexRouter);
app.use('/users', usersRouter);

// 404 handler
app.use(function(req, res, next) {
    next(createError(404));
});

// Error handler
app.use(function(err, req, res, next) {
    res.locals.message = err.message;
    res.locals.error = req.app.get('env') === 'development' ? err : {};
    res.status(err.status || 500);
    res.render('error');
});

module.exports = app;
```

### Running Generated App:

```bash
cd myapp
npm install
npm start

# Development with debug
DEBUG=myapp:* npm start

# Or use nodemon
npm install -D nodemon
# Then: npx nodemon bin/www
```

### Customizing for API:

```bash
# Generate API-focused app
express --no-view --git myapi
cd myapi
npm install
```

```javascript
// Modify app.js for API
var express = require('express');
var path = require('path');
var cookieParser = require('cookie-parser');
var logger = require('morgan');
var cors = require('cors');

var indexRouter = require('./routes/index');
var usersRouter = require('./routes/users');

var app = express();

// Middleware
app.use(cors());
app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());

// Routes
app.use('/api', indexRouter);
app.use('/api/users', usersRouter);

// Error handler (JSON)
app.use(function(err, req, res, next) {
    res.status(err.status || 500).json({
        error: err.message
    });
});

module.exports = app;
```

### Modern Alternative:

```bash
# Many developers prefer manual setup or:
npx create-express-api myapi    # If available
# Or use NestJS CLI for enterprise apps
npx @nestjs/cli new myapp
```

### Best Practices:
- ✅ Use as starting point, customize as needed
- ✅ Remove unused view engine for APIs
- ✅ Add proper error handling
- ✅ Update dependencies after generation
- ❌ Don't blindly follow generated structure

> 💡 **Tip**: Generated code ko samjho aur apni needs ke according modify karo!

---

**[← Previous](./15-environment-variables.md)** | **[Back to Easy Questions](./README.md)** | **[Next →](./17-nodemon.md)**
