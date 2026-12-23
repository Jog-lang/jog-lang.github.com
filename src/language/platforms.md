---
title: Platforms
status: works-in-v1
---

# Platforms

`expect fn` in a core file; `actual fn` in `*.windows.jog` / `*.linux.jog` / `*.macos.jog` / `*.posix.jog`.

```jog
expect fn platform_name(): str
```

```jog
actual fn platform_name(): str = "posix"
```

`jog.mod` may list `targets windows linux macos` for coverage. The example suite tests `platform_name().len == 5`.
