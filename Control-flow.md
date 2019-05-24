### Functions
Let’s declare a function and call it:
```Python
square =: x
    x * x

echo square(12)
echo square(12.5)
```
This syntax `: x x*x` declares the anonymous function, and `square =` gives it a name.
The function declaration begins with the colon character ':' followed by a space and the names of the parameters. At the next lines there is the indented function body.

In this example the function parameter `x`  has the unknown type. It is common for Flamberg. If the type is not specified, the function becomes a template. It can be called with any types of parameters. For each call with the unique parameter types, the compiler produces the separate template instance. In this example, two functions is generated “int-> int” and “float-> float”.

### Function calling
There are many variants of syntax for calling functions:
```Python
echo(add(42 15))
echo(42 + 15)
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
    s += i
```

- The expression "[1 2 44 2 12]" is the equivalent of call to function `sequence`.
The `sequence` function takes a variable number of parameters and returns the iterable-sequence of the same type. Since this function is pure and the function parameters are constants, it will be substituted at compile with initialized const data.
- Let’s look at the expression "s = var 0" this is nothing more than just a function call. We call the function `var` with parameter 0. This function returns a special object - a "variable", which has an initial value of 0 and type int - the value and type of its initializer. The variable object supports two operations - read the current value and set the new value.
- The expression "for data: i" - is also a function call. The function `for` takes two parameters - iterable-sequence and function to be called for each element of the sequence.
Thus, the "data" is the first parameter for function `for` and ": i" is the second parameter.
- The expression ": i" is a declaration of an anonymous function with a parameter `i`, which indented body is presented on the following lines.
- The expression "s += i" is also a function call. It can be written in different way: “setAdd(s i)”. The function `setAdd` requires the first parameter of `var` type, and the second one is the value of type compatible to this var content.
- "i" is a name of the parameter of the anonymous function, in which the `for` function will pass every element of the sequence.
- "s" is the name of the variable from the outer lexical scope.

This short example shows several Flamberg features
- All control statements are just function calls receiving other function.
- `for`, `while`, `if`, `switch` ... - they are mere functions defined in in the standard library (and you can write your own if you need).
- You can override any of the functions, such as sequence, for, var, etc. Flamberg has nothing "built-in".
- Furthermore the very concept of variable is implemented by the library function var. There are special functions: ref, weak, shared, etc. That allow to build complex reference models.
- There are functions with a variable number of parameters.
- All functions are closures on all names from the surrounding lexical context.

Do not worry about the effectiveness of the final code. The Flamberg compiler is smart enough to inline all service functions and compute at compile all constant expressions. So that the program shown above is par to "C" counterpart in the matter of effectiveness.

### More on function calling

Let's write a function that computes the minimum of two ordered objects:
```Python
max =: a b
    if a > b  :a :b

echo
  max 123 444
```
The function `if` takes three parameters - the condition and two functions.
Depending on the condition it calls one of the two functions, and returns its result.
The expression `:a` - it's an anonymous function with no parameters. It returns from enclosing context the named object `a`.
The function `if` can be called in many different ways:
```Python
if(a > b  :a :b)
if
   a > b
   : a
   : b
```

### Chain calls
Single-line chain call is simple: `function1(param1)(paramX)`.
Here we just call the `function1` with `param1` and if this function returns another function, we can call it with `paramX`.

Multiline valiant of the above:
```
function1
   param1
.
   paramX
```
or
```
function1 param1
. paramX
```
The rule of thumb. If a multi line function call statement contains the term `.` in place of the function expression, its uses previous statement result as a function to call.

More dot calls

```
function param1
   param2
.name param1
   param2
```

This construction defines a "method call": `function(param1 param2).name(param1 param2)`.

More on `if`
There is a variant of `if` function having just two parameters - the boolean `condition` and a function `then_part`. It returns `maybe(t)` object, that hold either result of `then_part` or a special `nothing_value`.
the `maybe(t)` type has an `else` method that accepts a function `else_part` and returns either the value packed in `maybe(T)` or the result of `else_part`. Combining these two calls we can have another form of `if-then-else` statement:
```
if a > b:
   a
.else:
   b
```

Which is equivalent to `if(a>b :a).else("b)`.