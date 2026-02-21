# Python Beginners Notes

# Basic Terminologies!
## Computer Languages:

A programming language is a vocabulary and set of grammatical rules for instructing a computer or computing device to perform specific tasks.

Each programming language has a unique set of keywords (words that it understands) and a special syntax for organizing program instructions.

A scripting language is a one that supports scripts. Scripts: programs that are written for a special run-time environment that automates the execution of a task.

Types:

- Declarative languages.
- Procedural languages.
- Object oriented languages.
- Functional languages.
![Types of languages](https://lh6.googleusercontent.com/Ksr3N9_Dt5o2u-RcL7dxSY_qQP-n-1_P9OsHSIGkkNmbrvU4Qow8QMOUNezsdaSHlbVPCbvhkzgFdpgzJPJSHmrDf-aZSNzqRxYrSH2HUYy9BqhbihpmgFoSemlZVvFtSqAx2OXfvbs)



# Programming Basics
- **Program**: A sequence of statements that have been crafted to do something.
- **code or source code:** The sequence of instructions in a program.
- **syntax:** The set of legal structures and commands that can be used in a particular programming language.
- **output:** The messages printed to the user by a program.
- **sequential execution:** Perform statements one after another in the order they are encountered in the script.
- **conditional execution:** Check for certain conditions and then execute or skip a sequence of statements.
- **repeated execution:** Perform some set of statements repeatedly, usually with some variation.
- **reuse:** Write a set of instructions once and give them a name and then reuse those instructions as needed throughout your program.
- **console:** The text box onto which output is printed.
## Compiler & Interpreter


![Image result for compiler operations](https://image.slidesharecdn.com/itchetan-131215204632-phpapp02/95/system-software-and-application-software-compiler-interpreter-assembler-14-638.jpg?cb=1387144974)


Compiler and Interpreter are two different ways to execute a program written in a programming or scripting language.

A compiler ****takes entire program and converts it into object code which is typically stored in a file. The object code is also refereed as binary code and can be directly executed by the machine after linking. Examples of compiled programming languages are C and C++.

An Interpreter ****directly executes instructions written in a programming or scripting language without previously converting them to an object code or machine code. Examples of interpreted languages are Perl, Python and Matlab.

Once a program is compiled, its source code is not useful for running the code. For interpreted programs, the source code is needed to run the program every time.
In general, interpreted programs run slower than the compiled programs.

Python is instead directly *interpreted* into machine instructions.

## Behind the scene of compilation!!
- Pre-Processing is the first phase through which source code is passed. This phase include:
    - Removal of Comments
    - Expansion of Macros
    - Expansion of the included files.
- Compiling and produce an intermediate compiled output file which has assembly level instruction.
- In Assembly phase the compiled file is taken as input and turned into an object file by assembler. This file contain machine level instructions. Machine language is tied to the computer hardware, machine language is not *portable* across different types of hardware.
- This is the final phase of linking in which all the linking of function calls with their definitions are done. Linker knows where all these functions are implemented. Linker also adds some extra commands and increases the object file to an executable.
- Through these commands, we know that how output file increases from an object file to an executable file. This is because of the extra code that linker adds with our program.




----------
# Install:
- Python3
- Virtualenv
- Jupyter
- IDE of your choice.


![python](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTBIZdk9g4wceOZQNjvsaNg4RucGMfkPSv2k76BLL1RgWXED0CYGA)



# Python
## Features of Python:
- Uses an elegant syntax, making the programs you write easier to read.
- Is an easy-to-use language that makes it simple to get your program working. This makes Python ideal for prototype development and other ad-hoc programming tasks, without compromising maintainability.
- Comes with a large standard library that supports many common programming tasks such as connecting to web servers, searching text with regular expressions, reading and modifying files.
- Python's interactive mode makes it easy to test short snippets of code. There's also a bundled development environment called IDLE.
- Runs anywhere, including Mac OS X, Windows, Linux, and Unix, with unofficial builds also available for [](https://wiki.python.org/moin/Android)Android and iOS.
- Is free software in two senses. It doesn't cost anything to download or use Python, or to include it in your application. Python can also be freely modified and re-distributed, because while the language is copyrighted it's available under [](http://www.python.org/psf/license/)an open source license.
- A variety of basic data types are available: numbers (floating point, complex, and unlimited-length long integers), strings (both ASCII and Unicode), lists, and dictionaries.
- Python supports object-oriented programming with classes and multiple inheritance.
- Code can be grouped into modules and packages.
- The language supports raising and catching exceptions, resulting in cleaner error handling.
- Data types are strongly and dynamically typed. Mixing incompatible types (e.g. attempting to add a string and a number) causes an exception to be raised, so errors are caught sooner.
- Python's automatic memory management frees you from having to manually allocate and free memory in your code.
# Learning a programming Language!

The essential “pieces” necessary for defining and learning any programming language:


- **Syntax**: How do you write the various parts of the language?
- **Semantics**: What do the various language features mean? For example, how are expressions evaluated?
- **Idioms**: What are the common approaches to using the language features to express computations?
- **Libraries**: What has already been written for you? How do you do things you could not do without
- **library support** (like access files)?
- **Tools**: What is available for manipulating programs in the language (compilers, repl, debuggers, ...)


----------


# History of python
- Python 1 - 1994
- Python 2 - 2000
- Python 3 - 2008

Created by Guido van Rossum and first released in 1991, Python has a design philosophy that emphasizes code readability, notably using significant whitespace. It provides constructs that enable clear programming on both small and large scales.


----------
# Basics Of Python
## The structure of a python program

A Python program is a sequence of statements. Python executes this sequence of statements in a specific, consistent, and predictable order.

A Python statement contains zero or more expressions. A statement typically has a side effect such as printing output, computing a useful value, or changing which statement is executed next.
A Python expression describes a computation, or operation, performed on data. For example, the arith- metic expression 2+1 describes the operation of adding 1 to 2. An expression may contain sub-expressions — the expression 2+1 contains the sub-expressions 2 and 1.

An expression is some text a programmer writes, and a value is Python’s internal representation of a piece of data.

Evaluating an expression computes a Python value. This means that the Python expression 2 is different from the value 2.

Python executes a statement by evaluating its expressions to values one by one, then performing some operation on those values.
Python evaluates an expression by first evaluating its sub-expressions, then performing an operation on the values.

## Value:

A *value* is one of the basic things a program works with, like a letter or a number. Example 1, 2, and “Hello, World!”.

## Variables:

One of the most powerful features of a programming language is the ability to manipulate *variables*. A variable is a name that refers to a value.

**Untyped Name bindings**(more on that)!!!

Variable assignment using = operator.

Naming your variables keep in mind!!

A type of **identifier**.

Rules for naming identifiers:

- The first character of the identifier must be a letter of the alphabet (uppercase ASCII or lowercase ASCII or Unicode character) or an underscore (_).
- The rest of the identifier name can consist of letters (uppercase ASCII or lowercase ASCII or Unicode character), underscores (_) or digits (0-9).
- Identifier names are case-sensitive. For example, myname and myName are not the same. Note the lowercase n in the former and the uppercase N in the latter.

Examples of valid identifier names are i, name_2_3.
Examples of invalid identifier names are 2things, this is spaced out, my-name and >a1b2_c3.
Python reserves 33 keywords:

    del       from
    elif      global
    else      if
    except    import
    False     in
    None      True
    nonlocal  try
    not       while
    or        with
    pass      yield
    and
    as
    assert
    break
    class
    continue  finally   is        raise
    def       for       lambda    return
## Binding variables and Values.
- Reuse them in the code.
## Change binding by reassigning.
## Expression:

A combination of variables, operators, and values that represents a single result value.

A Python expression describes a computation, or operation, performed on data. For example, the arithmetic expression 2+1 describes the operation of adding 1 to 2. An expression may contain sub-expressions — the expression 2+1 contains the sub-expressions 2 and 1.
An expression is some text a programmer writes, and a value is Python’s internal representation of a piece of data. Evaluating an expression computes a Python value.

For example, to evaluate 2*10 + 6/3, Python first evaluates 2*10 to the value 20, then evaluates 6/3 to the value 2, then adds the two to get 22. Note that in order to evaluate one expression,Python evaluates several smaller expressions (such as 2*10). Furthermore, to evaluate 2*10, Python evaluates the expression 2 to the value 2, and so forth. The value of a literal expression such as 2 is the corresponding value, so this is where Python stops dividing into sub-expressions.

![](https://github.com/nikhilkumarsingh/Basics-of-Python/raw/288df3455d7970e94696d025f506c0df556ad586/images/expression.jpg)



## Operators:

*Operators* are special symbols that represent computations like addition and multiplication. The values the operator is applied to are called *operands*.

## Arithmetic Operators
| Symbol | Task performed   |
| ------ | ---------------- |
| +      | Addition         |
| -      | Subtraction      |
| *      | Multiplication   |
| /      | Division         |
| **     | Exponentiation   |
| //     | Floored Division |

**Floating  point issues**

![floating point error](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ7LCVhuK_ckNsbHD5GClANgEFqxBWPhmx3D8dkv7FH4E4FTiYm)


Floating-point numbers are represented in computer hardware as base 2 (binary) fractions. For example, the decimal fraction.

    0.125

has value 1/10 + 2/100 + 5/1000, and in the same way the binary fraction

    0.001

has value 0/2 + 0/4 + 1/8. These two fractions have identical values, the only real difference being that the first is written in base 10 fractional notation, and the second in base 2.
Unfortunately, most decimal fractions cannot be represented exactly as binary fractions. A consequence is that, in general, the decimal floating-point numbers you enter are only approximated by the binary floating-point numbers actually stored in the machine.

Stop at any finite number of bits, and you get an approximation. On most machines today, floats are approximated using a binary fraction with the numerator using the first 53 bits starting with the most significant bit and with the denominator as a power of two. In the case of 1/10, the binary fraction is `3602879701896397 / 2 ** 55` which is close to but not exactly equal to the true value of 1/10.

## Comparison Operators
| Symbol | Task performed           |
| ------ | ------------------------ |
| >      | Greater than             |
| <      | Less than                |
| >=     | Greater than or equal to |
| <=     | Less than or equal to    |
| ==     | Equal to                 |
| !=     | Not equal to             |

## Boolean Operator
| Symbol | Task performed |
| ------ | -------------- |
| and    | and logic      |
| or     | or logic       |
| not    | negation       |

## Bitwise Operators
| Symbol | Task     |
| ------ | -------- |
| |      | or       |
| &      | and      |
| ^      | xor      |
| ~      | negation |


When more than one operator appears in an expression, the order of evaluation depends on the **rules of precedence**. For mathematical operators, Python follows mathematical convention. The acronym **PEMDAS** is a useful way to remember the rules:


- **P**arentheses have the highest precedence and can be used to force an expression to evaluate in the order you want. Since expressions in parentheses are evaluated first, 2 * (3-1) is 4, and (1+1)**(5-2) is 8. You can also use parentheses to make an expression easier to read, as in (minute * 100) / 60, even if it doesn't change the result.
- **E**xponentiation has the next highest precedence.
- **M**ultiplication and **D**ivision have the same precedence, which is higher than **A**ddition and **S**ubtraction, which also have the same precedence.
- Operators with the same precedence are evaluated from left to right. So in the expression 5-3-1 is 1, not 3 because the 5-3 happens first and then 1 is subtracted from 2.

**Short Circuiting using logical operators.**

When Python detects that there is nothing to be gained by evaluating the rest of a logical expression, it stops its evaluation and does not do the computations in the rest of the logical expression. When the evaluation of a logical expression stops because the overall value is already known, it is called **short-circuiting** the evaluation.

## Order of Evaluation:

Python evaluates expressions from left to right. 
Notice that while evaluating an assignment, the right-hand side is evaluated before the left-hand side.

## Built-in Constants:
- False
- True
- None
## Comments:

Information in a program that is meant for other programmers (or
anyone reading the source code) and has no effect on the execution of the
program.

![](https://github.com/nikhilkumarsingh/Basics-of-Python/raw/288df3455d7970e94696d025f506c0df556ad586/images/comments.jpg)



## Built-in Data Types:
- int
- float
- string
- Complex

**Strings**

- The string is enclosed in double quotes if the string contains a single quote and no double quotes, otherwise it is enclosed in single quotes.
- There is no separate character type; a character is simply a string of size one.
- Strings can be indexed (subscripted), with the first character having index 0.
- In addition to indexing, slicing is also supported. While indexing is used to obtain individual characters, slicing allows you to obtain substring.
- Note: The start is always included, and the end always excluded. This makes sure that s[:i] + s[i:] is always equal to s.
- For non-negative indices, the length of a slice is the difference of the indices, if both are within bounds. For example, the length of word[1:3] is 2.
- Out of range slice indexes are handled gracefully when used for slicing.
- Python strings cannot be changed — **they are immutable**.

+---+---+---+---+---+---+ 
    P |  y  |  t  |  h  |  o |  n   
+---+---+---+---+---+---+
0     1     2    3    4     5    6
-6   -5   -4   -3   -2    -1


## Mutability And Immutability:
- In object-oriented and functional programming, an **immutable object** (unchangeable object) is an object whose state cannot be modified after it is created. This is in contrast to a **mutable object** (changeable object), which can be modified after it is created.


- Strings and other concrete objects are typically expressed as immutable objects to improve readability and runtime efficiency in object-oriented programming. Immutable objects are also useful because they are inherently **thread-safe**. Other benefits are that they are simpler to understand and reason about and offer higher security than mutable objects.


![](https://cdn-images-1.medium.com/max/1600/1*uFlTNY4W3czywyU18zxl8w.png)

## Type coercion:
- **Type coercion** is the process of converting value from one type to another (such as string to number, object to boolean, and so on). Any type, be it primitive or an object, is a valid subject for type coercion.
- Implicit 
    - If either argument is a complex number, the other is converted to complex;
    - otherwise, if either argument is a floating point number, the other is converted to floating point;
    - otherwise, both must be integers and no conversion is necessary.
- Explicit
## Indentation Rules:
![indentation](https://d2mxuefqeaa7sj.cloudfront.net/s_F0FA22D7B87B56E55DA52DD8352B4C6407117E4330CCF19B6E4E19EA5116BBD3_1528393114924_indentation.jpeg)


Lines of Python code can be grouped together in blocks. You can tell when a block begins and ends from the indentation of the lines of code. There are three rules for blocks.

1. Blocks begin when the indentation increases.
2. Blocks can contain other blocks.
3. Blocks end when the indentation decreases to zero or to a containing block’s indentation.


![](https://github.com/nikhilkumarsingh/Basics-of-Python/raw/288df3455d7970e94696d025f506c0df556ad586/images/tabs_vs_spaces.jpg)

- Use 4 spaces instead of tabs. Google python style guide.



----------
# Elements of Flow Control

Flow control statements often start with a part called the *condition*, and all are followed by a block of code called the *clause*. 

## Conditions

The Boolean expressions you’ve seen so far could all be considered conditions,
which are the same thing as expressions; *condition* is just a more specific name in the context of flow control statements. 
Conditions always evaluate down to a Boolean value, True or False. A flow control statement decides what to do based on whether its condition is True or False, and almost every flow control statement uses a condition.

## Blocks of Code

Lines of Python code can be grouped together in *blocks*. You can tell when a block begins and ends from the indentation of the lines of code. There are three rules for blocks.

    1. Blocks begin when the indentation increases.
    2. Blocks can contain other blocks.
    3. Blocks end when the indentation decreases to zero or to a containing block’s indentation.

A Python program is constructed from code blocks. A *block* is a piece of Python program text that is executed as a unit. The following are blocks: a module, a function body, and a class definition. Each command typed interactively is a block. A script file (a file given as standard input to the interpreter or specified as a command line argument to the interpreter) is a code block.

## Conditional Execution


![if elif else](http://www.letustweak.com/wp-content/uploads/2015/12/flow_if_elif_else.png)



- If statement
- Elif
- Else

Nested ladder.
By default, an object is considered true unless its class defines either a __bool__() method that returns False or a __len__() method that returns zero, when called with the object. Here are most of the built-in objects considered false:

- constants defined to be false: None and False.
- zero of any numeric type: 0, 0.0, 0j, Decimal(0), Fraction(0, 1)
- empty sequences and collections: '', (), [], {}, set(), range(0)

**Ternary operator**


    on_true if [expression] else on_false



----------


## Looping constructs

Repeat your actions using loops!!

**While Loop**


![while loop python](https://csharpcorner-mindcrackerinc.netdna-ssl.com/UploadFile/75a48f/python-while-loop566/Images/1.PNG)


The while statement is used for repeated execution as long as an expression is true:

This repeatedly tests the expression and, if it is true, executes the first suite; if the expression is false (which may be the first time it is tested) the suite of the else clause, if present, is executed and the loop terminates.
A break statement executed in the first suite terminates the loop without executing the else clause’s suite. A continue statement executed in the first suite skips the rest of the suite and goes back to testing the expression.


    while expression:   # Here as long as the expression is True the statement 1
        statement 1     # and statement 2 will be executed repeatedly
        statement 2
    Example:
    x = 10
    while x > 0:
        print(x)
        x = x - 1
    output:
    10
    9
    8
    7
    6
    5
    4
    3
    2
    1



The for statement in Python differs a bit from what you may be used to in C or C++. Rather than giving the user the ability to define both the iteration step and halting condition (as C), **Python’s for statement iterates over the items of any sequence (a list or a string), in the order that they appear in the sequence.**

**Range:**
**If you do need to iterate over a sequence of numbers**, the built-in function range() comes in handy. It generates arithmetic progressions.

**Break , continue and else statement**
The break statement, like in C, breaks out of the innermost enclosing for or while loop.

Loop statements may have an else clause; it is executed when the loop terminates through exhaustion of the loop or when the condition becomes false (with while), but not when the loop is terminated by a break statement.
**Pass statement**

For Loop

- The for keyword
- A variable name
- The **in** keyword : **this tests whether or not a sequence contains a certain value.**
- A call to the range() method with up to three integers passed to it
- A colon
- Starting on the next line, an indented block of code (called the for clause)
- you can use continue and break statements only inside while and for loops. 
- Range fn accepts 1 , 2 or 3 args.

**For Loop**

    for variable in sequence:    # sequence types like string, range(), list etc.
       statement 1               # the variable will take values in the order of the
       statement 2               # sequence
    
    Example:
    for i in range(0,10):        # The second arg is not included. so it will print from 0
      print(i)                   # to 9.
    output:
    0
    1
    2
    3
    4
    5
    6
    7
    8
    9


## Functions:

You’re already familiar with the print(), input(), and len() functions. Python provides several builtin functions like these, but you can also write your own functions. A *function* is like a mini-program within a program.

The keyword **def** introduces a **function** ***definition***. It must be followed by the **function name** and the **parenthesized list of formal parameters**. The statements that form the body of the function start at the next line, and must be indented.


![](https://github.com/nikhilkumarsingh/Basics-of-Python/raw/288df3455d7970e94696d025f506c0df556ad586/images/function_syntax.jpg)



It’s good practice to include docstrings in code that you write, so make a habit of it.

This code is executed when the function is called, not when the function is first defined.


- In code, a function call is just the function’s name followed by parentheses, possibly with some number of arguments in between the parentheses.


- When the program execution reaches these calls, it will jump to the top line in the function and begin executing the code there. 


- When it reaches the end of the function, the execution returns to the line that called the function and continues moving through the code as before.
## why functions?
- Creating a new function gives you an opportunity to name a group of statements, which makes your program easier to read, understand, and debug.
- Functions can make a program smaller by eliminating repetitive code. Later, if you make a change, you only have to make it in one place.
- Dividing a long program into functions allows you to debug the parts one at a time and then assemble them into a working whole.
- Well-designed functions are often useful for many programs. Once you write and debug one, you can reuse it.


- **A major purpose of functions is to group code that gets executed multiple times. Without a function defined, you would have to copy and paste this code each time.**

When you call the print() or len() function, you pass in values, called *arguments* in this context, by typing them between the parentheses.

The return statement returns with a value from a function. return without an expression argument returns None.

## Common Built-in Functions:
- abs()
- help()
- min()
- max()
- hex() - hexadecimal representation of an integer
- bin() - binary
- oct() - octal
- id()
- input()
- int()
- float()
- str()
- print()
- bool()
- range()
- round()
- pow()
- sum()
- ord()
- len()
- type()
- dir() - Without arguments, return the list of names in the current local scope. With an argument, attempt to return a list of valid attributes for that object.

A method is a function that ‘belongs’ to an object and is named obj.methodname.

## Common str methods:
- capitalize()
- count()
- encode()
- endswith()
- expandtabs()
- find()
- format()
- isalpha()
- isdigit()
- isdecimal()
- islower()
- isupper()
- join()
- startswith()
- swapcase()
- title()

Comparison operator works with strings as well.
Python does not handle uppercase and lowercase letters the same way. All the uppercase letters come before all the lowercase letters.

## Argument

A value passed to a function (or method) when calling the function. There are two kinds of argument:

- *keyword argument*: an argument preceded by an identifier (e.g. `name=`) in a function call or passed as a value in a dictionary preceded by `**`.
- *positional argument*: an argument that is not a keyword argument. Positional arguments can appear at the beginning of an argument list and/or be passed as elements of an iterable preceded by `*`.
## Parameters

Parameters are defined by the names that appear in a function definition.

## Positional Arguments
## Default Argument Values

The most useful form is to specify a default value for one or more arguments. This creates a function that can be called with fewer arguments than it is defined to allow.
**The default values are evaluated at the point of function definition in the** ***defining*** **scope.**
****
**The default value is evaluated only once.**  (Important)

## Keyword Arguments

Functions can also be called using keyword arguments of the form `kwarg=value`.
In a function call, keyword arguments must follow positional arguments. 
All the keyword arguments passed must match one of the arguments accepted by the function and their order is not important.
No argument may receive a value more than once.

## Arbitrary Argument list

The least frequently used option is to specify that a function can be called with an arbitrary number of arguments.

## Unpacking Argument lists

The reverse situation occurs when the arguments are already in a list or tuple but need to be unpacked for a function call requiring separate positional arguments. For instance, the built-in range() function expects separate *start* and *stop* arguments. If they are not available separately, write the function call with the `*`-operator to unpack the arguments out of a list or tuple.
 
One special thing to note about parameters is that the value stored in a parameter is forgotten when the function returns. 

 When you call the len() function and pass it an argument such as `'Hello'`, the function call evaluates to the integer value 5, which is the length of the string you passed it. In general, the value that a function call evaluates to is called the *return value* of the function.
 
 A return statement consists of the following:

- The return keyword
- The value or expression that the function should return.
-  **Functions that return values can be used in expressions.**

 
If there is nothing explicitly returned, the special value None is returned. This is a fairly common error:
**Warning** If you see a ‘None’ is your printed output where you do not expect it, it is likely that you have printed the return value of a function that did not return anything explicitly!

## Scoping Rules

So far, all of our code examples have had only one variable with a particular name. However, in real programs—which may be quite large and developed by multiple people—we may have many different variables with the same name. This possibility means that we need rules to determine which variable a particular name refers to. These rules are based on the notion of *scope*.

**The scope of a variable is the region of code in which it is visible. Within a variable’s scope, its name may refer to it. Outside of a variable’s scope, nothing can refer to it directly.**


![Scope resolution rule in python](https://sebastianraschka.com/images/blog/2014/scope_resolution_legb_rule/scope_resolution_1.png)


The *execution* of a function introduces a new symbol table used for the local variables of the function. More precisely, all variable assignments in a function store the value in the local symbol table; whereas variable references first look in the local symbol table, then in the local symbol tables of enclosing functions, then in the global symbol table, and finally in the table of built-in names.


- At top level a symbol table keeps track of all the names defined at that level and their bindings.
- when a function is called a new symbol table is created. This table keeps track of all names defined within the function including the formal parameters and their current bindings. 
- If a  function is called from within the function body yet another table is created.
- **When the function  completes its symbol table goes away**.

Ideally, you should write your code such that you have at most one variable by any particular name in scope at a time (related to this point: you should name your variables meaningfully—**x** is seldom a good name for a variable, unless of course it represent the **x**-coordinate of a point or something similar). However, you should still know what the rule is, as it is common to many programming languages. You may come across code that has multiple variables of the same name in scope at some point and need to understand how to read it.

## Lambda Expressions

**Small anonymous functions created with the lambda keyword consisting of a single expression which is evaluated when the function is called.**

Lambda functions can be used wherever function objects are required. They are syntactically restricted to a single expression. Semantically, they are just syntactic sugar for a normal function **definition.** **Like nested function definitions, lambda functions can reference variables from the containing scope.**

![](https://camo.githubusercontent.com/07118492776a784c00844ad98ca7c0b5c44679ea/68747470733a2f2f692e696d67666c69702e636f6d2f3231627771362e6a7067)



**lambda args: expressions**

**Lambda functions can have any number of arguments but only one expression. The expression is evaluated and returned.**

Used with filter(), map() etc.

# Closures


![closures](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT01aMAD83rIIUTNWqD5zDiOqVf-7hyAepVbEynmxCYOvfKLE_M)


A Closure is a function object that remembers values in enclosing scopes even if they are not present in memory.
A **Nested Function** is a function defined inside another function. It's very important to note that the nested functions can access the variables of the enclosing scope.


----------
## Data Structures:
## what are data structures?

A **data structure** is a data organization and storage format that enables efficient access and modification. More precisely, a data structure is a collection of data values, the relationships among them, and the functions or operations that can be applied to the data. 

It’s a group of data that can be processed as a single unit. This group of data may be of similar or dissimilar data types.

## Types of Data structure
- Linear
- Non Linear


## Linear Data strucures

In a linear data structure, the elements are stored in sequential order. Exmaple: array, list, stack, queue.

## Non Linear Data structure

In a non linear data structure, no sequential order is followed. Example  tree, graphs.


## List:
![List](http://images2.memedroid.com/images/UPLOADED83/531616f60a444.jpeg)


Python has a number of *compound* data types, used to group together other values. The most versatile is the *list*, which can be written as a list of comma-separated values between square brackets. 


    [1,2,'hello', 2.3]

**Lists might contain items of different types, but usually the items all have the same type.**
**Some common methods.**

Lists can be indexed and sliced like strings.

All slice operations return a new list containing the requested elements.
Lists also supports concatenation.

**Lists are mutable data structure type.**
=> Assignments to slices will alter the list.

You can also nest a list.


| Method Name                       | action                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| append(x)                         | Add an item to the end of the list.                                                                                                                                                                                                                                                                                                                                                                        |
| insert(i,x)                       | Insert an item at a given position.                                                                                                                                                                                                                                                                                                                                                                        |
| remove(x)                         | Remove the first item from the list whose value is *x*. It is an error if there is no such item.                                                                                                                                                                                                                                                                                                           |
| pop(i)                            | Remove the item at the given position in the list, and return it. If no index is specified, `a.pop()` removes and returns the last item in the list.                                                                                                                                                                                                                                                       |
| clear()                           | Remove all items from the list.                                                                                                                                                                                                                                                                                                                                                                            |
| index(x,[, *start*[, *end*]])     | Return zero-based index in the list of the first item whose value is *x*. Raises a ValueError if there is no such item.<br><br>The optional arguments *start* and *end* are interpreted as in the slice notation and are used to limit the search to a particular subsequence of the list. The returned index is computed relative to the beginning of the full sequence rather than the *start* argument. |
| count(x)                          | Return the number of times *x* appears in the list.                                                                                                                                                                                                                                                                                                                                                        |
| sort(*key=None*, *reverse=False*) | Sort the items of the list in place                                                                                                                                                                                                                                                                                                                                                                        |
| copy()                            | Return a shallow copy of the list.                                                                                                                                                                                                                                                                                                                                                                         |

## List as Stacks

A stack is  a data structure whose elements are accessed according to the **“LAST-IN-FIRST-OUT” (LIFO)**  principle. This is because in a stack, insertion and deletion of elements can only take place at one end, called **top** of the stack.


![stack](https://d2mxuefqeaa7sj.cloudfront.net/s_F0FA22D7B87B56E55DA52DD8352B4C6407117E4330CCF19B6E4E19EA5116BBD3_1529029087120_file.png)

## Operations on stack
- Push - Adding(inserting) new elements in a stack list is called a push operation.
- Pop - Removing(deleting) an element from the stack.


![Push and Pop visualization.](https://upload.wikimedia.org/wikipedia/commons/b/b4/Lifo_stack.png)


Use append and pop  methods on a list without params. To make it work like a classical stack.

## List as Queues

A queue is a data structure whose elements are accessed according to the **“FIRST-IN-FIRST-OUT”(FIFO)** principle.

![Queue](http://static.flickr.com/2331/1534356662_f97bada3ae.jpg)

## Operations on Queue
- Enqueue - Adding(inserting) new elements in a queue list is called an Enqueue operation.
- Dequeue - Removing(deleting) an element from the queue.

It is also possible to use a list as a queue, where the first element added is the first element retrieved (“first-in, first-out”); however, lists are not efficient for this purpose. 

While appends and pops from the end of list are fast, doing inserts or pops from the beginning of a list is slow (because all of the other elements have to be shifted by one).


## List Comprehensions:



![List comprehension](https://python-3-patterns-idioms-test.readthedocs.io/en/latest/_images/listComprehensions.gif)




- List comprehensions provide a concise way to create lists. Common applications are to make new lists **where each element is the result of some operations applied to each member of another sequence or iterable,** or to create a subsequence of those elements that satisfy a certain condition.
- A list comprehension consists of brackets containing an expression followed by a for clause, then zero or more for or if clauses. The result will be a new list resulting from evaluating the expression in the context of the for and if clauses which follow it. 

Discuss side effects and then list comprehensions optimisation and elegance.

Example:  [(x, y) for x in [1,2,3] for y in [4,2,1] if x != y]

NOTE: There is a subtlety when the sequence is being modified by the loop (this can only occur for mutable sequences, i.e. lists). An internal counter is used to keep track of which item is used next, and this is incremented on each iteration. When this counter has reached the length of the sequence the loop terminates. 
This means that if the suite deletes the current (or a previous) item from the sequence, the next item will be skipped (since it gets the index of the current item which has already been treated). Likewise, if the suite inserts an item in the sequence before the current item, the current item will be treated again the next time through the loop. This can lead to nasty bugs that can be avoided by making a temporary copy using a slice of the whole sequence.

**Use of del Statement**

There is a way to remove an item from a list given its index instead of its value: the del statement. This differs from the `pop()` method which returns a value. The del statement can also be used to remove slices from a list or clear the entire list.


## Tuples and Sequence types:
## Sequences:

There are three basic sequence types: **lists, tuples, and range objects.**

**Common functions of sequence types**:

This table lists the sequence operations sorted in ascending priority. In the table, *s* and *t* are sequences of the same type, *n*, *i*, *j* and *k* are integers and *x* is an arbitrary object that meets any type and value restrictions imposed by *s*.

| x in s               | True if an item of s is equal to x, else False                                           |
| -------------------- | ---------------------------------------------------------------------------------------- |
| x not in s           | False if an item of s is equal to x, else True                                           |
| s + t                | the concatenation of *s* and *t*                                                         |
| s * n or n * s       | equivalent to adding *s* to itself *n* times                                             |
| s[i]                 | *i*th item of *s*, origin 0                                                              |
| s[i:j]               | slice of *s* from *i* to *j*                                                             |
| s[i:j:k]             | slice of *s* from *i* to *j* with step *k*                                               |
| len(s)               | length of *s*                                                                            |
| min(s)               | smallest item of *s*                                                                     |
| max(s)               | largest item of *s*                                                                      |
| s.index(x[, i[, j]]) | index of the first occurrence of *x* in *s* (at or after index *i* and before index *j*) |
| s.count(x)           | total number of occurrences of *x* in *s*                                                |


**Tuples**
A tuple consists of a number of values separated by commas.

    (2,'hi',2.2)      #tuple example

Tuples may seem similar to lists, they are often used in different situations and for different purposes. **Tuples are immutable, and usually contain a heterogeneous sequence of elements that are accessed via unpacking** or indexing or even by attribute in the case of namedtuples. 

**It is not possible to assign to the individual items of a tuple,** however it is possible to create tuples which contain mutable objects, such as lists.

Lists are mutable, and their elements are usually homogeneous and are accessed by iterating over the list.

A special problem is the construction of tuples containing 0 or 1 items: the syntax has some extra quirks to accommodate these. 
Empty tuples are constructed by an empty pair of parentheses; a tuple with one item is constructed by following a value with a comma (it is not sufficient to enclose a single value in parentheses). 


    >>> empty = ()   #Empty tuple
    >>> singleton = 'hello',         #tuple with single element

Tuple packing and unpacking.
**Packing**
The statement `t = 12345, 54321, 'hello!'` is an example of *tuple packing*: the values `12345`, `54321` and `'hello!'` are packed together in a tuple.

**Unpacking**

    t = 12345, 54321, 'hello!'       #packing
    x, y, z = t                      #unpacking, here x will be 12345, y will be 54321 and                                  # z will be 'hello'
## Sets:

 A set is an unordered collection with no duplicate elements. 
 Basic uses include membership testing and eliminating duplicate entries. 
 Set objects also support mathematical operations like union, intersection, difference, and symmetric difference.
The `[set()](https://docs.python.org/3/library/stdtypes.html#set)` function can be used to create sets. 
Note: to create an empty set you have to use `set()`, not `{}`; the latter creates an empty dictionary.

Some common set methods:

- add()
- clear()
- difference()
- discard() - Remove element if present else do nothing
- intersection()
- union()
- isdisjoint()
- issuperset()
- issubset()
- pop() 
- remove()
## Dictionary:

Unlike sequences, which are indexed by a range of numbers, **dictionaries are indexed by** ***keys*****, which can be any immutable type; strings and numbers can always be keys**. 

Note: Tuples can be used as keys if they contain only strings, numbers, or tuples; if a tuple contains any mutable object either directly or indirectly, it cannot be used as a key. 

You can’t use lists as keys, since lists can be modified in place using index assignments, slice assignments, or methods like `append()` and `extend()`.

It is best to think of a dictionary as an unordered set of *key: value* pairs, with the requirement that the **keys are unique (within one dictionary).** A pair of braces creates an empty dictionary: `{}`.

Keypoints:


- The main operations on a dictionary are storing a value with some key and extracting the value given the key. 
- It is also possible to delete a key:value pair with `del`. 
- If you store using a key that is already in use, the old value associated with that key is forgotten. 
- It is an error to extract a value using a non-existent key.

Some common dictionary methods:

- get()
- items()
- keys()
- pop() — remove specified key and return the corresponding value. If key is not found, dictionary is returned if given, otherwise KeyError is raised
- values()
- clear()
- popitem() — remove and return some (key, value) pair as a 2-tuple; but raise KeyError if D is empty.

I**mproved Looping Techniques:**


- When looping through a sequence, the position index and corresponding value can be retrieved at the same time using the `[enumerate()](https://docs.python.org/3/library/functions.html#enumerate)` function.
- When looping through dictionaries, the key and corresponding value can be retrieved at the same time using the items() method.
- To loop over a sequence in reverse, first specify the sequence in a forward direction and then call the `[reversed()](https://docs.python.org/3/library/functions.html#reversed)` function.
- To loop over a sequence in sorted order, use the `[sorted()](https://docs.python.org/3/library/functions.html#sorted)` function which returns a new sorted list while leaving the source unaltered.


----------
# Modules
![Modules](https://www.opencartwebdevelopment.co.uk/wp-content/uploads/2016/05/modules-375x300.png)



## why use modules?

As your program gets longer, you may want to split it into several files for easier maintenance. You may also want to use a handy function that you’ve written in several programs without copying its definition into each program.

To support this, **Python has a way to put definitions in a file and use them in a script** or in an interactive instance of the interpreter. Such a file is called a *module*; **definitions from a module can be** ***imported*** **into other modules or into the** ***main*** **module**.

**Modules refer to a file containing Python statements and definitions.**

A file containing Python code, for e.g.: `example.py`, is called a module and its module name would be `example`.
We use modules to break down large programs into small manageable and organized files. Furthermore, **modules provide reusability of code**.
Definitions from a module can be *imported* into other modules or into the *main* module.
Python comes with a library of standard modules.

## Some keypoints:
- **A module can contain executable statements as well as function definitions.** These statements are intended to initialize the module. **They are executed only the** ***first*** **time the module name is encountered in an import statement.**


- **Each module has its own private symbol table, which is used as the global symbol table by all functions defined in the module.** Thus, the author of a module can use global variables in the module without worrying about accidental clashes with a user’s global variables.


- import * , imports all names except those beginning with an underscore (`_`). In most cases Python programmers do not use this facility since it introduces an unknown set of names into the interpreter, possibly hiding some things you have already defined.


- If the module name is followed by `as`, then the name following `as` is bound directly to the imported module.
## How python finds modules?
- It first looks at built-in modules.
- Then looks in the directory of the current module,  then looks for  it  in a list of directories in the environment variable **PATH**.
## Executing modules as a script
- Set special variabel “name” id set to main then pass args form comand line.


## Packages:

Packages are a way of structuring Python’s module namespace by using “dotted module names”. For example, the module name `A.B` designates a submodule named `B` in a package named `A`.

The `__init__.py` file is required to make Python treat the directories as containing packages.

The `import` statement first tests whether the item is defined in the package; if not, it assumes it is a module and attempts to load it. If it fails to find it, an ImportError exception is raised.


----------
# Input/output
## Output

String formatting:

# Files

**File is a named location on disk to store related information. It is used to permanently store data in a non-volatile memory (e.g. hard disk).**

**The default is reading in text mode. In this mode, we get strings when reading from the file.**
On the other hand, binary mode returns bytes and this is the mode to be used when dealing with non-text files like image or exe files.

## Reading and Writing Files
    f = open('filename', 'mode')
- The first argument is a string containing the filename. 
- The second argument is another string containing a few characters describing the way in which the file will be used.
## Modes
- *mode* can be `'r'` when the file will only be read.
-  'w' for only writing (an existing file with the same name will be erased).
-  'a' opens the file for appending; any data written to the file is automatically added to the end.
- 'r+' opens the file for both reading and writing. 


| Character | Meaning                                                         |
| --------- | --------------------------------------------------------------- |
| 'r'       | open for reading (default)                                      |
| 'w'       | open for writing, truncating the file first                     |
| 'x'       | open for exclusive creation, failing if the file already exists |
| 'a'       | open for writing, appending to the end of the file if it exists |
| 'b'       | binary mode                                                     |
| 't'       | text mode (default)                                             |
| '+'       | open a disk file for updating (reading and writing)             |


The *mode* argument is optional; `'r'` will be assumed if it’s omitted.

In text mode (the default, or when `'t'` is included in the *mode* argument), the contents of the file are returned as str, the bytes having been first decoded using a platform-dependent encoding or using the specified *encoding* if given.

The best way to do this is using the `with` statement. This ensures that the file is closed when the block inside `with` is exited.

**Note**: 

- It is good practice to use the `with` keyword when dealing with file objects. 
- The advantage is that the file is properly closed after its suite finishes, even if an exception is raised at some point.
- Using `with` is also much shorter than writing equivalent `try`-`finally` blocks.
- If you’re not using the `with` keyword, then you should call `f.close()` to close the file and immediately free up any system resources used by it. 
- If you don’t explicitly close a file, Python’s garbage collector will eventually destroy the object and close the open file for you, but the file may stay open for a while. 
- Another risk is that different Python implementations will do this clean-up at different times.


## Methods of file objects:
- **read([size])** —  To read a file’s contents, call `f.read(size)`, which reads some quantity of data and returns it as a string (in text mode) or bytes object (in binary mode). If the end of the file has been reached, `f.read()` will return an empty string (`''`).
- **readline()** — `f.readline()` reads a single line from the file; a newline character (`\n`) is left at the end of the string, and is only omitted on the last line of the file if the file doesn’t end in a newline. if `f.readline()` returns an empty string, the end of the file has been reached, while a blank line is represented by `'\n'`, a string containing only a single newline.
- **write(string)** — writes the contents of *string* to the file, and return the number of characters written.
- **seek(offset, reference point) —** To change the file object’s position, use `f.seek(offset, from_what)`. The position is computed from adding *offset* to a reference point; the reference point is selected by the *from_what* argument. A *from_what* value of 0 measures from the beginning of the file, 1 uses the current file position, and 2 uses the end of the file as the reference point. *from_what* can be omitted and defaults to 0, using the beginning of the file as the reference point.


----------
# Errors and Exceptions

There are (at least) two distinguishable kinds of errors: *syntax errors* and *exceptions*.
Syntax errors are also known as parsing errors.

## Exceptions

Even if a statement or expression is syntactically correct, it may cause an error when an attempt is made to execute it. Errors detected during execution are called *exceptions* and are not unconditionally fatal.

# Handling Exceptions
## try
- First, the *try clause* (the statement(s) between the `try` and `except` keywords) is executed.
- If no exception occurs, the *except clause* is skipped and execution of the `try` statement is finished.
- If an exception occurs during execution of the try clause, the rest of the clause is skipped. Then if its type matches the exception named after the `except` keyword, the except clause is executed, and then execution continues after the `try` statement.
- If an exception occurs which does not match the exception named in the except clause, it is passed on to outer `try` statements; if no handler is found, it is an *unhandled exception* and execution stops with a message.

A `try` statement may have more than one except clause, to specify handlers for different exceptions. At most one handler will be executed. Handlers only handle exceptions that occur in the corresponding try clause, not in other handlers of the same `try` statement. An except clause may name multiple exceptions as a parenthesized tuple


     except (RuntimeError, TypeError, NameError):
    ...     pass



- The last except clause may omit the exception name(s), to serve as a wildcard. Use this with extreme caution, since it is easy to mask a real programming error in this way! It can also be used to print an error message and then re-raise the exception (allowing a caller to handle the exception as well)
- The try … except statement has an optional *else clause*, which, when present, must follow all except clauses. It is useful for code that must be executed if the try clause does not raise an exception.
- Exception handlers don’t just handle exceptions if they occur immediately in the try clause, but also if they occur inside functions that are called (even indirectly) in the try clause
## Concrete exceptions:

The following exceptions are the exceptions that are usually raised.

| Exception            |                                                                                                                                                                                                             |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EOFError`           | Raised when the input() function hits an end-of-file condition (EOF) without reading any data.                                                                                                              |
| `FloatingPointError` | Raised when a floating point operation fails.                                                                                                                                                               |
| `ImportError`        | Raised when the import statement has troubles trying to load a module. Also raised when the “from list” in `from ... import` has a name that cannot be found.                                               |
| `KeyboardInterrupt`  | Raised when the user hits the interrupt key (normally Control-C or Delete).                                                                                                                                 |
| `NameError`          | Raised when a local or global name is not found.                                                                                                                                                            |
| `MemoryError`        | Raised when an operation runs out of memory but the situation may still be rescued (by deleting some objects).                                                                                              |
| `OSError`            | This exception is raised when a system function returns a system-related error, including I/O failures such as “file not found” or “disk full” (not for illegal argument types or other incidental errors). |
| `SyntaxError`        | Raised when the parser encounters a syntax error.                                                                                                                                                           |
| `TypeError`          | Raised when an operation or function is applied to an object of inappropriate type. The associated value is a string giving details about the type mismatch.                                                |



## Raising Exceptions

The `raise` statement allows the programmer to force a specified exception to occur.
The sole argument to `raise` indicates the exception to be raised. This must be either an exception instance or an exception class (a class that derives from `Exception`). If an exception class is passed, it will be implicitly instantiated by calling its constructor with no arguments.

    raise ValueError  # shorthand for 'raise ValueError()'

If you need to determine whether an exception was raised but don’t intend to handle it, a simpler form of the `raise` statement allows you to re-raise the exception.

    try:
    ...     raise NameError('HiThere')
    ... except NameError:
    ...     print('An exception flew by!')
    ...     raise



----------
# Object Oriented python
- we used objects extensively till now, but our style of programming has been strictly procedural. 
- Python is a multiparadigm language—it allows us to program in procedural, object-oriented, and function- al style, or in any mixture of styles, since it does not force us to program in any one particular way.
## What is object oriented programming?

**Object-oriented programming** (**OOP**) is a programming paradigm based on the concept of "objects", which may contain data, in the form of fields, often known as *attributes;* and code, in the form of procedures, often known as *methods.*
In OOP, each object can receive messages, process data, and send messages to other objects.


## What are Objects?

Objects are a way of data abstraction. They have an internal representation through data attributes and a way of interacting through methods. Methods defines some behaviour but hide the implementation.
Example: A real world entity like a car or a toy. And already used data type lists.

- Every object we have seen has a certain type.
- Every object has two basic things. Some data representation and how to interact with that object.
## OOP
- Everything in python is an object of some type.
- We can create new objects of some type.
- We can manipulate objects.
- We can destroy objects.


## Class

Classes provide a means of bundling data and functionality together. 


## Creating your own types with classes.


- Creating a new class creates a new *type* of object, allowing new *instances* of that type to be made.
- Each class instance can have attributes attached to it for maintaining its state.
- Class instances can also have methods (defined by its class) for modifying its state.
- It is basically is a blueprint to create objects.


## Creating a class:
- Define the class name.
- Define the class attributes.

Syntax example:

    class ClassName:
        <statement-1>
        .
        .
        .
        <statement-N>
    #Example of a minimal class
    class Firstclass:
        pass

Class definitions, like function definitions (`def` statements) must be executed before they have any effect.

When a class definition is entered, a new namespace is created, and used as the local scope — thus, all assignments to local variables go into this new namespace.


## Using a class:
- Create new instances of the class.
- Do operations defined in the class.


## Using an object:
- We use dot operator to access the instance variables of an object.
- We use dot operator to call a method on that object.


## Class Instantiation


- Class objects support two kinds of operations: attribute references and instantiation.
- *Attribute references* use the standard syntax used for all attribute references in Python: `obj.name`.
- Class attributes can also be assigned to.
- When a class defines an `__init__()` method, class instantiation automatically invokes `__init__()` for the newly-created class instance.
- Class *instantiation* uses function notation. 
- Just pretend that the class object is a parameterless function that returns a new instance of the class.

Example:

    x = MyClass()

creates a new *instance* of the class Myclass and assigns this object to the local variable `x`.
The instantiation operation (“calling” a class object) creates an empty object. 


## Objects with Initial state defined


- Many classes like to create objects with instances customized to a specific initial state. Therefore a class may define a special method named `__init__()`.
- When a class defines an `__init__()` method, class instantiation automatically invokes `__init__()` for the newly-created class instance.


## Objects
- The only operations understood by instance objects are attribute references. There are two kinds of valid attribute names: **data attributes** and **methods**.
- Data attributes need not be declared; like local variables, they spring into existence when they are first assigned to.
- A method is a function that “belongs to” an object.


## Class and instance variables

Data attributes of an instance are called instance variables.
**Instance variables** are for **data unique to each instance** and **class variables** are for attributes and methods **shared by all instances of the class**.


- Any function object that is a class attribute defines a method for instances of that class. 
- It is not necessary that the function definition is textually enclosed in the class definition: assigning a function object to a local variable in the class is also ok.
- Methods may call other methods by using method attributes of the `self` argument.


    """ This class implements a coordinate style points wih methods like distance and coordinate addition, subtraction """
    class coordinate:
        def __init__(self, x,y):
            self.x = x
            self.y = y
        def __str__(self):
            return '('+str(self.x) + ',' + str(self.y)+')'
        def __add__(self, other):
            return '(' + str(self.x + other.x) + ',' + str(self.y + other.y)+')'
        def distance(self, other):
            x_diff_sq =  (self.x - other.x)**2
            y_diff_sq = (self.y - other.y)**2
            return (x_diff_sq + y_diff)**0.5
    c = coordinate(5,10)
    d = coordinate(2,6)
    # Two way of accessing the distance method.
    print(c.distance(d))
    print(coordiante.distance(c,d))
    


----------
## Inheritance

It is the mechanism of basing an object or class upon another object (prototypical inheritance) or class (class-based inheritance), retaining similar implementation. In most class-based object-oriented languages, an object created through inheritance (a "child object") acquires all the properties and behaviors of the parent object.


- The name `BaseClassName` must be defined in a scope containing the derived class definition.
- Execution of a derived class definition proceeds the same as for a base class. 
- When the class object is constructed, the base class is remembered. This is used for resolving attribute references: if a requested attribute is not found in the class, the search proceeds to look in the base class. 
- This rule is applied recursively if the base class itself is derived from some other class.

There’s nothing special about instantiation of derived classes: `DerivedClassName()` creates a new instance of the class. Method references are resolved as follows: the corresponding class attribute is searched, descending down the chain of base classes if necessary, and the method reference is valid if this yields a function object.

Python has two built-in functions that work with inheritance:

- Use `isinstance()` to check an instance’s type: `isinstance(obj, int)` will be `True` only if `obj.__class__` is `int` or some class derived from `int`.
- Use `issubclass()` to check class inheritance: `issubclass(bool, int)` is `True` since `bool` is a subclass of `int`. However, `issubclass(float, int)` is `False` since `float` is not a subclass of `int`.

Python supports two types of inheritance.

- Multilevel inheritance
- Multiple inheritance


----------
## Private variables:

“Private” instance variables that cannot be accessed except from inside an object don’t exist in Python. However, there is a convention that is followed by most Python code: a name prefixed with an underscore (e.g. `_spam`) should be treated as a non-public part of the API (whether it is a function, a method or a data member). It should be considered an implementation detail and subject to change without notice.

Any identifier of the form `__spam` (at least two leading underscores, at most one trailing underscore) is textually replaced with `_classname__spam`, where `classname` is the current class name with leading underscore(s) stripped.



----------
# Standard Library
## Random

This module implements pseudo-random number generators for various distributions.
The function `[random()](https://docs.python.org/3/library/random.html#random.random)`,  generates a random float uniformly in the semi-open range [0.0, 1.0).

## Some useful functions
- random.randrange()
- random.randint()
- random.choice(seq)
- random.choices(population , weights=None , k=1) → returns a *k* sized list of elements chosen from the *population* with replacement.
- random.shuffle(seq)
- random.sample(seq , k) →  returns a *k* length list of unique elements chosen from the population sequence or set. Used for random sampling without replacement.


    import random
    deck = 'ace two three four'.split()
    random.shuffle(deck)                        # Shuffle a list
    print(deck)
    
    random.sample([10, 20, 30, 40, 50], k=4)
## Sqlite

SQLite is a C library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language. Some applications can use SQLite for internal data storage. It’s also possible to prototype an application using SQLite and then port the code to a larger database such as PostgreSQL or Oracle.

## Storage Classes and Datatypes

Each value stored in an SQLite database (or manipulated by the database engine) has one of the following storage classes:

- **NULL**. The value is a NULL value.
- **INTEGER**. The value is a signed integer, stored in 1, 2, 3, 4, 6, or 8 bytes depending on the magnitude of the value.
- **REAL**. The value is a floating point value, stored as an 8-byte IEEE floating point number.
- **TEXT**. The value is a text string, stored using the database encoding (UTF-8, UTF-16BE or UTF-16LE).
- **BLOB**. The value is a blob of data, stored exactly as it was input.



    import sqlite3
    conn = sqlite3.connect('example.db')
    c = conn.cursor()
    
    # Create table
    c.execute('''CREATE TABLE stocks
                 (date text, trans text, symbol text, qty real, price real)''')
    
    # Insert a row of data
    c.execute("INSERT INTO stocks VALUES ('2006-01-05','BUY','RHAT',100,35.14)")
    
    # Save (commit) the changes
    conn.commit()
    # To print one row
    print(c.fetchone())
    # To print all rows
    print(c.fetchall())
    # We can also close the connection if we are done with it.
    # Just be sure any changes have been committed or they will be lost.
    conn.close()
## Regular Expressions

Regular expressions (called REs, or regexes, or regex patterns) are essentially a tiny, highly specialized programming language embedded inside Python and made available through the `re` module.
using this little language, you specify the rules for the set of possible strings that you want to match;
You can then ask questions such as “Does this string match the pattern?”, or “Is there a match for the pattern anywhere in this string?”.

## Meta characters
    . ^ $ * + ? { } [ ] \ | ( )


| meta character | usecase                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [ ]            | They’re used for specifying a character class, which is a set of characters that you wish to match. Characters can be listed individually, or a range of characters can be indicated by giving two characters and separating them by a `'-'`. For example, `[abc]` will match any of the characters `a`, `b`, or `c`; this is the same as `[a-c]`, which uses a range to express the same set of characters. |
| ^              | You can match the characters not listed within the class by *complementing* the set.                                                                                                                                                                                                                                                                                                                         |
| /              | To excape metacharacters use backslash.                                                                                                                                                                                                                                                                                                                                                                      |
| /d             | Matches any decimal digit; this is equivalent to the class `[0-9]`.                                                                                                                                                                                                                                                                                                                                          |
| /D             | Matches any non-digit character; this is equivalent to the class `[^0-9]`.                                                                                                                                                                                                                                                                                                                                   |
| /s             | Matches any whitespace character; this is equivalent to the class `[ \t\n\r\f\v]`.                                                                                                                                                                                                                                                                                                                           |
| /S             | Matches any non-whitespace character; this is equivalent to the class `[^ \t\n\r\f\v]`.                                                                                                                                                                                                                                                                                                                      |
| /w             | Matches any alphanumeric character; this is equivalent to the class `[a-zA-Z0-9_]`.                                                                                                                                                                                                                                                                                                                          |
| /W             | Matches any non-alphanumeric character; this is equivalent to the class `[^a-zA-Z0-9_]`.                                                                                                                                                                                                                                                                                                                     |
| .              | It matches anything except a newline character.                                                                                                                                                                                                                                                                                                                                                              |
| *              | It specifies that the previous character can be matched zero or more times, instead of exactly once.                                                                                                                                                                                                                                                                                                         |
| +              | It matches one or more times.                                                                                                                                                                                                                                                                                                                                                                                |
| ?              | The question mark character, `?`, matches either once or zero times; you can think of it as marking something as being optional.                                                                                                                                                                                                                                                                             |
| {m,n}          | *m* and *n* are decimal integers. This qualifier means there must be at least *m* repetitions, and at most *n*.                                                                                                                                                                                                                                                                                              |

## Compiling regular expressions

Regular expressions are compiled into pattern objects, which have methods for various operations such as searching for pattern matches or performing string substitutions.


## Matching and searching

The re.search() method takes a regular expression pattern and a string and searches for that pattern within the string. If the search is successful, search() returns a match object or None otherwise.

Therefore, the search is usually immediately followed by an if-statement to test if the search succeeded, as shown in the following example which searches for the pattern 'word:' followed by a 3 letter word:


    str = 'an example word:cat!!'
    match = re.search(r'word:\w\w\w', str)
    # If-statement after search() tests if it succeeded
    if match:
      print 'found', match.group() ## 'found word:cat'
    else:
      print 'did not find'

