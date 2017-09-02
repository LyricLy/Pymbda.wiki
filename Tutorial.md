# Welcome to Pymbda!

Pymbda is an incredibly simple language, designed to help golf Python lambda expressions.

Programs are evaluated as a Python lambda expression, called with arguments from STDIN, and the return value is printed to STDOUT.

# Syntax

Simple Pymbda programs are a single Python expression. The following program will print "Hello, World!"

    "Hello, World!"

If you want to make the program take arguments, name the arguments before the expression, with an equals sign `=` in between. For example, to add two numbers:

    n,s=n+s

You can also set variables in the argument area with `-`:

    n,s-3=n+s

This will add `3` to the input.

Note that although the syntax for this is similar to Python's default arguments, this is **not** the same. There will be no input prompt for pre-set arguments, they will always be set to their "default".

And that's it! That's the whole language.

Have fun golfing your lambdas!

