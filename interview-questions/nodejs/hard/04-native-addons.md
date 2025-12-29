# Question 4: Native Addons aur N-API kya hai?

## Answer

Native addons C/C++ code ko Node.js se connect karne ka tarika hai. N-API stable ABI provide karta hai across Node.js versions.

### Why Native Addons?

- CPU-intensive operations
- Existing C/C++ libraries use karna
- System-level access
- Performance-critical code

### N-API vs Nan vs Raw V8:

| Approach | ABI Stable | Maintenance | Complexity |
|----------|-----------|-------------|------------|
| N-API | ✅ Yes | Low | Low |
| Nan | ❌ No | Medium | Medium |
| Raw V8 | ❌ No | High | High |

### Basic N-API Addon:

```cpp
// addon.c
#include <node_api.h>

// The function to expose
napi_value Add(napi_env env, napi_callback_info info) {
    napi_status status;
    size_t argc = 2;
    napi_value args[2];
    
    // Get arguments
    status = napi_get_cb_info(env, info, &argc, args, NULL, NULL);
    
    // Convert to C types
    double a, b;
    napi_get_value_double(env, args[0], &a);
    napi_get_value_double(env, args[1], &b);
    
    // Create result
    napi_value result;
    napi_create_double(env, a + b, &result);
    
    return result;
}

// Module initialization
napi_value Init(napi_env env, napi_value exports) {
    napi_status status;
    napi_value fn;
    
    // Create function
    status = napi_create_function(env, NULL, 0, Add, NULL, &fn);
    
    // Set as export
    status = napi_set_named_property(env, exports, "add", fn);
    
    return exports;
}

NAPI_MODULE(NODE_GYP_MODULE_NAME, Init)
```

### Building with node-gyp:

```python
# binding.gyp
{
    "targets": [
        {
            "target_name": "addon",
            "sources": ["addon.c"],
            "include_dirs": [
                "<!(node -p \"require('node-addon-api').include\")"
            ],
            "defines": ["NAPI_DISABLE_CPP_EXCEPTIONS"]
        }
    ]
}
```

```bash
# Install dependencies
npm install node-gyp node-addon-api

# Build
npx node-gyp configure
npx node-gyp build

# Or via npm scripts
npm run build
```

### Using node-addon-api (C++ wrapper):

```cpp
// addon.cpp
#include <napi.h>

Napi::Number Add(const Napi::CallbackInfo& info) {
    Napi::Env env = info.Env();
    
    if (info.Length() < 2) {
        Napi::TypeError::New(env, "Expected 2 arguments")
            .ThrowAsJavaScriptException();
        return Napi::Number();
    }
    
    double a = info[0].As<Napi::Number>().DoubleValue();
    double b = info[1].As<Napi::Number>().DoubleValue();
    
    return Napi::Number::New(env, a + b);
}

Napi::Object Init(Napi::Env env, Napi::Object exports) {
    exports.Set("add", Napi::Function::New(env, Add));
    return exports;
}

NODE_API_MODULE(addon, Init)
```

### Using the Addon:

```javascript
// index.js
const addon = require('./build/Release/addon');

console.log(addon.add(3, 5)); // 8
```

### Async Operations (Thread-safe):

```cpp
#include <napi.h>

class AsyncWorker : public Napi::AsyncWorker {
public:
    AsyncWorker(Napi::Function& callback, int data)
        : Napi::AsyncWorker(callback), data_(data), result_(0) {}
    
    // Runs in worker thread
    void Execute() override {
        // Heavy computation here
        for (int i = 0; i < data_; i++) {
            result_ += i;
        }
    }
    
    // Runs in main thread
    void OnOK() override {
        Napi::HandleScope scope(Env());
        Callback().Call({
            Env().Null(),
            Napi::Number::New(Env(), result_)
        });
    }

private:
    int data_;
    int result_;
};

Napi::Value CalculateAsync(const Napi::CallbackInfo& info) {
    int data = info[0].As<Napi::Number>().Int32Value();
    Napi::Function callback = info[1].As<Napi::Function>();
    
    AsyncWorker* worker = new AsyncWorker(callback, data);
    worker->Queue();
    
    return info.Env().Undefined();
}
```

### Thread-Safe Functions:

```cpp
#include <napi.h>

// For calling JS from any thread
Napi::ThreadSafeFunction tsfn;

void WorkerThread(int data) {
    auto callback = [](Napi::Env env, Napi::Function jsCallback, int* value) {
        jsCallback.Call({ Napi::Number::New(env, *value) });
        delete value;
    };
    
    int* value = new int(data);
    tsfn.BlockingCall(value, callback);
}

Napi::Value StartWorker(const Napi::CallbackInfo& info) {
    Napi::Function callback = info[0].As<Napi::Function>();
    
    tsfn = Napi::ThreadSafeFunction::New(
        info.Env(),
        callback,
        "Worker",
        0,
        1
    );
    
    std::thread(WorkerThread, 42).detach();
    
    return info.Env().Undefined();
}
```

### Prebuild for Distribution:

```json
// package.json
{
    "scripts": {
        "install": "prebuild-install || node-gyp rebuild",
        "prebuild": "prebuild --all"
    },
    "dependencies": {
        "prebuild-install": "^7.0.0"
    },
    "devDependencies": {
        "prebuild": "^11.0.0"
    }
}
```

### Best Practices:
- ✅ Use N-API for ABI stability
- ✅ Use node-addon-api for C++ convenience
- ✅ Use AsyncWorker for blocking operations
- ✅ Prebuild binaries for distribution
- ❌ Don't block main thread
- ❌ Avoid raw V8 APIs (unstable)

> 💡 **Tip**: WebAssembly consider karo simpler use cases ke liye - easier than native addons!

---

**[← Previous](./03-libuv-thread-pool.md)** | **[Back to Hard Questions](./README.md)** | **[Next →](./05-performance-optimization.md)**
