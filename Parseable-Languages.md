The language parsed by ROBINS has the following structure. The structure is
formatted in a resemblance of Context-Free Grammar (CFG), where the ellipsis
means configurable expansion:

> If you're not familiar with CFGs (Context-Free Grammars), first try to get an
> understanding of them, Introduction to the Theory of Computation by Michael
> Sipser (chapter 2) has a great explanation.

```
statement -> robot-noun instruction-list "."
instruction-list -> instruction |
                    instruction-list conjunction instruction
instruction -> core-instruction | polite-words core-instruction

Configurable:

robot-noun -> Robot | robot

core-instruction -> mov-instruction | rot-instruction | ...
mov-instruction -> ins-mov-verb blocks-arg
rot-instruction -> ins-rot-verb degrees-arg
...

blocks-arg -> numeric-expression "blocks"
degrees-arg -> numeric-expression "degrees"
...

conjunction -> ", then" | , after that"" | ...
polite-words -> "please" | "would you be so kind to" | ...
```

Here are some examples of the language that can be parsed by the example
configuration:

```
robot move 3 blocks.
robot please rotate 90 degrees.
Robot move 2 blocks then rotate 45 degrees.
Robot would you be so kind to move 1 block after that rotate 90 degrees.
robot please move 4 blocks then would you be so kind to rotate 30 degrees.
Robot move 2 blocks then rotate 90 degrees after that move 1 block.
Robot would you be so kind to rotate 45 degrees then please move 3 blocks.
robot please move 5 blocks after that please rotate 180 degrees.
```

