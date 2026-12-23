---
title: Structs
status: works-in-v1
---

# Structs

C layout, methods outside the type, pointer receivers for mutation.

```jog
struct Point {
    x: i64
    y: i64
}

fn Point.len2(): i64 = self.x * self.x + self.y * self.y

fn *Point.move(dx: i64, dy: i64) {
    self.x += dx
    self.y += dy
}
```

## Embedding

```jog
struct Entity {
    id: i64
}

fn Entity.describe(): i64 = self.id * 10

struct Player {
    Entity
    hp: i64
}

fn promoted(): i64 {
    var p = Player()
    p.id = 7
    p.hp = 9
    return p.id + p.describe() + p.hp
}
```

`p.id` reads and writes the promoted field directly. On this tip, build the value with the zero value plus promoted-field assignment; a struct literal that names the embedded field does not lower yet.

## Pointers

```jog
fn pointers(): i64 {
    var c = Counter()
    hit(&c)
    hit(&c)
    return c.hits
}
```

Mutate through `*T` receiver methods; assigning a field through a `val p = &c` handle is limited on this tip.
