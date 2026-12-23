---
title: Comptime
status: partial
---

# Comptime

`size(T)` and `align(T)` are compile-time builtins:

```jog
fn layout(): usize = size(Point) + align(Point)
```

`@test` marks test functions; `expect fn` / `actual fn` give per-platform coverage (see [Platforms](../platforms/)).

Design status: layout builtins and test selection work; `typeInfo` reflection is on the roadmap (no public API yet). User-defined `@Annotation` codegen stays after the current tip.
