ROBINS compiles natural language imperative instructions into assembly-like
commands. It is designed for lightweight applications that need to convert
natural language into a more manageable, structured encoding. Both the natural
language syntax and its mappings are configurable.

> It's recommended that you have a grasp of the basics of the C language for
> using ROBINS.

## Compilation

Due to ROBINS dependencies on gnu software, it is adviced to use it on
gnu/linux systems todo

ROBINS uses
[argp](https://www.gnu.org/software/libc/manual/html_node/Argp.html) for
parsing cli arguments, which is part of the GNU C library, meaning that if your
system does not use glibc ROBINS won't compile for it, unless you find a
workaround for your particular system

ROBINS uses [Flex](https://github.com/westes/flex) for lexical analysis and
[Bison](https://www.gnu.org/software/bison/) for syntactical analysis. Read
their corresponding installation guides.

## Configuration

You can configure the language parsed by ROBINS in the `config/config.m4`
configuration file, after any modifications to this file are performed,
simply run `make` to recompile ROBINS with your configs.

The configuration file has comments explaining it's usage.

