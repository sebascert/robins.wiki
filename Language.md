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

blocks-arg -> arithmetic-expression "mtr"
degrees-arg -> arithmetic-expression "deg"
...

conjunction -> ", then" | ", and then" | ...
polite-words -> "please" | "would you please"
```

Here are some examples of the language that can be parsed by the example
configuration:

```bash
./build/robins -i <<EOF
robot move 3 mtr.
robot please rotate 90 deg.
Robot move 2 mtr, then rotate 270 deg.
Robot would you please move 1 mtr, and then rotate 90 deg.
robot please move 4 mtr, and then rotate 360 deg.
Robot move 2 mtr, then rotate 90 deg, and then move 1 mtr.
Robot would you please rotate 270 deg, then please move 3 mtr.
robot please move 5 mtr, and then please rotate 180 deg.
EOF
```

Which translates to;

```
robins
mov 3
rot 90
mov 2
rot 270
mov 1
rot 90
mov 4
rot 360
mov 2
rot 90
mov 1
rot 270
mov 3
mov 5
rot 180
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
