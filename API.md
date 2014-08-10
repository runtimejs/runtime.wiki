The `isolate` and `kernel` are global objects every program can access.

## isolate

### isolate.data
Isolate data provided by parent isolate.

### isolate.env
Isolate environment provided by parent isolate (usually inherited).

### isolate.system
Isolate environment provided by kernel (system services).

### isolate.exit([value])
Exit isolate and return `value` or `undefined`.

### isolate.log([data], [...])
Write into isolate log. Note, `console.log` writes to `stdout` by default.

## kernel

### kernel.version()
Get kernel version.