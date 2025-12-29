# Question 4: Child Processes kya hain aur kaise use karte hain?

## Answer

Child Processes allow Node.js to spawn new processes. Heavy CPU tasks ke liye useful hai kyunki main thread block nahi hota.

### Four Methods to Create Child Processes:

### 1. exec() - Command with buffer output

```javascript
const { exec } = require('child_process');

exec('ls -la', (error, stdout, stderr) => {
    if (error) {
        console.error(`Error: ${error.message}`);
        return;
    }
    if (stderr) {
        console.error(`Stderr: ${stderr}`);
        return;
    }
    console.log(`Output: ${stdout}`);
});

// With options
exec('dir', { 
    cwd: '/home/user',
    env: { ...process.env, MY_VAR: 'value' },
    timeout: 5000,
    maxBuffer: 1024 * 1024 // 1MB
}, (error, stdout, stderr) => {
    console.log(stdout);
});

// Promise version
const util = require('util');
const execPromise = util.promisify(exec);

async function runCommand() {
    try {
        const { stdout, stderr } = await execPromise('ls -la');
        console.log(stdout);
    } catch (error) {
        console.error(error);
    }
}
```

### 2. spawn() - Streaming output

```javascript
const { spawn } = require('child_process');

// Better for large output
const ls = spawn('ls', ['-la', '/home']);

ls.stdout.on('data', (data) => {
    console.log(`stdout: ${data}`);
});

ls.stderr.on('data', (data) => {
    console.error(`stderr: ${data}`);
});

ls.on('close', (code) => {
    console.log(`Child process exited with code ${code}`);
});

ls.on('error', (error) => {
    console.error(`Error: ${error.message}`);
});

// Piping streams
const grep = spawn('grep', ['node']);
process.stdin.pipe(grep.stdin);
grep.stdout.pipe(process.stdout);
```

### 3. fork() - Node.js scripts

```javascript
// parent.js
const { fork } = require('child_process');

const child = fork('./child.js');

// Send message to child
child.send({ hello: 'from parent' });

// Receive message from child
child.on('message', (msg) => {
    console.log('Parent received:', msg);
});

child.on('exit', (code) => {
    console.log(`Child exited with code ${code}`);
});

// child.js
process.on('message', (msg) => {
    console.log('Child received:', msg);
    
    // Do heavy computation
    const result = heavyTask();
    
    // Send back to parent
    process.send({ result });
});

function heavyTask() {
    // CPU intensive work
    let sum = 0;
    for (let i = 0; i < 1e9; i++) {
        sum += i;
    }
    return sum;
}
```

### 4. execFile() - Execute file directly

```javascript
const { execFile } = require('child_process');

// More efficient than exec (no shell)
execFile('node', ['--version'], (error, stdout, stderr) => {
    if (error) {
        throw error;
    }
    console.log(stdout);
});

// Execute a script
execFile('./script.sh', ['arg1', 'arg2'], (error, stdout) => {
    console.log(stdout);
});
```

### Comparison:

| Method | Shell | Buffered | Use Case |
|--------|-------|----------|----------|
| exec | Yes | Yes | Simple commands |
| execFile | No | Yes | Execute files |
| spawn | No | No (stream) | Large output, long-running |
| fork | No | No (IPC) | Node.js child scripts |

### Best Practices:
- ✅ `spawn` use karo large output ke liye
- ✅ `fork` use karo CPU-intensive tasks ke liye
- ✅ Error handling properly karo
- ❌ `exec` avoid karo user input ke saath (command injection)

> 💡 **Tip**: CPU-intensive tasks ke liye Worker Threads bhi consider karo!

---

**[← Previous](./03-async-await-patterns.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./05-clustering.md)**
