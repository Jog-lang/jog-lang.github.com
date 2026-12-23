---
title: Contexts
status: partial
---

# Contexts

A context is a parameter the caller does not write. The function declares it, and the compiler finds a value of the right **type** in the caller's scope — then passes it behind the scenes, like a hidden argument.

That keeps a signature honest about what a function needs without threading an allocator through every layer of code. Allocation is the main use: code that allocates declares `with (a: mem.Allocator)`, and each caller decides which allocator runs, without the signature changing.

## Declaring a context

Put `with (name: Type)` after the parameter list. The name is an ordinary value of that type for the rest of the body.

```jog
import std.mem

fn copyText(s: str): str with (a: mem.Allocator) {
    val (raw, err) = a.alloc(s.len, align(u8))
    if err != null {
        panic("out of memory")
    }
    for i in 0 as usize..s.len {
        raw.ptr[i] = s.ptr[i]
    }
    return raw                         // bytes converts to str (const bytes)
}
```

`a.alloc` returns the block and an error, so the two have to be destructured. The loop copies the bytes because `bytes` is a raw buffer: `raw.ptr[i] = s.ptr[i]` moves one `u8` at a time. Returning `raw` converts the block to a `str` without copying, which is why the caller owns it.

`mem.Allocator` is an interface with `alloc(size, align)`, `resize(b, size)` and `free(b)`. A type needs those methods to be usable as a context value.

## Providing a context

Three ways, in order of how often they are the right choice.

**A `with (value) { … }` block** — everything inside sees that value as its `Allocator`.

```jog
// A `with (value)` block provides a context to everything inside it.
fn heapBlock(): usize {
    var n: usize = 0
    with (mem.heap()) {
        val s = copyText("hey")
        n = s.len
        var block = bytes()
        block.ptr = s.ptr as *u8
        block.len = s.len
        mem.heap().free(block)
    }
    return n
}
```

`copyText` is called with no allocator argument — the block supplies it. The same block also lets the free happen without repeating the allocator, since `mem.heap()` is in scope either way.

**A per-call `with (value)`** — one call, nothing else.

```jog
// A context can also be given at a single call.
fn explicitDemo(): usize {
    val s = copyText("abc") with (mem.heap())
    val n = s.len
    var block = bytes()
    block.ptr = s.ptr as *u8
    block.len = s.len
    mem.heap().free(block)
    return n
}
```

This is the form to reach for at a boundary — `main`, a test, a callback — where you want the choice visible but not scoped.

**A function's own context flows down.** If `heapBlock` had declared `with (a: mem.Allocator)`, the `copyText` call inside it would inherit that `a` without any `with`. That is why private helpers rarely declare an allocator twice.

## Arenas

An arena satisfies `Allocator` and hands out blocks from one slab; `free` does nothing and `release` drops the whole slab at once. That is the right shape for a job with many small allocations and one exit.

```jog
import std.arena

// An arena is an Allocator too: free is a no-op, release drops everything.
fn arenaDemo(): usize {
    var ar = arena.init(0)
    defer ar.release()
    var n: usize = 0
    with (&ar) {
        val (b, err) = ar.alloc(16, 1)
        if err != null {
            return 0
        }
        n = b.len
    }
    return n
}
```

`defer ar.release()` is a method call, which is the form `defer` supports here. The `with (&ar)` block makes `&ar` the ambient allocator, so a callee that declares `with (a: mem.Allocator)` picks the arena up without being told.

## How resolution works

The language-level rules, which the implementation is still catching up on:

- **By type.** The value in scope whose type satisfies the declared context type is passed. Two `Allocator`s in the same scope make the call ambiguous rather than picking one.
- **Innermost wins.** A `with` block nearer the call shadows one further out.
- **Down, not up.** A function's context parameters are available to the calls it makes; a callee cannot push a context back to its caller.
- **Inference for private code.** Public functions must declare their contexts, because callers need to know what they will be asked for. Private functions and lambdas may let the compiler infer them.

These are specified but not all enforced on this build — in particular, ambiguity is not always reported.

## What is missing on this build

**`context name = value` does not build.** The binding form is specified and looks like this:

```jog
fn bindingDemo(): usize {
    context heap = mem.heap()          // not lowered yet
    return needsAlloc()
}
```

The compiler rejects it with `unknown name 'context'` at lowering. Use a `with (value) { … }` block, or pass at the call.

**`main` does not get the runtime defaults.** The design says `main` starts with an allocator, an error allocator, a scope and a logger. On this build it does not, so allocating code called from `main` fails with `lowerFn body fail main: UnknownName` unless the call says so:

```jog
fn main() {
    val s = copyText("abc") with (mem.heap())
    print(s)
    go with (mem.heap()) {
        // a coroutine needs an allocator for its stack
    }
}
```

Write `with (mem.heap())` explicitly in `main`, and `go with (mem.heap()) { … }` for a coroutine there.

**`error?` results do not survive a call.** A function with a `with` clause that returns `error?`, single or in a tuple, arrives at the caller as `null` on the failure path; `errdefer` still fires inside the callee. Return a concrete optional pointer to a sentinel instead — see [Errors](../errors/).

## Std containers

Std containers take the allocator as a context on the methods that allocate, never as a field. A `list.List<T>` has a zero value of "empty" that needs no allocation; the first `push` is what asks for an `Allocator`. So a function that builds and returns a container declares `with (a: mem.Allocator)` once, and every `push` / `append` / `free` below it uses that same value. `get`, `len` and iteration never allocate, and take nothing.

## See also

- [Errors](../errors/) — sentinels, `defer`, `errdefer`
- [Memory](../memory/) — what an allocator has to provide
- [Coroutines](../coroutines/) — `go with (alloc)` and context inheritance