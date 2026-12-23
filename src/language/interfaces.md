---
title: Interfaces
status: partial
---

# Interfaces

Structural interfaces: a value matches if it has the required methods (and fields when specified).

```jog
interface Named {
    fn greet(): str
}

fn nameOf(n: Named): str = n.greet()
```

`str`-returning interface methods work (see `NotFound.message()` in [Errors](../errors/)).

## Gaps on this build

`when`-`is` arms are not on this tip — use `e is A` in `if` or expressions instead (see [Types](../types/)).
