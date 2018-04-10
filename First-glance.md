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
a = var 2016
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

### More on function calling

Write a function that computes the minimum of two ordered objects:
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

if a > b:
   a
else:
   b

if
    a > b
then:
    a
else:
    b
```
The last two use another version of the function call: named parameters.
The general syntax of the function call is this:
```
a_function_defining_expression  parameter_1_expression parameter2 parameterN
     parametrN + 1 statement
     parametrN + 2 statement
     parametrM statement
parameter_name_X statement for X-parameter
parameter_name_Z statement for Z-parameter
```

### Closures
Consider here the following code:
```Python
Person = : name age
    : "{name} of {age}"

me = Person "Andrey" 44
wife = Person "Katya" 44-7

echo me ()
echo wife ()
```
Person - a function that takes two parameters and returns an anonymous function with no parameters.\
If you call this anonymous function, you’ll get a text,containing the original values `name` and `age` once passed to the `Person` function, that already ended.

Flamberg allows you to do it, because all the parameters and locals of any given function that could be used after it is end, become the fields of a special context structure. This structure is stored in a memory associated with the names `me` and `wife`.
Therefore, this code produces the correct result.

### Atoms
Flamberg has a special built-in data type - `atom`.
Atoms supports only two operations:
constant declaration (recorded as point followed by the identifier)
and test for equality a == b
Example:
```Python
a = .myAtom
b = .anotherAtom

if  a == .someDifferentAtom
	: "matched"
	: "did not match"

At runtime atoms are just unique integers.
```

### Dispatchers
Flamberg widely uses functions of specific form - having single parameter of type atom, and returning different results depending on its value. So there is a special lightweight syntax:
```Python
BasicColors = #
   red   0xff0000
   green 0x00ff00
   blue  0x0000ff

echo BasicColors.green
```
Where `BasicColors` is a dispatcher function matches atom against three atoms `.reg`, `.green` and `.blue` and returns a number for each atom. For the sake of simplicity atoms in dispatchers are not declared with leading dots.
The expression `BasicColors.green` is a function call equivalent to `BasicColors(.green)`.
For reasons explained in section type system, dispatchers can be called with only const parameter.

Dispatcher function A can have dot `.` followed with some dispatcher expression B. In this case any atom call that is not matched with the atoms list of the dispatcher A will be passed to the dispatcher B.
```Python
Colors = #
   yellow  BasicColors.red | BasicColors.green
   purple 0xff00ff
   . BasicColors    ; <- delegation all other atoms to another dispatcher

echo Colors.yellow
echo Colors.red     ; <- returns value through delegated call
```

### Structures
Flamberg doesn’t have such things. But they can be easily created from closures and dispatchers. Let’s consider a function, returning a dispatcher capturing some names from function’s scope. 
```Python
Person =: name age
    #
        name name
        age age

me = Person "Andrey" 44
echo me.name
```
This function `Person` takes two parameters and returns the dispatcher.
This dispatcher has two atoms `.name` `.age`, and if been called with these atoms returns the values `name and `age` from `Person`’s scope.

Dispatcher exporting captured locals is a Flamberg idiom for data structures.
So the Flamberg has a special syntax sugar:
You can list all exported names after # sing.
And/or you can double the pound sign to export all local names (excluding ones started with underscores).
So the above declaration could be rewritten a bit shorter:
```Python
Person =: name age ##   ; structure declaration
me = Person "Andrey" 44 ; instance creation
echo me.name            ; field access
```

This code is equivalent of this C++ code:
```C++
template<typename NAME_T, typename AGE_T>
struct Person{
   const NAME_T name;
   const AGE_T age;
   Person(const NAME_T&& name, const AGE_T&& age)
      : name(name), age(age)
   {}
};
Int main() {
    Person<int, std::string> me(“Andrey”, 44);
    std::cout << me.name << std::endl;
}
```

### Classes and interfaces
Now let’s give our structure a couple of methods to make it a class.
```C++
Person =: name age ##
    getDescription "Person {name} of age {age}"
    isTeenager age > 12 && age <20
    isOlderThan: p
         p.age < age

daughter = Person "Polina" 13
son = Person "Anton" 6

greeting =: p
   echo
      if p.isTeenager: "yo!" : "Hello!"
      p.name

for [son daughter]: p
    greeting p
    echo p.age

eldest = if son.isOlderThan(daughter) :son :daughter
echo "the eldest is {eldest.getDescription}"
```
The `Person` class-function declared in lines 1 to 5 returns the dispatcher function implementing interface. This interface includes `getDescription`, `isTeenager`, `isOlderThan` methods.
In addition, two fields - `name` and `age` are exported by `##` syntax.

The first two atoms - `getDescription` and `isTeenager` just return a string and a boolean value, but the last one - `isOlderThan` - returns the function with a single parameter, which has yet to be called.

Line 19 depicts such a call `son.isOlderThan(daughter)`. Here the dispatcher is called first with the atom `.isOlderThan` and then its returned result - an anonymous function `: p p.age<age` is called with the `daughter` parameter.

A `greeting` function defined in the line 10 is a template. It is suitable for any interface that has `isTeenager -> bool` and `name-> string` members.

So, flamberg supports OOP with very lightweight and straightforward way:
- Closures support Encapsulation.
- Dispatchers support run-time Polymorphism.
- Duck-typing supports compile time Polymorphism.
- Dispatcher delegation supports Inheritance.

Some may say, that duck typing is not rigid enough for industrial language, but let’s consider this:
```Python
MyCollection = : size ElementType #
	supportsRandomAccess.
	isCacheFriendly.
	size int
	at: i
		ElementType
```
This is a declaration of interface `MyCollection`.
It supports `size` and `at` methods.
And also it has two useless atoms `supportsRandomAccess` and `isCacheFriendly` that just returns void `.` and do nothing.
We can have some independent algorithm:
```Python
sort = : collection
	collection.supportsRandomAccess
	; some sorting action using collection.size and collection[i]
```
This `sort` function applies only to collections marked with `supportsRandomAccess` tag.
So instead of unidimensional normative type checking Flamberg type system provides multidimensional tag checking.

[Next part](Second-glance)
