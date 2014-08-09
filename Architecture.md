### Runtime.JS system architecture layer diagram
<img src="http://runtimejs.org/img/runtimejs-arch.png" width="740" alt="img text" />

### Software isolation

All kernel components, device drivers and user applications execute in a single address space and unrestricted kernel mode (CPU ring 0). Protection and isolation are provided by software. Kernel uses builtin V8 engine to compile JavaScript into trusted native code. This guarantees only safe JavaScript code is actually executable.

Every program runs in it's own sandboxed context and uses limited set of resources.

### Multitasking

Runtime.JS uses global non-blocking event loop to dispatch tasks for the whole system. Each program runs in it's own instance of V8 virtual machine (V8 isolate). Preemption is supported by design (and by V8), but haven't been implemented yet.

### IPC

Kernel implements remote procedure call (RPC) mechanism for inter-process communication. Functions, ArrayBuffers and other objects are supported as RPC arguments.

ArrayBuffers are transferred by default, and it's impossible to share memory between programs. To send a copy of ArrayBuffer you need to clone it explicitly.