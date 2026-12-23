---
title: Syntax
status: partial
---

# Syntax

Declarations start with a keyword; types come after names. Newlines end statements when the last token can end an expression.

```jog
fn add(a: i32, b: i32): i32 {
    return a + b
}

fn square(x: i64): i64 = x * x
```

Visibility defaults to public; `private` / `private(package)` / `private(file)` narrow it.

## Expressions

`if` is an expression, so a small decision can be one line:

```jog
fn sign(x: i64): i64 = if x > 0 { 1 } else if x < 0 { -1 } else { 0 }
```

A lambda is a value; a call that takes the last lambda can put it outside the parentheses:

```jog
fn apply(x: i64, f: (i64) -> i64): i64 = f(x)

fn triple(n: i64): i64 = apply(n) { it * 3 }
```

Parameters can have defaults, and a call may name them — including inside a larger expression:

```jog
fn connect(host: str, port: i64 = 80, retries: i64 = 3): i64 = port + retries

fn connectCalls(): i64 = connect("db") + connect("db", 8080) + connect(host: "db", retries: 0)
```

## `when` on enums

`when` matches enum variants, with an `else` when the variants are not exhausted:

```jog
enum Ev {
    A
    B
}

fn withElse(e: Ev): i64 {
    return when e {
        A -> 1
        else -> 0
    }
}
```

A payload binds on the way in, so the arm body can use it. Type tests use `is`, in an expression or in `if`:

```jog
fn isA(e: Ev): bool = e is A

fn ifIs(e: Ev): i64 {
    if e is A {
        return 1
    }
    return 0
}
```

## Gaps on this build

`when` takes enum arms and `else` only. Integer and string literal arms, `in` ranges, `is T` arms, a subjectless `when { cond -> }`, nested patterns with literals (`Click(Pt(x: 0, y))`), `_` arms, and `Some(x)`/`None` arms on an optional all fail — the first five at parse time, the rest at lowering. Write a chain of `if` instead.

`sum += f(x)` where `f` is a lambda value fails with `assignment type mismatch`; `sum = sum + f(x)` works. Function values do not escape yet, so a lambda cannot be stored in a field and called later.