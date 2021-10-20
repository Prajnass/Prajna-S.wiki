****Variables, expression, and statements****

1.Values and types

A value is one of the basic things a program works with, like a letter or a number. The values we have seen so far is 1,2, and "Hello, World!". These values belong to different types:2 is an integer, and "Hello, World"! is a string.
The print statement also works for integers. We use python command to start the interpreter.


python
>>>print(4)
4
If we are not sure what type a value has, the interpreter can tell us.

>>>type("Hello, World')
<class 'str'>
>>>type(17)
<class 'int'>
>>>type(3.2)
<class 'float'>

**If the values are like "17" and "32"? They look like numbers, but they are in quotation marks like strings.**
>>>type('17')
<class 'str'>
>>>type('3.2')
<class 'str'>
They are strings.

2.Variables

One of the most powerful features of a programming language is the ability to manipulate variables. A variable is a name that refers to a values.
>>> message = 'And now for something completely different'
>>> n = 17
>>> pi = 3.1415926535897931
This example makes three assignments. The first assigns a string to a new variable named message; the second assigns the integer 17 to n; the third assigns the (approximate) value of 3.14 to pi.
To display the value of a variable, you can use a print statement:
>>> print(n)
17
>>> print(pi)
3.141592653589793

3.Variables names and keywords

Programmers generally choose names for their variables that are meaningful and document what the variable is used for. Variable names can be arbitrarily long. They can contain both letters and numbers, but they cannot start with a number. It is legal to use uppercase letters, but it is
a good idea to begin variable names with a lowercase letter (you’ll see why later).The underscore character ( _ ) can appear in a names.

If we give a variable an illegal name, we get a syntax error:

>>> 76trombones = 'big parade'
SyntaxError: invalid syntax
>>> more@ = 1000000
SyntaxError: invalid syntax
>>> class = 'Advanced Theoretical Zymurgy'
SyntaxError: invalid syntax

Python reserves 35 keywords:

and        del     from     None      True
as         elif    global   nonlocal  try
assert     else    if       not       while
break      except  import   or        with
class      False   in       pass      yield
continue   finally is       raise     async
def        for     lambda   return    await

4. Statements

A statement is a unit of code that the Python interpreter can execute. We have seen two kinds of statements: print being an expression statement and assignment.

For example, 
print(1)
x = 2
print(x)
produces the output
1
2
The assignment statement produces no output.

5.Operators and Operands

Operators are special symbols that represent computations like addition and multiplication. The values the operator is applied to are called operands.
The operators +, -, *, /, and ** perform addition, subtraction, multiplication, division, and exponentiation, as in the following examples:

20+32
hour-1
hour*60+minute
minute/60
5**2
(5+9)*(15-7)

6.Expressions

An expression is a combination of values, variables, and operators. A value all by itself is considered an expression, and so is a variable, so the following are all legal expressions (assuming that the variable x has been assigned a value):
17
x
x + 17

If you type an expression in interactive mode, the interpreter evaluates it and displays the result:
>>> 1 + 1
2

7.Modulus Operator

The modulus operator works on integers and yields the remainder when the first operand is divided by the second. In Python, the modulus operator is a percent sign (%). The syntax is the same as for other operators:

>>> quotient = 7 // 3
>>> print(quotient)
2
>>> remainder = 7 % 3
>>> print(remainder)
1
So 7 divided by 3 is 2 with 1 left over.

8.String operations

The + operator works with strings, but it is not addition in the mathematical sense. Instead it performs concatenation, which means joining the strings by linking them end to end. For example:
>>> first = 10
>>> second = 15
>>> print(first+second)
25

>>> first = '100'
>>> second = '150'
>>> print(first + second)
100150

The * operator also works with strings by multiplying the content of a string by
an integer. For example:
>>> first = 'Test '
>>> second = 3
>>> print(first * second)
Test Test Test








