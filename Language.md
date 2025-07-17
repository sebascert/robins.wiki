## Grammar

The language parsed by ROBINS has the following structure. The structure is
formatted in a resemblance of Context-Free Grammar (CFG), where the ellipsis
means configurable expansion:

> If you're unfamiliar with CFGs (Context-Free Grammars), first try to get an
> understanding of them, Introduction to the Theory of Computation by Michael
> Sipser chapter 2 has a great explanation on them.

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

blocks-arg -> numeric-expression "mtr"
degrees-arg -> numeric-expression "deg"
...

conjunction -> ", then" | , after that"" | ...
polite-words -> "please" | "would you be so kind to" | ...
```

Here are some examples of the language that can be parsed by the example
configuration:

```
robot move 3 mtr.
robot please rotate 90 deg.
Robot move 2 mtr then rotate 45 deg.
Robot would you be so kind to move 1 block after that rotate 90 deg.
robot please move 4 mtr then would you be so kind to rotate 30 deg.
Robot move 2 mtr then rotate 90 deg after that move 1 block.
Robot would you be so kind to rotate 45 deg then please move 3 mtr.
robot please move 5 mtr after that please rotate 180 deg.
```

## Debugging with AST

ROBINS can output the Abstract Syntax Tree (AST) it parses, into a graphviz
graph representation, this may help you debug your language settings and input,
as this helps you visualize what ROBINS ultimately interprets syntactically.

> An AST is the representation of source code without grammar details, for a
> full explanation read more in their
> [Wikipedia page](https://en.wikipedia.org/wiki/Abstract_syntax_tree)

Generate the AST by translating with the `-g|--graph` flag:

```bash
./build/robins -i --graph -o ast.dot <<EOF
robot please move 6/2+1 mtr, then rotate 90*(2-1) deg, then move -1 mtr.
EOF
# rendering graph image
dot -Tpng ast.dot -o ast.png
```

Graph generated from previous example:

![AST](ast.png)
