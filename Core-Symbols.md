# Core Symbols

FFS has **10 core symbols** (Brainfuck had 8).

| Symbol | Meaning | Example |
|--------|---------|---------|
| `>` | Move pointer right | `>x3` → move right 3 cells |
| `<` | Move pointer left | `<` |
| `+` | Increment cell (wraps at 255) | `+x5` → add 5 |
| `-` | Decrement cell (wraps at 0) | `-` |
| `.` | Output current cell as byte | `=65 .` → prints `A` |
| `,` | Read one byte into cell (`EOF` = 255) | `, ?` → read and scrub EOF |
| `[` | Jump forward if cell == 0 | `[@loop ... ]@loop` |
| `]` | Jump back if cell != 0 | closes loop |
| `?` | Zero-if-EOF (cell=255 → 0) | `, ?` |
| `!` | Debug (prints pointer index and cells) | `!` |

---

### Example: Debug
```ffs
=5 ! > =10 !
```

Might print to stderr:
```
! ptr=0 cells=[5 0 0 0 0 0 0 0]
! ptr=1 cells=[0 10 0 0 0 0 0 0]
```
