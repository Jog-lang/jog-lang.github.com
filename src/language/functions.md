---
title: Functions
status: partial
---

# Functions

```jog
fn add(a: i32, b: i32): i32 {
    return a + b
}

fn square(x: i64): i64 = x * x

fn divmod(a: i64, b: i64): (i64, i64) {
    return a / b, a % b
}
```

Packs: `fn sum(...i64: xs): i64`.

## Lambdas

Function values, expression / block bodies, and trailing lambdas:

```jog
fn apply(x: i64, f: (i64) -> i64): i64 = f(x)

fn lambdas(): i64 {
    val double = (x: i64) -> { x * 2 }
    val inc = (x: i64): i64 -> x + 1
    var sum: i64 = 0
    repeat(3) { i -> sum += i }
    repeat(2) { sum += it }
    twiceDo { sum += 100 }
    return apply(5, double) + apply(5, inc) + sum + apply(1) { it * 7 }
}
```

## Named and default arguments

```jog
fn connect(host: str, port: i64 = 80, retries: i64 = 3): i64 = port + retries
```

`connect("db")` fills the defaults; `connect("db", 8080)` overrides `port` positionally; `connect(host: "db", retries: 0)` names the rest.

## Gaps on this build

- `sum += f(x)` where `f` is a lambda value fails with `assignment type mismatch`; write `sum = sum + f(x)`.
- Function values do not escape yet — a lambda cannot be stored in a field and called later.
