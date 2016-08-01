# runtime and V8 flags

`runtime.js` reads configuration flags from the `runtime.json` file in the root package directory.

## Supported keys

**v8.flags** (string) - flags string to pass to V8 JavaScript engine

## Example

`runtime.json`

```
{
  "v8": {
    "flags": "--expose-wasm"
  }
}
```