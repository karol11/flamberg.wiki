### Hello world.
Whom I'm lying to. We became programmers for other phrase:
```Python
"YEHI 'OR"
```
- The root file level (a code outside all functions) is the body of the main function.
- In this example the last (and only) line of main function returns the string.
- The result of the main function is echoed to the console if it's convertible to string.

### Flamberg can be used as a calculator
```
2 * 2
```
All objects returned from the program will be printed in the console, if it is convertible to text.

### The same as above, but with strings formatting:
```
"Result = {2 * 2}"
```
You can insert the curly brackets containing expressions in double-quoted string.
This string is just a form of call to the `concatenate` function having multiple parameters.

### Comments
Flamberg supports single-line comments starting with ';'.
```
; this is a comment
"Hi"; this is also a comment
```
Since there can be only one expression per line, there’s no need to terminate it with “;” (or separate it in any way). But if you do so, the ‘;’ will be treated as the start of comment and thus ignored.

Multiline comments are introduced with raw string literals passed to documentation-generating functions.

### Naming
Let's declare some named values ​​and use them in calculations.
```
a = 2016
n = "Andrey"
"Hello {n}, happy {a + 1}"
```
Please note, `a` and `n` are not variables - they are names associated with the number 2016 and the string "Andrey".

### Variables

If you want the mutable value, link the name to a numerical *variable*, it can be done as follows:
```
a = var 2016
a++
```

### Functions and function calls
```
abs =: a
    if a < 0: -a
    .else: a

echo abs(-15)
```
There are three functions defined here:
- named function `abs`
- anonymous function :-a
- anonymous function : a

There are 7 function calls here:
- named functions `abs`, `echo`, `if`, `else`
- infix operator `<` aka function `less`
- prefix operator `-` aka function `neg`
- internally functions `if` and `else can call the anonymous functions `:-a`, and `:a` passed as parameters.

Thus all control statements in flamberg are just functions, called with other functions as parameters.
And you can always create your own control statements.

### Strings and arrays
```
fruits = ["banana" "apple" "orange"]
fruits.each: f
   echo "Look, it's {f} other there!"
```

### Data structures
```
Point =: x y ##
p = Point 10 0
echo "x={p.x} y={p.y}"
```

Technically the `Point` is a function that stack frame exported as a result.
`##` is a very simple form of data structures definition.