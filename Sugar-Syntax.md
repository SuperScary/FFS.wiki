# Sugar Syntax

FFS includes “syntactic sugar” that compiles down to core ops.

## Repeat Counts

Append `xN` to repeat an op N times.

```ffs
+x10     # increment by 10
>x4      # move right 4
```

## Inline Constants

Set the current cell directly.

```ffs
=65      # set to ASCII 'A'
=0x41    # hex
=b1000001  # binary
```

## Labeled Loops

Readable loops with tags.

```ffs
[@count
  -       # do something
]@count
```

## Comments

- Line comment: `# this is ignored`
- Block comment:  
  ```ffs
  /* This is a
     multi-line comment */
  ```
