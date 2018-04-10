### String literals
- Plain single-line
- Plain multiline
- Single-line with escapes.
- Multiline with escapes.

*Plain single-line* `'Test'` a text in single quotation marks (apostrophes). No escape sequences are allowed. The apostrophe itself can be escaped with doubling the apostrophe mark: `'Let''s test'`.

*Plain multi-line*
```
'
   Let's test
   this
   multiline text.
```
Literal starts with apostrophe and a new line. Text itself goes in next lines with indentation.
The indentation level of the first string defines the base column position for lines of this literal. 
Text contains all newline and white-space characters except the starting indentation white-spaces up to base column.
For example, this code
```
echo '
   <ul>
      <li>One
      <li>two
   </ul>
```
...is a C++ equivalent of `"<ul>\t<li>One\n\t<li>two\n</ul>"`.
Compiler represents the new-line character as `\n` but this can be altered.

*Single line with escapes* "Hello!{CR}{QUOT}{char(0x203c)}".
Technically speaking this is not a text literal, is is a call to a function `concatenate 'Hello!' CR QUOT char(0x203c)`.
This function converts its parameter to strings and combines them. But if all its parameters are const values, it gets evaluated at compile time and this expression becomes the string literal.
Open curly brace can be escaped with the empty curly fragment `{}`, quote character can be escaped with doubling. But there is a common way to include any character in such string: function `char(code)` returns const single-char string with corresponding code. And constants CR, LF, QUOT, TAB... allow to insert in ""-string the most popular codes.

*Multiline with escapes*
echo "
   {TAB}<ul>
      <li>One
      <li>two
   </ul>
```
This is also a call to the `concatenate` function. And it is mainly used to fill the static text with dynamic data.

### All other literal constants
- boolean: `true`, `false`
- integer: `-42`, `0x80`, `0b1101`, `0o377`, `0x22_44_11_ff`
- long: `0x80FFFFFFFF`, `2L`, `554050781183`
- float: `3.14e-5f`
- double: `3.14`
- atom: `.hello`
- void: `.` ; this is the only value of this type

### Chain calls
Single-line chain call is simply `function1(param1)(paramX)`.
Here we just call the `function1` with `param1` and if this function returns another function, we can call it with `paramX`.
Multiline valiant:
```
function1
   param1
..
   paramX
```
or
```
function1 param1
.. paramX
```
This is the last form of function call. If a multi line function call statement contains the term `..` in place of the function expression, its uses previous statement result as a function to call.

### Data types
Flamberg has three groups of data types.
- built-in types
- functions (parameterized with types of parameters and a result type)
- dispatchers (parameterized with a map of possible atom values and a result type for each atom).

(To be continued)