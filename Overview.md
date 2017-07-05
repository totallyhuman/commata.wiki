,,, is a [stack](https://en.wikipedia.org/wiki/Stack_(abstract_data_type))-based language. Everything in a ,,, program is either a literal or a command.

## Literals

Literals are immediately pushed to the stack.

### Strings

Strings are denoted with double quotes around them.

Examples:

    "this is a string"
    "this is also a \"string\""

### Characters

Characters are denoted with a single quote before them.

Examples:

    'c
    ''

### Integers

Integers are made up of solely digits.

Examples:

    42
    3267

### Floats

Floats (floating-point numbers) are made up of solely digits and one period `.`.

    4.2
    3.14

## Commands

Commands are characters that perform an operation on the stack. Each command pops the amount of arguments it takes, reverses them and the applies the operation.

A detailed overview of all the commands can be found on the [commands page](https://github.com/totallyhuman/commata/wiki/Commands).
