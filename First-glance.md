### Hello world.
```Python
"Hello world"
```
- The root file level (a code outside of functions) is the body of the main function.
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
Since there can be only one expression per line, there’s no need to terminate it with “;” (or separate it in any way). But if you do so, the ‘;’ will be treated as the start of comment.

Multiline comments are introduced with raw string literals passed to documentation-generating functions.

### Naming
Let's declare some named values ​​and use them in calculations.
```
a = 2016
n = "Andrey"
"Hello {n}, happy {a + 1}"
```
Please note, `a` and `n` are not variables - they are names associated with the number 2016 and the string "Andrey".

If you want the mutable value, link the name to a numerical variable, it can be done as follows:
```
a = var 2 016
a++
```

### Functions
Let’s declare a function and call it:
```Python
square =: x
    x * x

echo square (12)
echo square (12.5)
```
This syntax `: x x*x` declares the anonymous function, and `square =` gives it a name.
The function declaration begins with the colon character ':' followed by a space and the names of the parameters. At the next lines there is the indented function body.

In this example the function parameter `x`  has the unknown type. It is common for Flamberg. If the type is not specified, the function becomes a template. It can be called with any types of parameters. For each call with the unique parameter types, the compiler produces the separate template instance. In this example, two functions is generated “int-> int” and “float-> float”.

### Function calling
There are many variants of syntax for calling functions:
```Python
echo (add(42 15))
echo (42 + 15)
echo 42 + 15
echo
    add 42 15
echo
    add
        42
        15
```
All these expressions are equivalent.
- The first line shows the traditional syntax (the only difference: parameters are separated with the white space, no commas needed).
- The second line shows that all of the prefix, suffix and infix operators are just the calls of functions having predefined names.
- The third line shows that any function can be invoked as a statement without parentheses. If the line of source code contains several expressions separated by spaces, this is a function call. Its first expression defines function, and all other expressions are the call parameters.
- The fourth line shows that there might be indented parameters in separate lines. In this case they may themselves be statements.
- The sixth line indicates that indentation can define many nested calls.

### Control statements
Let’s find the sum of the integer array (in the imperative style, which is in general is not recommended):
```Python
data = [1 2 44 2 12]
s = var 0
for data: i
    s + = i
```

- The expression "[1 2 44 2 12]" is the equivalent of call to function `sequence`.
The `sequence` function takes a variable number of parameters and returns the iterable-sequence of the same type. Since this function is pure and the function parameters are constants, it will be substituted at compile with initialized const data.
- Let’s look at the expression "s = var 0" this is nothing more than just a function call. We call the function `var` with parameter 0. This function returns a special object - a "variable", which has an initial value of 0 and type int - the value and type of its initializer. The variable object supports two operations - read the current value and set the new value.
- The expression "for data: i" - is also a function call. The function `for` takes two parameters - iterable-sequence and function to be called for each element of the sequence.
Thus, the "data" is the first parameter for function `for` and ": i" is the second parameter.
- The expression ": i" is a declaration of an anonymous function with a parameter `i`, which indented body is presented on the following lines.
- The expression "s + = i" is also a function call. It can be written in different way: “setAdd (s i)”. The function `setAdd` requires the first parameter of `var` type, and the second one is the value of type compatible to this var content.
- "i" is name of the anonymous function parameter, in which the `for` function will pass every element of the sequence.
- "s" is the name of a variable from the outer lexical scope.

This short example shows several Flamberg features
- All control statements are just function calls receiving other function.
- `for`, `while`, `if`, `switch` ... - they are mere functions defined in in the standard library (and you can write your own if you need).
- You can override any of the functions, such as sequence, for, var, etc. Flamberg has nothing "built-in".
- Furthermore the very concept of variable is implemented by the library function var. There are special functions: ref, weak, shared, etc. That allow to build complex reference models.
- There are functions with a variable number of parameters.
- All functions are closures on all names from the surrounding lexical context.

Do not worry about the effectiveness of the final code. The Flamberg compiler is smart enough to inline all service functions and compute at compile all constant expressions. So that the program shown above is par to "C" counterpart in the matter of effectiveness.

`To be Continued...`
