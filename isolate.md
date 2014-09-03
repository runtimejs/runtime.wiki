##Isolate

`Isolate` is an isolated V8 virtual machine instance. It has it's own heap and GC. There are no processes in a system. Isolates are used instead. Technically, all isolates run in a single address space.

Each program runs in its own isolate and can't directly access other isolates objects. To communicate, isolates can use [[RPC]] mechanism provided by the kernel.