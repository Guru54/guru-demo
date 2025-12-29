# Question 15: OS module kya information provide karta hai?

## Answer

OS module system-level information provide karta hai jaise CPU, memory, network interfaces, etc.

### Basic System Information:

```javascript
const os = require('os');

// Platform and architecture
console.log('Platform:', os.platform());    // 'linux', 'darwin', 'win32'
console.log('Architecture:', os.arch());     // 'x64', 'arm64'
console.log('OS Type:', os.type());          // 'Linux', 'Darwin', 'Windows_NT'
console.log('OS Release:', os.release());    // '5.4.0-42-generic'
console.log('OS Version:', os.version());    // '#46-Ubuntu SMP...'
console.log('Hostname:', os.hostname());     // 'my-computer'

// Home and temp directories
console.log('Home Directory:', os.homedir()); // '/home/user'
console.log('Temp Directory:', os.tmpdir());  // '/tmp'
```

### CPU Information:

```javascript
const os = require('os');

// CPU details
const cpus = os.cpus();
console.log('CPU Count:', cpus.length);
console.log('CPU Model:', cpus[0].model);
console.log('CPU Speed:', cpus[0].speed, 'MHz');

// Detailed CPU info
cpus.forEach((cpu, index) => {
    console.log(`CPU ${index}:`, {
        model: cpu.model,
        speed: cpu.speed,
        times: cpu.times
    });
});

// CPU times (for load calculation)
function getCpuLoad() {
    const cpus = os.cpus();
    let totalIdle = 0, totalTick = 0;
    
    cpus.forEach(cpu => {
        for (const type in cpu.times) {
            totalTick += cpu.times[type];
        }
        totalIdle += cpu.times.idle;
    });
    
    return {
        idle: totalIdle / cpus.length,
        total: totalTick / cpus.length,
        usage: ((totalTick - totalIdle) / totalTick * 100).toFixed(2) + '%'
    };
}
```

### Memory Information:

```javascript
const os = require('os');

function formatBytes(bytes) {
    const gb = bytes / (1024 ** 3);
    return gb.toFixed(2) + ' GB';
}

console.log('Total Memory:', formatBytes(os.totalmem()));
console.log('Free Memory:', formatBytes(os.freemem()));
console.log('Used Memory:', formatBytes(os.totalmem() - os.freemem()));

// Memory usage percentage
const usedPercent = ((os.totalmem() - os.freemem()) / os.totalmem() * 100).toFixed(2);
console.log('Memory Usage:', usedPercent + '%');
```

### Network Interfaces:

```javascript
const os = require('os');

const networkInterfaces = os.networkInterfaces();

for (const [name, interfaces] of Object.entries(networkInterfaces)) {
    console.log(`\n${name}:`);
    interfaces.forEach(iface => {
        console.log(`  ${iface.family}: ${iface.address}`);
        console.log(`  MAC: ${iface.mac}`);
        console.log(`  Internal: ${iface.internal}`);
    });
}

// Get external IP
function getExternalIP() {
    const interfaces = os.networkInterfaces();
    for (const name of Object.keys(interfaces)) {
        for (const iface of interfaces[name]) {
            if (iface.family === 'IPv4' && !iface.internal) {
                return iface.address;
            }
        }
    }
    return '0.0.0.0';
}

console.log('External IP:', getExternalIP());
```

### User Information:

```javascript
const os = require('os');

const userInfo = os.userInfo();
console.log('Username:', userInfo.username);
console.log('Home:', userInfo.homedir);
console.log('Shell:', userInfo.shell);
console.log('UID:', userInfo.uid);
console.log('GID:', userInfo.gid);
```

### System Uptime:

```javascript
const os = require('os');

function formatUptime(seconds) {
    const days = Math.floor(seconds / 86400);
    const hours = Math.floor((seconds % 86400) / 3600);
    const mins = Math.floor((seconds % 3600) / 60);
    return `${days}d ${hours}h ${mins}m`;
}

console.log('System Uptime:', formatUptime(os.uptime()));
```

### System Monitor Example:

```javascript
const os = require('os');

function getSystemStats() {
    return {
        platform: os.platform(),
        arch: os.arch(),
        hostname: os.hostname(),
        cpuCount: os.cpus().length,
        cpuModel: os.cpus()[0].model,
        totalMemory: (os.totalmem() / 1024 ** 3).toFixed(2) + ' GB',
        freeMemory: (os.freemem() / 1024 ** 3).toFixed(2) + ' GB',
        memoryUsage: ((1 - os.freemem() / os.totalmem()) * 100).toFixed(2) + '%',
        uptime: formatUptime(os.uptime()),
        loadAverage: os.loadavg().map(l => l.toFixed(2))
    };
}

// Print stats every 5 seconds
setInterval(() => {
    console.clear();
    console.log('System Stats:', getSystemStats());
}, 5000);
```

### Best Practices:
- ✅ Cache static values (platform, arch)
- ✅ Format numbers for readability
- ✅ Use for monitoring dashboards
- ❌ Poll too frequently avoid karo

> 💡 **Tip**: `os.loadavg()` sirf Unix systems pe kaam karta hai!

---

**[← Previous](./14-file-watching.md)** | **[Back to Medium Questions](./README.md)** | **[Next →](./16-timers.md)**
