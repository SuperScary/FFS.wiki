Welcome to the FFS Wiki — the official home of the For F*ck’s Sake programming language.

FFS is a spiritual successor to Brainfuck:

- It keeps the tiny instruction set and direct memory manipulation.

- It fixes the stuff that made Brainfuck a nightmare: undefined EOF, mismatched loops, no debug, no comments.

- It adds quality-of-life sugar (repeat counts, constants, labels).

- And it has a sense of humor.

Hello World in FFS
```ffs
=72 . =101 . =108 . . =111 . =32 . =102 . =114 . =111 . =109 . =32 . 
=70 . =70 . =83 . =32 . =40 . =70 . =111 . =114 . =32 . 
=70 . =117 . =99 . =107 . =39 . =115 . =32 . 
=83 . =97 . =107 . =101 . =41 . =33 . =10 .
```

Output:

```ffs
Hello from FFS (For Fuck's Sake)!
```