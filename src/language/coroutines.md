---
title: Coroutines
---

# Coroutines

Stackful coroutines. On the Zig tip, native builds support both the older runtime-style entry points and the newer structured forms:

```jog
fn answer(): i64 {
    var v: i64 = 0
    scope {
        val task = go { 40 + 2 }
        v = task.join()
    }
    return v
}
```

```jog
fn worker(arg: *byte) {
    print("w1\n")
    yield()
    print("w2\n")
}
```

You can also use `go(fn, arg)`, `coro_drain()`, `Chan<T>`, and `select` on native targets. See [Tour](../../tour/) for the surface summary.

## Wasm note

On `--target wasm32-emscripten`, non-yielding `go` work is available today, but `yield` and channel park points still panic until the runtime can use Wasm stack-switching and/or JSPI.
