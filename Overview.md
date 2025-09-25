# Overview

FFS is an **esoteric language** designed as a spiritual successor to [Brainfuck](https://esolangs.org/wiki/Brainfuck).

## Why FFS?

Brainfuck was fun but painful:
- No comments, no constants, no labels.
- Undefined behavior for EOF.
- Mismatched loops caused madness.
- Debugging was a nightmare.

FFS (For F*ck’s Sake) exists because:
- We wanted to keep the *tiny* instruction set.
- We wanted to **fix the annoyances**.
- We wanted a language that’s still funny but actually usable.

## Memory Model

- **Tape**: Array of unsigned bytes (`uint8_t`), default size 30,000.  
- **Pointer**: Starts at cell 0.  
- **Arithmetic**: Wraps (255→0, 0→255).  
- **Elastic mode**: Optional (`--elastic`) to grow tape to the right.  
- **Clamp**: Underflow at cell 0 clamps unless `--strict` is enabled.  

## Execution Model

- Source is parsed into instructions.  
- Matching loops (`[` and `]`) are validated at compile-time.  
- Input/Output uses stdin/stdout.  
- `EOF` is always defined as **255** (instead of undefined like in Brainfuck).  
