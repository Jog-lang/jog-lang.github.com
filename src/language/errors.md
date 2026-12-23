---
title: Errors
status: partial
---

# Errors

Design: fallible functions return an optional error as the last result; sentinel errors compare by identity.

On this tip, sentinel errors with **concrete optional-pointer returns** work end to end:

```jog
struct NotFound {
    tag: u8
}

fn NotFound.message(): str = "not found"

var notFound: NotFound

val ErrNotFound = &notFound

fn lookup(key: i64): (i64, *NotFound?) {
    if key == 1 {
        return 42, null
    }
    return 0, ErrNotFound
}
```

Callers test `err != null`, compare identity (`err == ErrNotFound`), and propagate:

```jog
fn twice(key: i64): (i64, *NotFound?) {
    val (v, err) = lookup(key)
    if err != null {
        return 0, err
    }
    return v * 2, null
}
```

`errdefer` fires when the function returns a non-null last result, and the allocator arrives as a context:

```jog
fn build(fail: bool): (bytes, *NotFound?) with (a: mem.Allocator) {
    val (buf, err) = a.alloc(16, 1)
    if err != null {
        return bytes(), ErrNotFound
    }
    errdefer {
        a.free(buf)
        released += 1
    }
    if fail {
        return bytes(), ErrNotFound
    }
    return buf, null
}
```

Call it with an explicit allocator: `build(false) with (mem.heap())`.

## Gaps on this build

- `error?` (universe interface) returns arrive **null** at the caller — use concrete `*T?` returns.
- `!!` on a val-bound **function-call** result is a check error; null-check, then use the value (field paths with `!!` are fine).
- `defer f(args)` with a free function **segfaults** on this tip; `defer method()` works (see [Memory](../memory/)).
- There is no `try` / `?` propagation sugar on this tip.
