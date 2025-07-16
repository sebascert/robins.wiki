It's recommended that you have a grasp of the C language for using ROBINS, at
least with it's types, for defining the types of the instruction arguments, and
basic constructions for the semantic validation of arguments.

## Compilation

Due to ROBINS dependencies on GNU software, it is advised to use it on GNU/Linux
systems todo

ROBINS uses [argp](https://www.gnu.org/software/libc/manual/html_node/Argp.html)
for parsing cli arguments, which is part of the GNU C library, which means that
if your system does not use glibc ROBINS won't compile for it, unless you find a
workaround for your particular system.

ROBINS uses [Flex](https://github.com/westes/flex) for lexical analysis and
[Bison](https://www.gnu.org/software/bison/) for syntactical analysis. Read
their corresponding installation guides.
