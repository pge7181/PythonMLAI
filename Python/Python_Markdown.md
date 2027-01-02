### Introduction

- Open source general purpose programming language.
- Object Oriented
- Programming as well as scripting language.

**Python is a general purpose programming language that is often used in scripting roles.**

### Features

- Easy to learn & use
- Interpreted Language
- Large Standard Library
- Large Community Support
- Extensible
- Cross-Platform Language

### Python VS Other Programming Lamnguages

- More User-Friendly
- More Applications
- Stability
- Speed

## Variables

A temporary storage space where you can keep changing values.
Assigning values to a variable:

- To assign values to a variable in Python, we will use the assign,ent (=) operation
<br> &emsp; **a=10, a="Welcome to the class"**
- No need to declare the datatype of the variables like in other programming languages.

## Keywords

Special resreved words which convey a special meaning to interpreter or compiler.

- It can be used as a variable.
- Few of the example keywords are as follows:
  - def, else, if, class, continue, break, finally, from ,lambda, import, None, except 


## Data Types

- Numeric
  - Integer
  - Float
  - Complex Number
- Dictionary
- Boolean
- Set
- Sequence Type
  - Strings
  - Tuples
  - Lists

Variables holds values of different data types. With the help of type() function you can check the type of variable used.

## Operators & operands

Special symbols that represent computations like addition and multiplication.

- **Operand:** a quantity to which an operator is applied.
- **Operator:** -, +, /, *, **
- **Order of Precedence:** PEMD (Paranthesis, Exponential, Multiplication and Operators)

## Lists vs Tuples
Sequence of values of any type

| Lists | Tuples |
| --- | --- |
| Values in lists are called elements and items <br> **[10, 20, 'Class']** | Similar to lists having a sequence of values of any type and enclosed within the parantheses |
| **Nested List:** A list within another list. | Immutable |
| Variable Length | Fixed Length |
| Accessed Similarly like arrays: first element stored at 0th position | **tup_1 = ('a', 1, 'df', 'b')** |
| Items surrounded in **square brackets[]** | Items surrounded in **round brackets()** |
| Lists are **mutable in nature** | Tuples are **immutable in nature** |
| **> 40 available methods** in lists | Almost **30-35 available methods** in tuples. |
| **If content is not fixed, and keeps on changing** then we should go for lists | **If content is fixed and never changes,** then we should go for tuples. |
| List objects **cannot be used as keys for dictionaries** because keys should be hash table and immutable | Tuple objects **can be used for keys in dictionaries** because keys should be hash table and immutable. |



## Sets

- Unordered collection of items.
- Items of a set cannot be duplicated; they can only contain unique values. <br>
      **Colors = {'Red','Blue','Green'}**
- Checking if the value is present in a set is very quick and can be done using the **in** keyword.

## Dictionary

- Unordered collection of data.
- Data in dictionary is stored as a **key: value pair.**
- Key should not be mutable and values can be of any type.
      **Dict = {"name": "John", 'Age': 10}**
- Keys: name and age
- Values: John and 10


## Loops

- Used for repetition - iterating over an iterable.
- **Iterable:** an object that can be iterated over
  - e.g. Lists, Tuples, Dictionaries, Strings
- **Iterator:** variable that goes through each element in the iterable.
- 2 types of loops: **For Loops & While Loops**


## Functions

- Names sequences of statements that perform some operations.
- **Example:** <br>
  - _type(32): int_
    <br> Here the name of the function is 'type', and the expression in paranthesis, '32' is the argument of the function.
- **Example:** <br>
  - _int(3.44): 3_
  <br> **Type Conversion Function:** Convert values from one type to another.

  ## Lambda Functions

  - Small anonymous function to make a developer's life easier.
  - Can take **any numberof arguements**, but can **only have one expression**.
  - Syntax
    <br> _lambda arguments: expression_
    <br> the expression is executed and the result is returned.


## Map, Reduce & Filter

- Utility function: maps a collection to another collection object based on a certain functionality.
- **map(function, iterable object)**
- **Example:**
  - firstname=["Adele","Bob","Carrie","John"]
  - Map the list to obtain the names in upper case
  - list(map(lambda x: x.upper(),firstname))
- **Filter---->** Similar function, but it requires the function to look for a condition and then returns only those elements from the collection that satisfies the condition.
  - Data = [d1,d2,d3...dn]
  filter(d, data)
- **Reduce---->** An operation that breaks down the entire process into pair wise operations and uses the result from each operation, with the successive element.
  - Function = f(x,y)
  reduce(f, data)
  

# Python

In python, object-oriented Programming (OOPs) is a programming paradigm that uses objects and classes in programming. It aims to implement real-world entities like inheritance, polymorphisms, encapsulation, etc. in the programming. The main concepts of OOPs is to bind the data and the functions that work on that together as a single unit so that no other part of the code can access this data.

**Main concepts of object oriented programming**

- Classes
- Objects
- Polymorphism
- Encapsulation
- Inheritance

# NumPy

- **Numerical Python:** an be used to store data of different forms.
1d, 2d, 3d and so on....
- Library used for computation and processing of single and multi-dimensional arrays of elements.
- **Smaller memory consumption** and **better runtime behavior**
- Installation:
  - **pip install numpy ->** import numpy as np
- **Example:**
  <br>
  values = [20.1,20.4,12.3,43.5,54.4, 23.5]
  <br>
  Convert = np.array(values)
  <br>
  print(Convert)
  <br>
  print(Convert+20)

