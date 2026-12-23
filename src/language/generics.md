---
title: Generics
status: works-in-v1
---

# Generics

```jog
import std.cmp

fn maxOf<T: cmp.Ordered>(a: T, b: T): T {
    if a > b {
        return a
    }
    return b
}

struct Pair<A, B> {
    first: A
    second: B
}

fn Pair<A, B>.swap(): Pair<B, A> =
    Pair<B, A>(first: self.second, second: self.first)

fn pairs(): i64 {
    val start = Pair<i64, i64>(first: 1, second: 2)
    val back = start.swap().swap()
    return back.first + maxOf(3, 7)
}
```

User `op<=>` / `op==` methods still do not always make operators apply for constraints — stick to types that already satisfy `Ordered` / `Comparable`.
