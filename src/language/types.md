---
title: Types
status: partial
---

# Types

Scalars, views, arrays, pointers, options, tuples, distinct types, plain enums — with limits around `when` patterns, function-call optionals, and some casts.

- Integers never convert implicitly: use `as`.
- `str` is a read-only byte view (`.ptr`, `.len`); `str ==` compares content.
- `*T?` optional pointers: `!!`, `?:`. Field paths with `!!` are tested (e.g. `head.next!!.value`); `Some(x)` / `None` arms in `when` are not on this tip.
- Distinct types: `type Celsius: f64` — convert with `as`.
- Plain enums work with `when`. **Enum payloads work too**, with destructuring in the arm:

```jog
enum Shape {
    Circle(r: f64)
    Empty
}

fn area(s: Shape): f64 {
    return when s {
        Circle(r) -> 3.0 * r * r
        Empty -> 0.0
    }
}
```

```jog
fn widen(a: i32): i64 = a as i64

type Celsius: f64
fn warm(c: Celsius): bool = c as f64 > 20.0
```

`when` takes enum arms plus `else`; integer / string / range / `is` arms are gaps on this tip.
