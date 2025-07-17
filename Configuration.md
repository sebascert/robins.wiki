You can configure the language parsed by ROBINS in the `config/config.m4`
configuration file.

## Nouns

Nouns for the hypothetical robot. Words registered as nouns become reserved
words. Every valid statement must start with some noun and terminate with a
period. Multiple nouns can be registered with multiple instances of the macro.

```m4
ROBINS_NOUN(`noun')
```

### Parameters

- `noun`: string of noun.

## Conjunctions

Conjunctions join multiple instructions in a single statement. Strings
registered as conjunctions become reserved. Multiple conjunctions can be
registered with multiple instances of the macro.

```m4
ROBINS_CONJUNCTION(`conjunction')
```

### Parameters:

- `conjunction`: string used between instructions.

## Politeness Level

Politeness level of the language recognized, must be instanced once.

```m4
ROBINS_POLITENESS_LEVEL(level)
```

### Parameters:

- `level`: one of the following integers:
  - `0`: no polite words accepted.
  - `1`: both polite and not polite words accepted.
  - `2`: only polite words accepted.

## Arguments

Definition of arguments used in instructions.

```m4
ROBINS_ARG(`arg_id', type', unit', semantic_validation')
```

### Parameters:

- `arg_id`: identifier for referencing in other macros. Must be a valid C
  variable name.
- `type`: argument type.
  - `int`: integer number, C int type.
  - `real`: real number, C double type.
- `unit`: suffix after the argument value.
- `semantic_validation`: C code block to validate the value semantically, must
  return true or false, the "val" identifier represents a variable of the
  argument specified type holding it's value. Use the `sserror` function to
  print your custom errors, by providing the same arguments one would provide to
  `printf`.

> Read the
> [man page on printf](https://man7.org/linux/man-pages/man3/printf.3.html).

## Instructions

Definition of instructions.

```m4
ROBINS_INS(`mnemonic', verb', `arguments')
```

### Parameters:

- `mnemonic`: identifier of the translated instruction. Must be a valid C
  variable name.
- `verb`: keyword token for this instruction.
- `arguments`: list of argument identifiers (space-separated or
  comma-separated).
