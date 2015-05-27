# Chapter 2
Welcome to chapter2 of [Let's Learn Python](https://github.com/zerosignal0/lets-learn-python)

In this chapter we will be introducing your to basic data-types, expressions, statements and variables which are all  common basics to most programming languages. 

We will start out here in order to help you understand how to write the simplest of applications, in order to move onto more complex usage with more advance applications.

For this chapter, we will be using the interactive interpreter to provide you with real time feedback of what you are doing. 

To open a new interactive shell, open a new terminal / powershell and type the following:

## linux/OSX
```bash
python3
```
## Windows
```bash
c:\Python34\python.exe
```

# Expressions

Expressions are a piece of literal data which represent something such as a string, a integer or a class.  Expressions are comprised of the following:

## Identifiers
```
identifier	::=	(letter|"_") (letter | digit | "_")*
letter	::=	lowercase | uppercase
lowercase	::=	"a"..."z"
uppercase	::=	"A"..."Z"
digit	::=	"0"..."9"
```

## Literals
Literals are notations for constant values of some built-in types.


## Operators
```
+       -       *       **      /       //      %
<<      >>      &       |       ^       ~
<       >       <=      >=      ==      !=      <>
```
The comparison operators <> and != are alternate spellings of the same operator. != is the preferred spelling; <> is obsolescent.

The most basic example of an expression in python is the following:

```shell
>>> 1
1
```

In the above output, we have expressed the integer 1 by simply typing the number 1 and pressing enter.  This is an expression that evaluates to itself.  

Another example of a expression would be an arrhythmic expression like the following:

```shell
>>> 1+2
3
```

In the above output, we have expressed the arrhythmic expression with 2 liters (1,2) and have also applied an arithmetic  operator (+).

Expressions aren't just for numbers though, strings are also included within expressions, such as:

```shell
>>> 'hello' + 'world'
'helloworld'
```

As you can see from the above output, we have provided 2 literal strings, "hello" and "world", applied an addition operator and yielded the resulting concatenated string 'helloworld'.  Also note that I have placed the strings in single quotes.  You can place them in single or double interchangeably for expressions without any issues.

Another type of an expression a Boolean expression.  Boolean expressions are an evaluation that provides a True/False answer.  An example would be the following:

```shell
>>> 100 > 200
False
```

There are more variations of expressions, however for now we will use these string, integer and Boolean examples. 

# Statments

Statements in simple terms are a grouping of expressions in which do something within your application.  These statements are logical and can be comprised of one or many lines.  Example of statements are assignment, looping, if, conditional, etc.

Let us take a look at assignment statements as our first example.  Assignment statements are used to assign values to variables.  We are going to cover variables next, but this will be a good intro to them before going into further details.

```shell
>>> num = 100
```

The above statement is assigning the integer 100 to the variable num.  This means that if you were to evaluate num you would see that it would return the integer 100.

```shell
>>> num = 100
>>> num
100
>>> type(num)
<class 'int'>
```

A whole lot was introduced above that we will go into further details in later chapters.  For now, the above output simply proves that we have created an object called "num", assigned the integer 100 to it and can access the value of num, along with evaluating its type.

Python automatically attempts to assign a data type to variables when they are created, provided what type of data is provided in the statement.  In our above, we assigned an integer, so python automatically set the datatype of num to integer.

What if we assign the value "one" to the variable num?

```shell
>>> num = "one"
>>> num
'one'
>>> type(num)
<class 'str'>
```

As you can see above, because we provided the string 'one' in the assignment statement the type of the variable num is now the string "one".

Can you evaluate using statements? Yes you can! 

```shell
>>> num1 = 100
>>> num2 = 200
>>> sum = num1 + num2
>>> sum
300
>>> type(sum)
<class 'int'>
```

In the above example we setup 2 variables, num1 and num2, with the integer values 100 and 200.  Then we created a new variable called sum, which is set to equal the results of the arithmetic expression num1 + num2.

More examples of simple statements can be found [here](https://docs.python.org/2/reference/simple_stmts.html).

# Variables

Since we have provided a good amount of examples above setting variables, I will simply provide a definition here.  We will work heavily with variables throughout a majority of the future chapters.

A variable is something that holds a value that may change. In simplest terms, a variable is just a box that you can put stuff in. You can use variables to store all kinds of stuff, but for now, we are just going to look at storing numbers in variables. The equal sign (=) is used to assign a value to a variable.

More examples of variables can be found [here](https://docs.python.org/3.4/tutorial/introduction.html)


# Data types

## Working with Booleans

This portion will be short for now, as I don't want to get too far into Booleans without talking about relational and operational operators.  For now we will just provide a brief description.

Boolean data types are True and False. Internal to Python, True is stored as a 1 and False is stored as 0 (binary integer).

Here is a simply example:

```shell
>>> isequal = 5==5
>>> isequal
True
```

In the above example evaluating the variable that we assigned the evaluation of 5==5 stored the bool value True.  This is because 5 does indeed equal itself as a integer, so the Bool result of the operation is stored in the variable isequal.

Now we will try another:

```shell
>>> isequal = 4==5
>>> isequal
False
```

In the above example, our bool result this time is False, as 4 does not equal 5.

## Working with numbers

Different examples of numbers within python are as follows:
```
integers:  42
floats:  3.49283
long: 20L
binary integers: bin(20)
```

Standard arithmetic operators 
```
>>> 2+2
4
>>> 6-3
3
>>> 3*8
24
>>> 132/2
66

```

You can also perform modules:
```
>>> 6 % 3
0
>>> 3 % 2
1
```

Exponent Operator:
```
>>> 2 ** 4
16
```

Python is capable of mixing different variations of numbers, such as adding integer with float.

```
>>> 1+2.2
3.2
```

Also, just as in real life, arithmetic in python follows standard order operations MDAS.

```
>>> 3+4*5
23
```

If you want to override the order of precedence, you can do so as follows:

```
>>> (2+3)*4
20
```

You can also see the power of a number by using the pow() method (we will describe methods in further detail in future chapters).

```
>>> pow(2,3)
8
```

Absolute value can be determined using the abs() method.

```
>>> abs(-2)
2
```

Round will provide the nearest rounded number using the round() method.

```
>>> round(2.4)
2
```

Much more advanced mathematics can also be performed with the "math" module, which will will introduce as well as what modules are in future chapters.


## Strings

Strings are any sequence of characters specified within single / double quotation.  There is no difference in using either single or double quotes for strings, however you must match sets.  This means you can't start a string expression with single quotes and end it with a double quote.

```shell
>>> var = 'Hello, World!'
>>> var = "Hello, world!"
```

You can concatenate strings, as we have seen earlier in this chapter.

```shell
>>> str1 = "Hello, World!"
>>> str2 = " Goodbye, World!"
>>> str3 = str1 + str2
>>> str3
'Hello, World! Goodbye, World!'
```

There are quite a few built-in operations / functions that we can use with strings in order to determine all different aspects about them.  One is called the length function, len().  As you will see in the example len will provide the amount of characters that make up a string.

```shell
>>> str1 = "Hello, World!"
>>> len(str1)
13
```

Strings are stored as sequences within python, which allows for you to access any single character within a sequence of characters.  This sequencing looks similar to an array for some of you that may be familiar with arrays from other languages.  An example below will show accessing the first and last character of a string.  There are plenty of other ways to dynamically slice strings as well, we will touch upon them in later chapters.

```shell
>>> str = "Hello, World!"
>>> str[0]
'H'
>>> str[13]
'!'
```

You can also slice the above example, which will provide you with a segment of characters from a starting position to ending position.

```shell
>>> str = "Hello, World!"
>>> str[0:5]
'Hello'
```

Some other slice examples:

```shell
>>> str = "Hello, World!"
>>> str[4:]
'o, World!'
>>> str[:5]
'Hello'
```

You can also use an operator called split split(), to split a string on a specific character.  For example, lets take a comma separated sequence and use split().  This will introduce you to a new return data type called a list [].  Lists are denoted by square braces and contain a series of other data types within them (we will go over lists later in this chapter).

```shell
>>> str = 'h,e,l,l,o'
>>> str.split(',')
['h', 'e', 'l', 'l', 'o']
```

You can remove spaces from on the extreme left / right of a string, the strip() operator can remove them.

```shell
>>> str = ' hello, world!  '
>>> str.strip()
'hello, world!'
```

# List data-type

This is an introduction to the lists data type.  We will not go into full details about EVERYTHING lists have available, as these will be covered in future chapters.  

Lists are almost self describing as a "list" of objects.  This list can contain any data types like strings, int and even other lists.  A list is represented by "[]" square bracing.  

There are a few different ways to create a new list can be created.  For these chapters we will focus on creating new lists by simply using [], as shown below.

```shell
>>> mylist = []
>>> type(mylist)
<class 'list'>
```

You can add objects to a list by using the append() operation on a list.  **NOTE** we will go into removing items from lists later.

```shell
>>> mylist = []
>>> mylist.append(1)
[1]
```

If you want to access a specific list item, or element, you can provide an index value as follows:

```shell
>>> mylist = [1,2,3]
>>> mylist[1]
2
```

We can also access slices of lists, the same way we were able to with strings.  This will provide another list containing only the values of index number 1-2.

```shell
>>> mylist = [1,2,3,4]
>>> mylist[0:2]
[1, 2]
```

As we had discussed previously, you can also use the len() operator to provide the length, or in this case number of elements in a list.

```shell
>>> mylist = [1,2,3]
>>> len(mylist)
3
```

You can concatenate lists together as well, such as the example below.

```shell
>>> mylist1 = ['a','b','c']
>>> mylist2 = [4,5,6]
>>> mylist3 = mylist1 + mylist2
['a', 'b', 'c', 4, 5, 6]
```

Finally, you can add a sub list into a list and even access specific items from within the sublist.

```shell
>>> mylist1 = ['a', 'b', 'c']
>>> mylist2 = [1, 2, 3, mylist1]
>>> mylist2
[1, 2, 3, ['a', 'b', 'c']
>>> mylist2[3]
['a', 'b', 'c']
>>> mylist2[3][0]
'a'
```



# Dictionaries data-type

This is an introduction to the dictionary data type.  We will not go into full details about EVERYTHING dictionaries have available, as these will be covered in future chapters.

# Tuple data-type

This is an introduction to the tuple data type.  We will not go into full details about EVERYTHING tuples have available, as these will be covered in future chapters.