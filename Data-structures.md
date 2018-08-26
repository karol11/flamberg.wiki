### Closures
Consider here the following code:
```Python
Person = : name age
    : "{name} of {age}"

me = Person "Andrey" 44
wife = Person "Katya" 44-7

echo me()
echo wife()
```
`Person` - a function that takes two parameters and returns an anonymous function with no parameters.\
If you call this anonymous function, you’ll get a text, containing the original values `name` and `age` once passed to the `Person` function, that already ended.

Flamberg allows you to do it, because all the parameters and locals of any given function that could be used after its end, become the fields of a special context structure. This structure is stored in a memory associated with the names `me` and `wife`.
Therefore, this code produces the correct result.

### Atoms
Flamberg has a special built-in data type - `atom`.
Atoms supports only two operations:
constant declaration (point `.` followed by the identifier)
and test for equality a == b
Example:
```Python
a = .myAtom
b = .anotherAtom

if  a == .someDifferentAtom
	: "matched"
	: "did not match"
```
At runtime atoms are just unique integers.

### Dispatchers
Flamberg widely uses functions of specific form - having single parameter of type atom, and returning different results depending on its value. So there is a special lightweight syntax:
```Python
BasicColors = #
   red   0xff0000
   green 0x00ff00
   blue  0x0000ff

echo BasicColors.green
```
Where `BasicColors` is a dispatcher function that matches atom against three atoms `.reg`, `.green` and `.blue` and returns a number for each atom. For the sake of simplicity atoms in dispatchers are not declared with leading dots.
The expression `BasicColors.green` is a function call equivalent to `BasicColors(.green)`.
For reasons explained in section type system, dispatchers can be called with only const parameter.

Dispatcher function (A) can have dot selector `.` followed with some dispatcher expression (B). In this case any atom call that is not matched with the atoms list of the dispatcher A will be passed to the dispatcher B.
```Python
Colors = #
   yellow BasicColors.red|BasicColors.green
   purple 0xff00ff
   . BasicColors    ; <- delegation all other atoms to another dispatcher

echo Colors.yellow
echo Colors.red     ; <- returns value through delegated call (. BasicColors)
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
   Person(const NAME_T& name, const AGE_T& age)
      : name(name), age(age)
   {}
};
int main() {
    Person<std::string, int> me(“Andrey”, 44);
    std::cout << me.name << std::endl;
}
```

### Classes and interfaces
Now let’s give our structure a couple of methods to make it a class.
```C++
Person =: name age ##
    getDescription "Person {name} of age {age}"
    isTeenager age > 12 && age < 20
    isOlderThan: p
         p.age < age

daughter = Person "Polina" 13
son = Person "Anton" 6

greeting =: p
   echo
      if p.isTeenager :"yo!" :"Hello!"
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

A `greeting` function defined in the line 10 is a template. It is suitable for any interface that has `isTeenager -> bool` and `name -> string` members.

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

