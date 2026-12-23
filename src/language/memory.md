---
title: Memory
status: partial
---

# Memory

Manual allocation through `mem.Allocator`. Containers take the allocator as a context on allocating methods — see [Contexts](../contexts/).

```jog
import std.mem

fn block(): usize {
    with (mem.heap()) {
        val (b, err) = mem.heap().alloc(16, 8)
        if err != null { return 0 }
        defer mem.heap().free(b)
        return b.len
    }
}
```

Spec helpers like free-standing `new` / `alloc` sugar are not all present — call allocator methods.

**Caveat:** `defer f(args)` where `f` is a free function **segfaults** on this tip; `defer method()` (for example `defer ar.release()`) works. Use method-form `defer` or explicit frees in smoke paths.
