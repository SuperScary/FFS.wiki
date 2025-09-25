# Reference

## Grammar (EBNF)

```
program     := { stmt }
stmt        := op [repeat] | const | labeled | comment
op          := ">" | "<" | "+" | "-" | "." | "," | "[" | "]" | "?" | "!"
repeat      := "x" number
const       := "=" number
labeled     := "[@" ident | "]@" ident
comment     := "#" { until EOL } | "/*" ... "*/"
```

## Runtime Options

- `--cells N` → set tape length (default 30000)  
- `--elastic` → grow tape to the right  
- `--strict` → error on pointer under/overflow  
- `--dbg N` → cells printed by `!` (default 8)  
- `--trace` → dump every executed op  

## Errors

- **Compile-time**: unmatched loops, bad labels, invalid numbers.  
- **Runtime**: pointer underflow (strict), overflow (strict), file I/O errors.  
