---
title: Examples
---

# Examples

Curated snippets that match the Zig tip (`jog` 0.2.x-v2). Copy into a module with `root main.jog` and run `jog test` or `jog build`.

## Hello

```jog
fn main() {
    print("Hello from Jog!\n")
}
```

`jog.mod`:

```
module hello
root main.jog
```

## Basics

```jog
fn add(a: i32, b: i32): i32 {
    return a + b
}

fn square(x: i64): i64 = x * x

fn sumTo(n: i64): i64 {
    var total: i64 = 0
    for i in 0..n {
        total += i
    }
    return total
}

fn sign(x: i64): i64 {
    if x > 0 { return 1 }
    if x < 0 { return -1 }
    return 0
}
```

## Types and structs

```jog
fn widen(a: i32): i64 = a as i64

struct Point {
    x: i64
    y: i64
}

fn Point.len2(): i64 = self.x * self.x + self.y * self.y

enum Color {
    Red
    Green
    Blue
}

fn colorCode(c: Color): i64 {
    return when c {
        Red -> 1
        Green -> 2
        Blue -> 3
    }
}
```

## Contexts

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
    return raw
}
```

Provide an allocator with a `with` block, and per-call: `copyText("abc") with (mem.heap())`.

An `Arena` is an allocator too; `release` drops everything:

```jog
import std.arena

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

See [Contexts](../language/contexts/).

## Generics

```jog
import std.cmp

fn maxOf<T: cmp.Ordered>(a: T, b: T): T {
    if a > b { return a }
    return b
}
```

## Coroutines

```jog
import std.mem

fn worker(arg: *byte) {
    print("w1\n")
    yield()
    print("w2\n")
}

fn runWorkers() {
    go(worker, null)
    coro_drain()
}
```

`scope` waits for every child before it returns:

```jog
var ran: i64 = 0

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

`select` runs one arm — `timeout(ms)` and `default` work on this tip; channel send/recv handoff is not dependable yet, so no channel pipeline is shown here (see [Coroutines](../language/coroutines/)):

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
```

## Lambdas

```jog
fn apply(x: i64, f: (i64) -> i64): i64 = f(x)

fn repeat(n: i64, body: (i64) -> ()) {
    for i in 0..n {
        body(i)
    }
}

fn twiceDo(body: () -> ()) {
    body()
    body()
}

fn lambdas(): i64 {
    val double = (x: i64) -> { x * 2 }
    val inc = (x: i64): i64 -> x + 1
    var sum: i64 = 0
    repeat(3) { i -> sum += i }
    repeat(2) { sum += it }
    twiceDo { sum += 100 }
    return apply(5, double) + apply(5, inc) + sum + apply(1) { it * 7 }
}

fn connect(host: str, port: i64 = 80, retries: i64 = 3): i64 = port + retries
```

A call whose final argument is a lambda can put it outside the parentheses (`apply(1) { it * 7 }`); `it` names the single parameter.

## C interop

```jog
type c_int = i32
type c_char = i8

extern {
    fn abs(n: c_int): c_int
    fn puts(s: *const c_char): c_int
}

fn cAbs(n: i32): i32 = abs(n)

fn cHello() {
    val _ = puts(c"hello from C")
}
```

## Tests

```jog
import std.testing

@test
fn packsWork() with (t: testing.Testing) {
    t.expect(1 + 1 == 2)
}
```

See [Getting started](../getting-started/) and [Tour](../tour/).
