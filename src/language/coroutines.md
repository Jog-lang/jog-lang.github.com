---
title: Coroutines
status: partial
---

# Coroutines

Jog coroutines are **stackful**: each one has its own stack, a coroutine is just a function that does not run to completion before returning, and any function may suspend. There is no `async`/`await`, no future type, and no split between "async functions" and ordinary ones.

Two things follow from that. You can call any existing function from a coroutine, and a coroutine may block in the middle of a normal loop. The cost is one stack per coroutine, which is why starting one asks for an `Allocator`.

Compare Go, where a goroutine is scheduled by the runtime across OS threads, and Kotlin, where `suspend` colours a function and the compiler rewrites it into a state machine. Jog takes the Go shape (stacks, channels, `select`) and the coroutine is the unit of scheduling.

## Starting one: the runtime form

`go(fn, arg)` starts `fn(arg)` as a coroutine and returns at once. `yield()` gives the scheduler a chance to run somebody else. `coro_drain()` runs until every coroutine started this way has finished.

```jog
fn worker(arg: *byte) {
    print("w1\n")
    yield()
    print("w2\n")
}

fn runWorkers() {
    go(worker, null)
    coro_drain()                       // run until the worker finishes
}
```

`worker` prints `w1`, suspends at `yield`, and finishes when the scheduler resumes it. The argument is a single pointer — pass a struct pointer when more is needed.

This form is the most predictable thing in the section: it starts no scope, allocates no channel, and only needs the stack allocator.

## Starting one: the structured form

`scope { … }` opens a region. `go { … }` inside it starts a coroutine that belongs to the scope, and `scope` does not return until every child has finished.

```jog
var ran: i64 = 0

// `scope` waits for every child before it returns.
fn scopeDemo(): i64 {
    ran = 0
    scope {
        go with (mem.heap()) {
            ran = 1
        }
    }
    return ran
}
```

`scopeDemo` always returns 1: the child runs inside the scope, and the scope waits. The `with (mem.heap())` supplies the allocator for the child's stack — a `go` block cannot start without one in scope, and that includes `main`.

That is the whole of structured concurrency as it works on this build: a region that waits. The design goes further — a failing child cancels its siblings and the scope reports the first error — but do not depend on that yet.

## Waiting for a result

`go` returns a `Task<T>`, and `join()` is meant to give you the value. It does not work here:

```jog
// Not usable on this build (see below).
var v: i64 = 0
scope {
    val task = go with (mem.heap()) { 40 + 2 }
    v = task.join()
}
```

Assigning the result fails with `assignment type mismatch`, and `return task.join()` compiles but returns a wrong value. Until that is fixed, two shapes do work: let the child write a value that the scope has joined (as `scopeDemo` does), or use `go(fn, arg)` with `coro_drain()` and communicate through a global.

## select

`select` waits on several channel operations and runs the arm that is ready first. Two arms are dependable here: a timeout and a default.

```jog
fn selectTimeout(): i64 {
    var got: i64 = 0
    scope {
        select {
            timeout(1) { got = 99 }
        }
    }
    return got
}

fn selectDefault(): i64 {
    var got: i64 = 0
    scope {
        val ch = Chan<i64>.init(0) with (mem.heap())
        select {
            recv(ch) { v -> got = v }
            default { got = 5 }
        }
    }
    return got
}
```

`timeout(ms)` takes milliseconds; `selectTimeout` returns 99 after about one. `default` runs when no other arm can proceed, so `selectDefault` takes the `default` arm and returns 5 — the unbuffered channel has no sender and `default` makes the `recv` non-blocking.

The four arm forms are `recv(ch) { v -> … }`, `send(ch, v) { … }`, `timeout(ms) { … }` and `default { … }`. Only the last two avoid a producer/consumer handoff, which is why only they appear above.

## Channels are not dependable yet

`Chan<T>` exists: `Chan<i64>.init(capacity)` allocates with a context allocator, `send` and `recv` move values, `close` ends the stream, `for v in ch` drains until close, and `recv()` returns the value with an error.

Creating a channel and closing it are fine. **Handing a value from one coroutine to another is not.** In a ten-iteration producer/consumer test run as ten separate programs, four runs failed: two hung partway through and two read a value that was not the one sent. That is far too often to build on.

```jog
// The API shape. Do not rely on the handoff on this build.
scope {
    val ch = Chan<i64>.init(4) with (mem.heap())
    go with (mem.heap()) {
        ch.send(1)
        ch.send(2)
        ch.close()
    }
    for v in ch {
        // may hang, or may see fewer values than were sent
    }
}
```

Treat a channel pipeline as a design sketch until this is fixed. For real work on this build, use `go(fn, arg)` with `coro_drain()`, or `scope` plus a global that the scope has joined — both are exercises in the sections above, and both are stable.

## Contexts at launch

A coroutine carries the contexts it was started with. `go with (mem.heap()) { … }` sets the allocator for the child's stack and for allocating calls inside its body; a `with (value) { … }` block around the `go` does the same for block form.

The design also says a child inherits the contexts of its scope unless it overrides them, so a `go` inside a function that declares `with (a: mem.Allocator)` needs no `with` of its own. Do not count on that yet: write `go with (…)` explicitly, and see [Contexts](../contexts/) for how a context is matched and where it comes from.

## The scheduler

This build runs coroutines on one OS thread, switching at suspension points: `send`, `recv`, `sleep(ms)`, `timeout`, and `yield()`. A coroutine that computes for a long time without reaching one of those points keeps the thread, so put a `yield()` in the body of a long loop.

Nothing is preempted. That also means a data race between coroutines is impossible here — but it is not a promise the language makes, so do not build on it as a guarantee.

The Zig-hosted runtime also provides M:N dispatcher pools (`dispatcher_pool`, `dispatcher_single`), which multiplex coroutines over several OS threads. `@threadLocal var` is per OS worker, not per coroutine. In the browser the target is run-to-completion scheduling with no yielding between JavaScript turns, so a `go` there behaves like a deferred call rather than a coroutine. Neither of those is exercised by the examples yet.

## See also

- [Contexts](../contexts/) — the allocator a `go` needs
- [Errors](../errors/) — `error?`, `defer`, `errdefer`, and the `Task` failure path
- [Memory](../memory/) — stacks are allocations too
