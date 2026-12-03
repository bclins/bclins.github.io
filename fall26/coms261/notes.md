---
title: Computer Science Notes
css: https://bclins.github.io/clean.css
header-includes: |
  <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
  <meta http-equiv="Pragma" content="no-cache" />
  <meta http-equiv="Expires" content="0" />
  <style>
  :root {
    /* --header-color:	#333; */ 
    --link-color:  #528; /* #0a7d91; */
  }
  </style>
---

## COMS 261 - Fall 2026

<center>
Jump to: [COMS 261 homepage](index.html), [Week 1](#week-1-notes), [Week 2](#week-2-notes), [Week 3](#week-3-notes), [Week 4](#week-4-notes), [Week 5](#week-5-notes), [Week 6](#week-6-notes), [Week 7](#week-7-notes), [Week 8](#week-8-notes), [Week 9](#week-9-notes), [Week 10](#week-10-notes), [Week 11](#week-11-notes), [Week 12](#week-12-notes), [Week 13](#week-13-notes), [Week 14](#week-14-notes), [Week 15](#week-15-notes)
</center>

### Week 1 Notes



Date | Section | Topic
:---:|:---:|:-----------------------------------
Mon, Aug 24 | [TP1][TP1] | Introduction to Python & Thonny
Wed, Aug 26 | [TP2][TP2] | Variables & functions
Thu, Aug 27 | [TP2][TP2] | Statements versus expressions
Fri, Aug 28 |              | Binary & floating-point numbers

### Mon, Aug 24 

Today we introduced Python and the [Thonny IDE](https://thonny.org/) (Integrated Development Environment). 

We learned how to use the **Python Shell** and how to write Python **scripts**.  We also covered the following:

* **Operators** (like `+`, `-`, `*`, `/`, `**`)
* **Types** (like `int`, `float`, and `str`)
* **Variables**
* **Comments** 

1. Try out each of the operations `+`, `-`, `*`, `/`, `**` in the shell.

2. Why doesn't the following command calculate $\sqrt{5}$?  How could you fix it? 

    ```python 
    5 ** 1 / 2
    ```

We talked about how operators follow an **order of operations**, and if operators have the same level of precedence, then they are computed left to right.  We also talked about how some operators don't work for all types.  For example, the `+` operator concatenates strings, but the `*` operator is not defined for strings. 


3. Write a script to calculate the volume of a sphere.

    <details>
    ```python
    # A script to calculate the volume of a sphere.

    PI = 3.14159 
    radius = 4
    volume = 4 / 3 * PI * radius ** 3
    print("The volume of the sphere is:", volume)
    ```
    </details>

#### Additional Practice

1. Which of the following Python commands work? Try them in the shell to find out. 

    * `n = 4`
    * `4 = n`
    * `x = y = 1`
 
2. Write a program which uses two variables `miles` and `gals` and prints out the miles per gallon for a car on a tank of gas.  Your output should look something like 

    > <samp>You got 37.5 miles per gallon.</samp>

    (depending on the values of your variables).  

### Wed, Aug 26 

#### Variable Name Rules

* Variable names can only contain numbers, letters, and the underscore character `_`.
* A variable name cannot start with a number.
* You cannot use any of the [35 special Python keywords](PythonKeywords.html) as a variable name.

It is recommended to only use lower case letters only in most variable names (except when you want to indicate that the variable is constant and won't ever change, in which case `ALL_CAPS` is recommended). If a variable name has multiple words, then separate the words with an underscore character, like: `surface_area`. 

#### Functions

We talked about the following built-in functions. 

* `print`
* `int`, `float`, `str` (type conversion functions)
* `type`
* `abs`, `round`
* `help`

We talked how to **call** functions with **arguments**:  
<center> 
<span style="font:monospace;"><span style="color:blue; font-weight:bold;">function_name</span>(<span style="color:red; font-weight:bold;">argument1</span>, <span style="color:red; font-weight:bold;">argument2</span>, ...)</span>
</center>

1. How many spaces can you put between a function and its arugment(s)? How many *should* you have? 

We finished by talking about how to **import** functions from **modules**.  We imported the `math` module which contains familiar math functions like `sin()`, `cos()`, and `sqrt()`.  You can use the command `dir(math)` to list all of functions in the `math` module.  

2. Write a program to calculate the roots of a quadratic polynomial $a x^2 + bx + c$ using the quadratic formula
$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.$$


#### Additional Practice

1. Write a program to calculate miles per gallon and print the output rounded to 1 decimal place. 

2. How could you tell if the sine and cosine function expect the input in degrees or radians?  Test your idea in the shell and see what the default is. 

3. What happens if you type `math.sin` without an input?

4. What happens if you enter `help(math.sin)`?

5. What does the `degrees()` function do? 

6. How could you calculate $\sqrt{\pi}$ (i.e., the square root of pi) using the math library?

### Thu, Aug 27

Today we talked about some of the isses that came up in the quadratic formula programs from yesterday.  


#### Statements versus Expressions

The first error we looked at was this incorrect line of code:

```python
(x1 = (-b + math.sqrt(b ** 2 - 4 * a * c)) / (2 * a))
```

To explain this error, we talked about the difference between statements and expressions in Python.  

* A **statement** is a piece of code that executes a command.  
* An **expression** is a piece of code that has a value.  

Every expression is a statement, but not vice versa.  In Python, every valid line of code is a statement.

```python
# Example statements
import math
a = 5.0
b = 3 + a
print("Hello")

# Example expressions
1+1
5.0
(-b + math.sqrt(b ** 2 - 4 * a * c)) / (2 * a)
```

Notice that statements can include expressions.  A special kind of statement is an **assignment statement** where you assign a value to a variable.  Every assignment statement has the form:

```python
variable_name = # some expression
``` 

You can always wrap an expression in parentheses, and it will still be an expression with the same value.  But, the reason the line of code `(x1 = (-b + math.sqrt(b ** 2 - 4 * a * c)) / (2 * a))` is not correct is that an assignment statement is not an expression, and cannot be wrapped in parentheses.  

#### Breaking Up Code

It is a good idea to break code into small reusable pieces. We compared some different implementations of the quadratic formula from last time to see how we could make the code easier to read, and also easier to fix if something goes wrong. 

#### Conditional Statements (If-Then-Else Statements)

We finished by introducing **if-then-else** statements in Python.  We ran into the problem that our quadratic formula program sometimes gives and error message if you try to take the square root of a negative number.  To fix this, we added an if-then statement to check that the number inside the square root is not negative before trying to calculate the two roots.  

```python
import math

a = 1
b = 2 
c = 3

if (b**2 - 4*a*c >= 0):
    x1 = (-b + math.sqrt(b**2 - 4*a*c)) / (2*a)
    x2 = (-b - math.sqrt(b**2 - 4*a*c)) / (2*a)
    print("The roots are", x1, "and", x2)
else:
    print("There are no roots.")
```

We finished with this challenge problem:

1. Write a program that uses if-then-else statements to print the largest of three numbers, $a$, $b$, and $c$. You can assume that all three numbers are different (no repeat values). 


### Fri, Aug 28

#### Algorithms and Flow Charts

Yesterday, we used a lot of different approaches to find the maximum of three distinct numbers.  As we saw, it can get challenging to keep track of the logic.  Engineers often use a **flow chart** to keep track of the steps in an **algorithm**. 

Here is one possible flow chart for an algorithm to find the largest of three numbers:

<center>
<a href="threemax2.png"><img src="threemax2.png" width=260></img></a>
</center>

<!--
Here is how I would translate that into Python.

```python
if a > b:
    if a > c:
        largest = a
    else:
        largest = c
else:
    if c > b:
        largest = c
    else:
        largest = b
print(largest)
```
-->

#### Binary Numbers

Computers store numbers & data in binary. We talked about how to write whole numbers in **base-2**.   

1. Convert $(110)_2$ to base-10.

1. Convert $(10101)_2$ to base-10.

1. Convert $(0.1)_2$ to base-10.

1. Convert $(10.11)_2$ to base-10.

After that we talked about how to convert base-10 integers to base-2.  That is a little bit harder, so we introduced the **algorithm** below which can be described using a **flow chart**:

<center>
<a href="https://bclins.github.io/fall24/cs261/decimal2binary.png"><img src="https://bclins.github.io/fall24/cs261/decimal2binary.png" width = 500></img></a>
</center>

<!--5. Use the algorithm above to convert 35 to base-2. -->

5. Use the algorithm above to convert 13 to base-2. 

After we introduced binary numbers, we talked about **bits** and how many integers can be stored using $n$ bits.  

6. How many 4-bit numbers are there?

The maximum number of rupees (money) you could have in the original Zelda game was 255 because the data was stored using 8 bits.  


<center>
<a href="https://s3.us-east-005.dream.io/secrettoeverybody/images/moneymakinggame.png">
<img src="https://s3.us-east-005.dream.io/secrettoeverybody/images/moneymakinggame.png" width=400></img>
</a>
</center>


Unlike a lot of programming languages, Python allows arbitrarily large integers.  This avoids **integer overflow** errors, but it can be slower for large integers.  

#### Floating Point Numbers

We also talked about how computers store [floating point numbers](https://en.wikipedia.org/wiki/Floating_point).  Most modern programming languages (including Python) store floating point numbers using the [IEEE 754 standard](https://en.wikipedia.org/wiki/IEEE_754). 

![](https://bclins.github.io/spring26/math342/IEEE_754.svg){ style="width: 700px" }

Because there are only a limited number of bits to store floating point numbers, there is a limit to how large and how accurate they can get.  

* **Limited accuracy.** Only accurate to about 15 decimal places (in scientific notation). 
* **Limited size.** Maximum 64-bit float is $\approx 10^{308}$.

7. Compare the output you get when you type `2**1024` versus `2.0**1024` in the Python shell. 

8. Compare the output for `2.0**(-1024)` versus `2**(-1070)`.  Notice that you lose precision with small floating point numbers, but you don't get an error the way you do with large floats. 

9. Why do you get an incorrect answer when you enter `0.1+0.1+0.1`?

We finished with this workshop:

* **Workshop:** [Binary numbers](BinaryNumbers.pdf)



- - -

### Week 2 Notes



Day  | Section  | Topic
:---:|:---:|:-----------------------------------
Mon, Aug 31 | [TP3][TP3] | Functions
Wed, Sep 2  | [TP3][TP3] | Local vs. global variables
Thu, Sep 3  | [TP4][TP4] | For loops
Fri, Sep 4  | [TP4][TP4] | Turtle graphics


### Mon, Aug 31

#### Defining Functions





To create your own functions in Python, use the `def` keyword to define them:

```python
def hello():
    print("Hello!")
```

Every function is a **function object**.  So `function` is a type just like `int`, `float`, and `str`.  When you refer to a function object in Python, there is a difference between the **name** of the function (which is `hello` in the previous example) and the way you **call** the function to get it to run by typing `hello()`. Here is another function example. 

```python
def print_twice(string): # The first line is called the **header**
    print(string) # All of the other lines are called the **body of the function**
    print(string) # The code in the body must be indented

# Code that is not indented is not part of the function.  
print_twice("Hello!")
```

This function has a **parameter** which is the variable called `string` in the parentheses. We you call this function, you need to include an **argument** which is a value for the parameter.  

```python
>>> print_twice("Hello")
Hello
Hello
>>> print_twice(5)
5
5
```

In this example, "Hello" and 5 are arguments.  The variable called `string` in the function is a parameter. Weirdly, when we pass the argument 5 to the function, then the parameter called `string` stores the value 5 which is an integer not a string!  But that is okay, because Python knows how to print integers.   


When you create a function, you should *always* include a docstring that briefly explains what the functions does.  A **docstring** is a comment that is written using triple quotes instead of the hash symbol. Here is an example.

```python
def hypot(a, b):
    """Calculates the hypoteneuse of a right triangle with legs a and b."""
    c = math.sqrt(a ** 2 + b ** 2)
    print(c)
```

The advantage of a docstring over a regular comment is that it can take up multiple lines. Python style guides recommend using docstrings even for one line descriptions of functions, since you might need to add more explanation later. 

Functions can have as many parameters as needed. Try to make your own functions to do the following. 

<!--1. Define a function called `sum_of_squares` that adds up the squares of two numbers and prints the result. --

2. Define a function called `sphere_volume` that calculates the volume of a sphere and prints the result.  -->

1. Calculate the area of a circle based on its radius. 

#### Return Values

Some functions return values and some functions don't.  For example, `math.sqrt(4)` returns the value `2.0`, so it can be used as an expression.  But the function `print("Hello")` does not return a value.  

2. What are the values of the variables `x` and `y` below?

    ```python
    x = print(4)
    y = abs(-5)
    ```

To create a function that returns a value, use the return keyword. 

3. Change the `circle_area` function to return the area of a circle instead of printing the area. 

#### Additional Practice

1. Write a `multiply_by_2` function that returns twice its input.  


<!--
3. When you type

    ```python
    >>> print(4)
    ```

    into the shell, you see a 4 appear as the output.  When you run

    ```python
    >>> abs(4)
    ```

    you also see a 4 appear as output.  What is the difference between the two function calls?
-->


### Wed, Sep 2

Today we talked some more about functions. We introduced  **local variables** and **global variables**. Compare these two programs. 

<div style="display: flex; gap: 20px; justify-content: center">
```python
def circle_area(radius):
    PI = 3.14
    area = PI * radius ** 2
    return area
```
```python
radius = 5
PI = 3.14 
area = PI * radius ** 2    
```
</div>

Any variable created in a function body is **local**, which means it can only be used inside the function.  You won't have access to local variables outside the function.  Variables defined in a program that aren't parameters or defined in the body of a function are **global** and can be accessed anywhere in a program.  But if you try to change the value of a global variable inside of a function, it creates a new local variable inside the function instead!  

**Important:** Avoid using global variables, except for constants.  

Here is a function that calls another function in its body:

```python
def cylinder_volume(radius, height):
    """Returns the volume of a cylinder."""
    return circle_area(radius) * height
```

1. Write a Python program with the following functions:
    * A function called `sales_tax` that returns the sales tax (5.3% in Virginia) for an item.  
    * A function called `print_receipt` that prints three things: The base price of the item, the sales tax, and the total price. 
    
    Both functions should input the price of an item. 

We finished by introducing **recursive functions** which are functions that call themselves.  In order to make a recursive function that doesn't get stuck looping forever, you need to use an if-then statement with an **escape condition**. For example:

```python
def countdown(n):
    """Print the numbers from n down to 1."""
    if n > 0:
        print(n)
        countdown(n - 1)
```

2. What happens if you call `countdown` with a negative number as the argument? Why does that happen? 

3. What happens if you call `countdown` with a large value like 1000?

#### Additional Practice

1. Write a recursive function to make triangles of different sizes like this:

    ```
    **        ***        ****         *****
    *         **         ***          ****
              *          **           ***
                         *            ** 
                                      *
    ```


### Thu, Sep 3

Today we introduced **for-loops**. We started with two example functions to demonstrate how they work. 

<!--NOTE TO SELF:

Most other online introductions to loops start with while loops first, then introduce for-loops as a simplification (since you don't need to initialize an index variable before the loop or update it during the loop).  

Interestingly, ThinkPython doesn't not explain the range function at all, and only ever uses it with a single argument.   
-->


```python
def box(n):
    """Prints an n-by-n square made of * symbols."""
    for i in range(n):
        print("*" * i)

def countup(n):
    """Print the first n positive numbers."""
    for i in range(1,n+1):
        print(i)
```

These examples use the **range** function.  (Try asking [ChatGPT](https://chatgpt.com/) or [Claude](https://claude.ai) to explain the Python range function).  


Python is **zero-indexed** which means that by default it starts counting at zero.


1. Write a function to print the positive odd numbers below n.  

2. Write a function to print the first n perfect squares (i.e., 1, 4, 9, 16, etc.)

3. Write a function to print a triangle with n rows like this:

        *
        **
        ***
        ****


We finished by talking about **accumulator variables** in loops.  I showed this example.

```python
def add_odd_numbers(n):
    """Returns the sum of the odd numbers less than n."""
    total = 0 # total is an accumulator variable
    for odd in range(1, n, 2):
        total = total + odd
    return total
```


#### Additional Practice


1. Write a function to print an upside down triangle with n rows:

        ****
        ***
        **
        *

2. Write a function to print a hollow n-by-n square, like this example when n is 4:

        ****
        *  *
        *  *
        ****

3. Write a function that uses a for-loop with an accumulator variable to multiply the numbers 1, 2, ..., n. In other words, write a function to compute the factorial of n. 

4. Write a function called `sum_of_squares` that adds up all of first n positive perfect squares. 


<!--
-->

<!-- Soon: Talk about machine code, vs. assembly vs. C++ vs. python  --> 
<!-- Soon: Talk about binary and modular arithmetic --> 


### Fri, Sep 4

Today we played with [turtle graphics](https://en.wikipedia.org/wiki/Turtle_graphics) using the `turtle` module in Python.   

1. Use the commands `forward(100)` and `left(90)` to draw a rectangle. 

2. Write a function to draw a rectangle of any length and width. 

3. Write a function to draw an equilateral triangle. 

Here is an example using a for-loop to make a polygon with any number of sides.

```python
from turtle import *

def polygon(side_length, n):
    """Draw a polygon with n sides."""
    for i in range(n):
        forward(side_length)
        left(360 / n)
```

Use for-loops to implement these examples: 

4. Use the `circle(radius)` function to draw a picture like this one. 

    <center>
    <img src="https://bclins.github.io/fall24/cs261/hawaiian.png" width=500></img>
    </center>

5. Write a function to draw a bullseye with n rings, like this:

    <center>
    <img src="https://bclins.github.io/fall24/cs261/bullseye.png" width=300></img>
    </center>

    Hint: To get circles with the same center, you need to move the turtle from the center the edge of the circle without drawing a line.  Use the `penup()` function before moving to avoid drawing. Then use `pendown()` to resume drawing when you move. 



- - - 




### Week 3 Notes



Day  | Section  | Topic
:---:|:---:|:-----------------------------------
Mon, Sep 7  |  | Labor day, no class
Wed, Sep 9  | [TP7.3][TP7.3] | While-loops      
Thu, Sep 10 | [TP7.3][TP7.3] | While-loops con’d
Fri, Sep 11 | [TP5][TP5] | Boolean expressions 


### Wed, Sep 9 

Today we introduced **while-loops**.  A while-loop is an alternative to a for-loop that is often useful when you don't know how many steps you need to repeat.  We started with these examples:

Example 1: Counter

```python
count = 0
while count < 100:
    count = count + 1
    print(count)
```

1. How could you re-write this program with a for-loop?  Which is easier?

Example 2: Password checker

```python
password = input("Enter the password. ")

while password != "banana":
    print("That's not the correct password.")
    password = input("Enter the password. ")

print("Welcome, you entered the correct password!")
```

#### In-Class Exercises. 

1. Write a while-loop to print the odd numbers between 0 and n. 


2. Use the flow chart below to write a `guessing_game` program.  It should have a while-loop that runs until the user inputs the correct number.  If the user guesses the wrong number, tell them if they are too high or too low before their next guess.  Hint: Be sure to convert the user input from a string to an integer using the `int` function. 

    <center>
    <img src="guessing_game.png" width=360></img>
    </center>

#### Additional Practice


1. Change the following function so that it uses a while-loop instead of a for-loop:

    ```python
    def countdown(n):
        """Count down from an integer n, printing each number.  When you get to zero, print 'Go!'"""
        for i in range(n, 0, -1):
            print(i)
        print("Go!")
    ```

    <details>
    ```python
    def countdown(n):
        """Count down from an integer n, printing each number.  When you get to zero, print 'Go!'"""
        while n > 0:
            print(n)
            n = n - 1
        print("Go!")
    ```
    </details>


2. Write a while-loop to repeat a string until the total length is more than $n$. You'll need to use the `len` function which returns the length of a string. 


### Thu, Sep 10

Today we talked about while-loops again.  We started with [Heron's algorithm](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots#Heron's_method) for finding square roots. 

1. What happens when you compute `square_root(10)` with this function? Why doesn't it work?

    ```python
    def square_root(a):
        """Uses Heron's algorithm to find the square root of a."""
        x = a
        while x**2 != a:
            x = (x + a/x) / 2
        return x
    ```

We talked about why it is a bad idea to use `!=` and `==` with floating point numbers. We also talked about the difference between a single equal sign `=` which is the Python **assignment operator** versus a double equal sign `==` which is a Python **comparison operator**. Python has 6 comparison operators: (`==`, `!=`, `>`, `<`, `>=`, and `<=`). 

Here is a better way to write the square root function.  Notice the accuracy parameter has a **default value**.

```python
def square_root(a, accuracy = 10 ** (-12)):
    """Uses Heron's algorithm to find the square root of a."""
    x = a
    while abs(x**2 - a) > accuracy:
        x = (x + a/x) / 2
    return x
```

Next we looked at an example with an accumulator variable. 

```python
"""Keeps track of the running total of numbers entered by the user."""
print("Enter integers to add. Enter the word done when you are finished.")
total = 0
while True:
    user_input = input("> ")
    if user_input == "done":
        break
    else:
        total = total + int(user_input)
        print("The current total is:", total)
```

2. Re-write this program using a loop without a break statement. 

3. Re-write this program as a function that returns the final total when the user enters "quit". Note: the `return` keyword also breaks out of loops.  

#### Additional Practice

1. Write a `factorial` function using a loop.  Recall that the factorial function inputs a positive integer $n$ and returns the product of `1 * 2 * 3 * ... * n`. 

2. Write a program to add the fractions $\dfrac{1}{n}$ for $n = 1, 2, 3, \ldots$ up to 100.  Would it be better to use a while-loop or a for-loop? 

3. Write a program to add the fractions $\dfrac{1}{n}$ until the total is greater than 100.  Would it be better to use a while-loop or a for-loop? 

<!--
4. Write a function called `print_big_V` that, when passed a size (in this example 5), prints the following pattern:

```
\        /
 \      /
  \    /
   \  /
    \/
```
-->

### Fri, Sep 11

Today we talked about Python **operators**. We introduced the **modulus** (`%`) and **floor division** (`//`) operators with these examples:


1. `23 // 5`

2. `23 % 5`

3. `-100 // 12`

4. `-100 % 12`

5. What day of the week will it be exactly one month from now on October 11 (without looking at a calendar)?
 
We also reviewed how the **Boolean operators** `and`, `or`, and `not` work.  

6. Evaluate the expression `(True and False) or not True`

Then we did this workshop in class. 

* **Workshop:** [Python operators](PythonOperators.pdf)

#### Additional Practice

1.  Write a Python function `days` that inputs a number of minutes, and then prints how
long that is in days and hours and leftover minutes. For example, `days(3015)` should print
2 days, 2 hours, and 15 minutes.

<!--



When we wrote this example, we talked about why you should not use `==` or `!=` on floating point numbers.  We also introduced the idea of **default parameters**. 

### Fri, Sep 11 

Today we did some more practice with while-loops.  

1. Write a function that uses a while-loop to print all of the numbers from 1 to 100.  

2. Write a while-loop to play a number guessing game.  Use the `random.randint(1,10)` function by importing the `random` library to generate a random integer from 1 to 10.  Then have the user guess the number until they get it right.  

<!-- 3. Add a prize to the number guessing game, where you get $5 if you get it right the first time, and the $1 less each additional try. When they finish, you should print how much money the won. 

After that, we talked about **recursive functions** which are functions that call themselves.  You can use recursive functions to repeat code in much the same way as loops.  We did the following examples.  

3. Write a recursive version of the `countdown(n)` function.  

    ```python
    def countdown(n):
        """Prints the numbers from n down to 1, then prints 'Go!'"""
        print(n)
        n -= 1
        if n > 0:
            countdown(n)
        else:
            print("Go!")
    ```

4. Re-write the number guessing game using a recursive function instead of a while-loop.

5. **Challenge.** Write a recursive function to print the Fibonacci numbers less than $n$. <!-- Note to self... it is much easier to write a recursive function to generate the first n Fibonacci numbers... -->

<!--
```python 
def get_valid_input():
    while True:
        n = int(input("Enter a positive even number: "))
        if n > 0 and n % 2 == 0:
            return n
        else: 
            print("That isn't a positive even number.  Try again.")
            
user_input = get_valid_input()
print("You entered", user_input)
```
-->


<!--
### Mon, Sep 9

Today we talked about how to implement **conditional** statements using the keywords **if**, **then**, and **else** in Python.  We started with some simple examples.  

1. Body mass index is a quantity used to determine if people are a healthy weight or overweight.  The formula for someone's body mass index is

    ```python
    BMI = (weight / height**2) * 703
    ```

Anyone with a BMI of 25 or more is considered overweight.  Write a program to calculate someone's BMI and then use an if-then statement to determine if they are overweight.     

2. If someone's BMI is less than 18.5, they are considered underweight.  Write a function called `weight_category(height, weight)` that returns one of three possible strings: healthy, underweight, or overweight, depending on the corresponding BMI. 

3. Adapt the program to add a fourth category: obese which is anyone with a BMI greater than or equal to 30. 

In order to use an if-statement, we need a special kind of expression that is either true or false.  These are called **boolean expressions**.  Python has a special type called `bool` that has only two possible values, `True` or `False`.  

4. Write a function that checks if someone typed in the correct password (`banana7`).  Your function should return a boolean value. 

So far we have introduced the following boolean operators (`==`, `<`, `>`, `<=`, and `>=`). Another important boolean operator is `!=` which is `True` when two expressions are not equal and `False` if they are equal. 

Another really handy operator is the keyword `in` which can test whether one string is inside another.  

5. Which of the following strings are inside `"The quick brown fox"`?  

    a. `"quick"`
    b. `"Fox"`
    c. `"Tqbf"`
    d. `"brown fox"`
    e. `"he qu"`

### Wed, Sep 11

There was no class since I was out with COVID.  I recommended watching part of one of the Harvard CS50 with Python online lectures for more about conditionals and boolean expressions. 

* **Video**: [Harvard CS50 Python - Lecture 1](https://youtu.be/_b6NgY_pMdw?list=PLhQjrBD2T3817j24-GogXmWqO5Q5vYy0V&t=1110)

### Thu, Sep 12

I sent out some tips and questions to think about when working on project 2:

* [Project 2 Tips](project2tips.pdf)
-->

- - -

### Week 4 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Sep 14 | [TP5][TP5] | Integer division and modulus
Wed, Sep 16 | [TP5][TP5] | Integer division and modulus
Thu, Sep 17 | [TP8][TP8] | Strings indices & slicing
Fri, Sep 18 | [TP8][TP8] | String methods 


### Mon, Sep 14

We started today by talking about how to **trace** a loop or a program. We did this example in class:

```python
n = 365
total = 0
while n > 0:
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

To trace a program, make a table with a column for every variable in the program.  Follow the program line by line, and update the values of the variables in the columns as you go.  

* **Workshop:** [Tracing loops](TracingLoops.pdf)

After that, we did these programming exercises involving modular arithmetic.

1. Write a program to make change using the fewest coins possible for any amount of money less than \$1.00. For example, 63¢ could be 2 quarters, 1 dime, and 3 pennies.  


#### Additional Practice

1. For any integer $n > 1$, the Collatz sequence is obtained by following this rule:
    - If $n$ is even, then the next number is $n$ divided by 2. 
    - If $n$ is odd, then the next number is $3n+1$.
    - Stop when you get to 1. 

    Write a function with a while-loop to print the Collatz sequence for any positive integer $n$. The [Collatz conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture) is a famous unsolved math problem which predicts that you will eventually reach 1 no matter which $n$ you start with.  

2. Write a function called `collatz_length` that returns the length of a Collatz sequence starting at $n$ instead of printing the sequence. 

3. Use the `collatz_length` function to find longest Collatz sequence for the numbers from 2 to 999.  

4. Which number between 2 and 999 has the longest Collatz sequence? 


### Wed, Sep 16

We began by reviewing the coins problem from last time.  Then we did these exercises in class.

1. Write a function to print all positive integer divisors of $n$. For example, `divisors(12)` should print the numbers 1, 2, 3, 4, 6, 12. 


1. Write a program to solve Brahmagupta's Egg Problem (from the 7th century):

    > An old woman goes to market and a horse steps on her basket and crushes her eggs. The rider offers to pay for the damages and asks her how many eggs were in the basket. She does not remember the exact number, but when she had taken them out two at a time, there was one egg left. The same happened when she picked them out three, four, five, and six at a time, but when she took them seven at a time they came out even. What is the smallest number of eggs she could have had? 

<!-- NOTE TO SELF: 
I'm not sure Brahmagupta's problem is a great choice because the Boolean expression you get is so long, it eats up class time and adds the temptation to talk about functions like `any` and `all` which are not appropriate yet since we haven't talked about sequence types yet.

There are simpler versions of this problem that would be better. Maybe Fibonacci's problem about soldiers lining up in rows.  
    - When a group of soldiers line up in rows of 3, 1 soldier is left over.  
    - When they line up in rows of 5, 2 soldiers are left over.
    - When they line up in rows of 7, 3 soldiers are left over. 
Find the smallest possible number of soldiers (Should get 52 soldiers). 
-->


#### Additional Practice

1. Write a function that returns *how many* divisors $n$ has.  For example, `count_divisors(12)` should return 6.  

1. How could you use the `count_divisors` function to print all of the prime numbers below 1000? Recall that a number is prime if its only divisors are 1 and itself.  

1. A year is a leap year if it is divisible by 4 but not by 100, unless it is divisible by 400 in which case it is a leap year. For example, 1900 was not a leap year, but 2000 was.  Write a function called `is_leap_year` that determines whether a given year is a leap year or not.   It should return a Boolean value (`True` or `False`). 

<!--
After that, we talked about [Euclid's algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm) for finding the greatest common divisor (GCD) of two integers.  The algorithm is based on two simple observations. 

1. If `a` and `b` are both even, then `a % b` is also even.  More generally, if `a` and `b` have any common divisor `d`, then `a % b` is also divisible by `d`.   

2. If `a > b > 0`, then `b > a % b`. 

Here is the algorithm:

<pre style="font-size: 1.2em;">
    <b>Euclid's GCD Algorithm</b>
    <b>Input:</b> Positive integers a and b
    <b>Output:</b> Returns the GCD of a and b
    <b>while</b> b is not 0 <b>do</b>
        Find the remainder of a divided by b
        Let a equal b
        Let b equal the remainder 
    <b>end</b>
    The GCD is a
</pre>

5. Write a program to do [fizz buzz](https://en.wikipedia.org/wiki/Fizz_buzz).
-->

### Thu, Sep 17

We started by talking about **Boolean valued functions**.  We did the example of determining whether a year is a leap year from the additional practice problems yesterday.  We ended up writing two versions of the `is_leap_year` function, one using if-then statements (including the **else-if** keyword `elif`):

```python
def is_leap_year(year):
    """Returns True if year is a leap year, otherwise returns False."""
    if year % 4 == 0 and year % 100 != 0:
        return True
    elif year % 400 == 0:
        return True
    else:
        return False
```

Since the conditions we are checking are already Boolean expressions, we can skip if-then statements entirely and just return the value of a single Boolean expression:

```python
def is_leap_year(year):
    """Returns True if year is a leap year, otherwise returns False."""
    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
```

You can decide for yourself which version of the `is_leap_year` function you prefer.  We finished our discussion of Boolean valued functions with the following exercise.

1. Use the `is_leap_year` function in a loop to print the next 20 years, with an asterisk to mark leap years. 

After that, we talked about Python strings. <!-- We already know how to create strings using quotation, combine strings using the `+` operator, and repeat strings using the `*` operator.  -->

#### Selecting characters from a string

```python
# Some example strings
fruit = "banana"
alphabet = "abcdefghijklmnopqrstuvwxyz"
string = "The quick brown fox"
```

Each character in a string has an **index**. For example, the indices of `string` are shown below.

<center>
<table class="bordered">
<tr><th>string</th><td>T</td><td>h</td><td>e</td><td></td><td>q</td><td>u</td><td>i</td><td>c</td><td>k</td><td></td><td>b</td><td>r</td><td>o</td><td>w</td><td>n</td><td></td><td>f</td><td>o</td><td>x</td></tr>
<tr><th>index</th><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td><td>17</td><td>18</td></tr>
</table>
</center>

1. What is the value of `alphabet[3]`? What is `alphabet[0]`?

1. How could you get the last character in alphabet?

1. What error message do you get if you ask for `alphabet[26]`?

1. What happens if you ask for the character at a non-integer index, like `fruit[1.5]`? 

You can also access characters in a string using **negative index** values.  These count from the end of the string backwards.

<center>
<table class="bordered">
<tr><th>string</th><td>b</td><td>a</td><td>n</td><td>a</td><td>n</td><td>a</td></tr>
<tr><th>negative index</th><td>-6</td><td>-5</td><td>-4</td><td>-3</td><td>-2</td><td>-1</td></tr>
</table>
</center>

1. What is `alphabet[-2]`?


#### The length function

To get the length of a string, use the Python function `len`. 

1. What is `len(alphabet)`?

2. What is `len("6")`?

3. What is `len("")`?

#### Slicing strings

You can get a substring by **slicing** the string using this pattern: `string[start:stop]`. 

1. How would you select the word `"brown"` from the string `string = "The quick brown fox"`?  

You can use positive or negative index values when you slice a string.  If you want to slice all the way to the end, you can leave the end blank:

2. What is `alphabet[-3:]`?


#### Looping through strings

You can loop through the characters of a string using a for-loop:

```python
string = "hello"
for char in string:
    print(char)
```

1. Write a function called `count_char`.  It should input a string and a character, and return the number of times that character appears in the string.  For example 

    ```python
    count_char("banana", "a") # should return 3.  
    ```

#### Additional Practice

1. Write a loop to print all consecutive substrings of a given length. For example, 
    
    ```python
    print_substrings("banana", 4) # should print "bana", "anan", and "nana"  
    ```

    **Hint:** Unlike the `count_char` function, it is not a good idea to loop through the characters in the string.  Instead, loop through the index numbers for the starting positions of substrings you want to print. 

2. Write a function called `count_substrings` that inputs a string and substring, and counts how often that substring appears in the string.  For example 

    ```python
    count_substring("banana", "an") # should return 2. 
    ```

### Fri, Sep 18

Today we talked about **string methods**.  A **method** is a special kind of function that belongs to the object you are using it on.  To call a string method, you use the following syntax.

<center>
<span style="color:blue">**string_name**</span>.<span style="color:red">**method_name**</span>(*any additional arguments*)
</center>

Python has lots of string methods, but today we talked about some of the most important examples.  

1. **The count method.** Try the command `"banana".count("a")`.  What does the `count` method do?  Does it work if the additional argument is a substring like `"an"` instead of a single character? 

2. **The find method.** Returns the index where the first example of a substring can be found in a larger string. If the larger string does not contain the substring, then it returns $-1$.  
    - What is `"banana".find("na")`? 
    - What about `"banana".find("x")`? 
    - What happens if a substring or character occurs more than once, like `"banana".find("a")`? 

3. **The upper and lower methods.** Try these commands: `"Banana".upper()` and `"Banana".lower()`.  

4. **The replace method.** What does the replace method do?  Try these examples to see:
    `"banana".replace("a", "b")`

We did these practice problems:

1. Write a function called `count_vowels` that returns how many vowels (a, e, i, o, u) there are in a string. It helps to use the `.lower()` method to avoid having to check for upper case vowels too. 

This example let us talk about **method chaining** when you call methods like this: `x.method1().method2()`. 


#### Additional Practice

1. Use method chaining to remove punctuation and make every letter lower case for this string: `"hELLo, WOrlD!"`. 

2. Use method chaining to write an expression that converts a string to lower case and replaces spaces with dashes.  So it should convert `"Week 4 Notes"` to `"week-4-notes"`. 


- - - 

### Week 5 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Sep 21 | [TP10][TP10] | Lists
Wed, Sep 23 | [TP10][TP10] | The `in` operator
Thu, Sep 24 | [docs](https://docs.python.org/3/builtins/stdtypes.html#sequence-types-list-tuple-range) | Sequence types
Fri, Sep 25 | [TP10][TP10] | 2-dimensional lists

### Mon, Sep 21

Today we introduced **lists** in Python.  Lists are a type of object the can store more than one value.  We introduced how to define a list using square brackets (including an empty list). 

```python
# Example lists
fruits = ["apple", "banana", "cherry"]
squares = [1, 4, 9, 16, 25, 36]
mixed = [4, True, "ten", 3.14] # Unlike Java arrays, lists can contain more than one type. 
```


#### Basic list operations

Many of the same techniques that work for strings also work for lists, including the following.
<ul style = "column-count: 2;">
<li>Selecting elements
<li>Slicing
<li>Length function (`len`)
<li>Adding lists
<li>Multiplying by an integer
<li>Looping through elements
</ul>


#### Looping through lists 

There are two different ways to loop through the elements in a list.

<div style="display: flex; gap: 20px; justify-content: center">
```python
# Looping through each element in a list
fruits = ["apple", "berry", "cherry"]
for fruit in fruits:
    print("I like " + fruit + " pie")
```
```python
# Looping through each index in a list
fruits = ["apple", "berry", "cherry"]
for i in range(len(fruits)):
    print("I like " + fruits[i] + " pie")
```
</div>


#### Practice 

1. Write a function called `multiply` that multiplies all of the numbers in a list together and returns the result. Use a loop with an accumulator variable to accumulate the product as you go.

2. Write a function called `print_lengths` that inputs a list of strings, and then prints out the length of each string. 

We finished with this example, which requires us to use an empty list as an accumulator variable, and then add new elements to the list as we go.  To add an element to a list, use the `.append` method.  

3. Write a function called `return_lengths` that inputs a list of strings, and then returns a new list that contains the length of each string in the original list.  For example:

    ```python
    return_lengths(["apple", "berry", "cherry"]) # Should return [5, 5, 6]
    ```

#### Additional Practice 

1. Write a function that returns the index of the first even number in a list, or $-1$ if there are no even numbers in the list. Hint: to get the index, you won't be able to loop directly through the elements in the list like you did in the other exercises.  Instead, you'll need to loop through the index values from 0 up to, but not including the length of the list. 


### Wed, Sep 23

We started talking about the **in** operator in Python.  We did this exercise in class:

1. Write a function `print_common_elements(list1, list2)` which prints any elements that appear in both `list1` and `list2`. Hint: You only need to use a single loop combined with a single if-then statement involving the `in` operator. 

After that we talked about reasons why you would want to loop through the indices of a string or list instead of the elements themselves.  We talked about how to solve these two problems:

2. Write a function to print all continuous length 3 substrings of a string. 

3. Write a function to return the index of the first even element in a list of numbers (or -1 if there are no even elements).  

#### Practice 

1. Write a function called `repeat_pair` that returns True if a string has two consecutive characters that are the same (otherwise return False).  

2. What happens if you use your function on a list instead of a string.  Does it still work?


### Thu, Sep 24

We did a workshop in class. 

* **Workshop:** [Sequence types](SequenceTypes.pdf)

#### Additional Practice

1. What is `"Test this"[-1]`?

2. Can you slice from a range?  Try it out: what is `range(10)[2:5]`?  

3. Can you add two ranges together?  What is `range(4) + range(5)`?


### Fri, Sep 25

Today we introduced **2-dimensional lists**.  We started with this example. Suppose I have a grid with data like the following:

<center>
<table class="bordered">
<tr><th>Student</th><th>Homework</th><th>Midterm Exam</th><th>Final Exam</th></tr>
<tr><td>Alice Adams</td><td>90</td><td>85</td><td>80</td></tr>
<tr><td>Bob Brown</td><td>80</td><td>90</td><td>87</td></tr>
<tr><td>Charlie Clark</td><td>60</td><td>75</td><td>72</td></tr>
<tr><td>Daisy Davis</td><td>78</td><td>69</td><td>75</td></tr>
<tr><td>Edward Evans</td><td>81</td><td>90</td><td>97</td></tr>
</table>
</center>

I could store each student's data in a Python list.

```python
student_data = [
    ["Alice Adams", 90, 85, 80],
    ["Bob Brown", 80, 90, 87],
    ["Charlie Clark", 60, 75, 72],
    ["Daisy Davis", 78, 69, 75],
    ["Edward Evans", 81, 90, 97]
]
```

1. What is the value of `student_data[1]`? 

1. What is the value of `student_data[-1][3]`?

1. How would you select the midterm grade for the 4th student?  

1. Write a for-loop to print every entry in the last column. 

1. Suppose that the final grade for the course above is 20% homework, 30% midterm exam, and 50% final exam.  Write a loop that prints each student's name and their final grade.  

Two-dimensional lists are convenient for storing the data in many board games.  

6. Create a 2-dimensional list called `board` that stores the data from this tic-tac-toe board.

<center>
<table class="bordered">
<tr><td></td><td> X  </td><td></td></tr>
<tr><td></td><td> O  </td><td></td></tr>
<tr><td> O  </td><td></td><td> X  </td></tr>
</table>
</center>

7. How would you add an `"X"` to the top right corner of the tic-tac-toe `board`?  

You can also use double indexing for other data structures, like lists of strings:

8. Suppose we have a list:

    ```python
    lst = ["How", "are", "you", "today?"]
    ```

    What is `lst[3][2]`?

9. Here is an example with triple indexing:

    ```python
    triple = [
        ["One", "list"],
        ["Two", "lists"],
        ["One", "more", "list"]
    ]
    ```
    
    What is the value of `triple[-1][1][0]`?


#### Additional Practice 


1. Write a function called `row_sums` that inputs a 2-dimensional list of numbers, and returns a list with the sum of the numbers in each row.  For example:

    ```python
    row_sum([[1, 2], [3, 4], [5, 6]]) # should return [3, 7, 11]
    ```

2. Write a function called `column_sums` that inputs a 2-dimensional list of numbers, and returns a list with the sum of the numbers in each column. You can assume that every row has the same number of elements. For example:

    ```python
    column_sum([[1, 2], [3, 4], [5, 6]]) # should return [9, 12]
    ```

- - - 

### Week 6 Notes

Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Sep 28 | [TP6][TP6] | Recursion
Wed, Sep 30 | [TP6][TP6] | Recursion with return values
Thu, Oct 1  |  | Review 
Fri, Oct 2  |  | **Midterm 1**


### Mon, Sep 28

Today we talked about how to trace a recursive function.  We started with this example:

```python
def fib(n):
    """Computes the n-th Fibonacci number"""
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)  

print(fib(5))
```

We made a table showing how the variable `n` and the return value change as the function recursively evaluates `fib(5)`. 

<center>
<table class="bordered">
<tr><th>&nbsp; n &nbsp;</th><th>return expression</th><th>final value</th></tr>
<tr><td> 5 </td><td> `fib(4) + fib(3)`  </td><td>5</td></tr>
<tr><td> 4 </td><td> `fib(3) + fib(2)`  </td><td>3</td></tr>
<tr><td> 3 </td><td> `fib(2) + fib(1)`  </td><td>2</td></tr>
<tr><td> 2 </td><td> `fib(1) + fib(0)`  </td><td>1</td></tr>
<tr><td> 1 </td><td> 1 </td><td>1</td></tr>
<tr><td> 0 </td><td> 0 </td><td>0</td></tr>
</table>
</center>

After that example, we did this:

* **Workshop:** [Tracing recursive functions](TracingRecursion.pdf)

#### Additional Practice

1. Write a recursive function `is_palindrome` to check if a string is a palindrome (a word that is spelled the same forward and backward like "racecar").  Hint: Use `string[0]` and `string[-1]` to check if the first and last letters are the same.  Then use `string[1:-1]` to get the middle part of the string. A string of length one or zero is automatically a palindrome.  

2. Write a recursive function to add up all of the numbers in a list.  

### Wed, Sep 30


We started by going over example 2 on the [workshop from last time](TracingRecursion.pdf). Then we traced another recursive function example.

```python
def split_string(string):
    """Returns a list of substrings separated by commas."""
    if "," in string:
        location = string.find(",")
        return [string[:location]] + split_string(string[location+1:])
    return [string]

print(split_string("1,cat,2,dog"))
```

We made a table to keep track of the variables in the loop, and what gets returned (both the expression and its eventual value). 

<center>
<table class="bordered">
<tr><th>`string`</th><th>`location`</th><th>Return expression</th><th>Final return value</th></tr>
<tr><td>`"1,cat,2,dog"`</td><td>1</td><td>`["1"] + split_string("cat,2,dog")`</td><td>`["1", "cat", "2", "dog"]`</td></tr>
<tr><td>`"cat,2,dog"`</td><td>3</td><td>`["cat"] + split_string("2,dog")`</td><td>`["cat", "2", "dog"]`</td></tr>
<tr><td>`"2,dog"`</td><td>1</td><td>`["2"] + split_string("dog")`</td><td>`["2", "dog"]`</td></tr>
<tr><td>`"dog"`</td><td>undefined</td><td>`["dog"]`</td><td>`["dog"]`</td></tr>
</table>
</center>

In Python it is usually recommended to use loops rather than recursion, when possible. 

1. Re-write the `split_string` function above without using recursion.  Use a while-loop instead.  


#### Additional Practice

1. One way to calculate the remainder of a (positive) number modulo 7 is to subtract 7 repeatedly until you get something smaller than 7.  For example, 30 → 23 → 16 → 9 → 2.  Write a recursive function called `mod7` that implements this strategy.   

2. Write a recursive function `mod(m, n)` that computes `m % n` for any integers (assuming that `n` is not zero) without using the modulo operator (`%`) or division. 


### Thu, Oct 1

Today we talked about the [midterm 1 review problems](midterm1review.pdf). 


- - - 

### Week 7 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Oct 5  | [TP10.7][TP10.7] | Common patterns in loops (map, filter, reduce) 
Wed, Oct 7  | [TP19.2][TP19.2] | List comprehensions and other shortcuts
Thu, Oct 8  | [TP19.2][TP19.2] | List comprehensions
Fri, Oct 9  | [TP11][TP11]     | Dictionaries

### Mon, Oct 5

We've spent the last two weeks talking about strings and lists (sequence types), and we've seen a lot of examples where we needed to loop through the elements of the sequence with an accumulator variable to accomplish a goal.  These goals often fall into one of three patterns:

1. **Mapping** the sequence to create a new sequence where every element is replaced using some function.

2. **Filtering** which is when we create a new sequence that only contains elements that meet a certain criterion.

3. **Reducing** the sequence to a single number or value like a sum or maximum.

The main differences between these patterns are the type of the accumulator variable and what function or expression you use to help perform the accumulation.  
 
<center>
<table class="bordered">
<tr><th>Pattern </th><th>Accumulator Variable </th><th>Helper Function/Expression</th></tr>
<tr><td>Map </td><td>New list or sequence </td><td>How you want to transform each element</td></tr>
<tr><td>Filter </td><td>New list or sequence </td><td>Boolean function or expression to decide which elements to include</td></tr>
<tr><td>Reduce </td><td>Usually a bool, int, or float </td><td>How you want to combine each element with the accumulator variable</td></tr>
</table>
</center>

Here are examples where we have seen these patterns before. 

1. Write a `prod` function that calculates the product of all of the numbers in a list.

1. Write an `under10` function that creates a new list with exactly the numbers less than 10 from a list of numbers.  

1. Which pattern (map, filter, or reduce) did you use in [Project 2](project2.pdf) to apply a Caesar shift to a string? 

#### Practice

<!-- 1. In Python, there are built in functions `len`, `max`, `min`, and `sum` to perform many common reduce patterns.  One that is not built in is the `prod` function which multiplies elements in a sequence of numbers.  Write a `prod(numbers)` function.
--> 

1. Write a function `decimal2percent` that converts floating point numbers to strings in percent form.  For example `0.5` should become `"50%"`.  

2. Write a function `decimals2percents` that **maps** a list of floating point numbers into a list of percentage strings. Use the `decimal2percent` function as a helper function.

3. Write a function `between0and1` that **filters** a list, keeping only the elements that are between 0 and 1 (inclusive). 


#### Additional Practice

1. Write a `remove_vowels` function that removes all vowels from a string.  

2. Write a function that inputs a list of strings and returns a new list of strings that only contains the strings that have an even length.

3. Write a function called `get_firstname` that returns the first name of any one full name.  Then use that function to map this list to a list of first names.  

    ```python
    fullnames = [
        "Alice Adams",
        "Bob Brown",
        "Charlie Clark",
        "Daisy Davis",
        "Edward Evans",
        "Fiona Foster",
        "George Green",
        "Hannah Hill",
        "Isaac Ives",
        "Jessica Johnson",
        "Kevin King",
        "Lily Lewis",
        "Michael Miller",
        "Nora Nelson",
        "Oliver Owens",
        "Patricia Parker",
        "Quinn Quinn",
        "Rachel Roberts",
        "Samuel Smith",
        "Tina Taylor",
        "Ulysses Underwood",
        "Vanessa Vincent",
        "William Wilson",
        "Xavier Xander",
        "Yolanda Young",
        "Zachary Zimmerman"
    ]
    ```

4. Last week we saw a recursive function to find the greatest common divisor (gcd) of two numbers.  Use that `gcd` function to write a function that finds the greatest common divisor of all of the numbers in a list by reducing the list one pair at a time.


5. In a math formula, like $(x+(y + 3))$, the parentheses have to balance, which means

    * You have equal numbers of opening parentheses `(` as closing parentheses `)`. 
    * As you read left to right, you never have more closing parentheses than opening. 

    Write a function that inputs a formula string, and returns `True` if the parentheses balance.  


### Wed, Oct 7

Today we talked about some shortcuts you can use in Python code.  

#### Multiple assignments (tuple unpacking)

You can define more than one variable in one line:

```python
a, b, c = 4, "five", 6.0
```

#### Assignment operators

```python
# Instead of updating a variable like this:
value = value + 1

# you can do this:
value += 1
```

There are also variations for subtraction, multiplication, division, and even exponents and modulus. 

#### f-strings

To incorporate variables into a string, you can make an **f-string** like so:

```python
name = "Alice"
age = 25
string = f"{name} is {age} years old."
```

1. What does the following code do? 

    ```python
    x, y = 17, 13
    x %= 10
    y /= 10
    print(f"x = {x}, y = {y}")
    ```

#### List comprehensions

A **list comprehension** is a fast way to create a new list by applying a map and/or filter pattern to a sequence, all in one line. A list comprehension has the form:

<center>
[*expression* **for** *variable* **in** *sequence*]
</center>

As an option, you can also include a boolean condition that must be satisfied in order for the expressions to be included in the list. 

<center>
[*expression* **for** *variable* **in** *sequence* **if** *boolean expression*]
</center>

Here are some examples:

```python
# Generate a list of the first 100 perfect squares.
perfect_squares = [n ** 2 for n in range(100)]

# Generate a list of odd perfect squares.
odd_perfect_squares = [n ** 2 for n in range(100) if n % 2 == 1]
```

#### Practice

1. Use a list comprehension to make this list:

    ```python
    ['', 'a', 'aa', 'aaa', 'aaaa', 'aaaaa', 'aaaaaa', 'aaaaaaa', 'aaaaaaaa', 'aaaaaaaaa', 'aaaaaaaaaa']
    ```
    
    where the last item is a string with 10 characters.

1. Use a list comprehension to create a list with the first initial for each of the names from 

    ```python
    fullnames = ["Alice Adams", "Bob Brown", "Charlie Clark", "Daisy Davis", "Edward Evans", "Fiona Foster", "George Green", "Hannah Hill", "Isaac Ives", "Jessica Johnson", "Kevin King", "Lily Lewis", "Michael Miller", "Nora Nelson", "Oliver Owens", "Patricia Parker", "Quinn Quinn", "Rachel Roberts", "Samuel Smith", "Tina Taylor", "Ulysses Underwood", "Vanessa Vincent", "William Wilson", "Xavier Xander", "Yolanda Young", "Zachary Zimmerman"]
    ```

1. Use the `find` method in a list comprehension to create a list with just the first names from the `fullnames` list.

#### Additional Practice

1. Use a list comprehension to filter out all names that start with a vowel in a list of names?

1. What is the value of the following Python expression? 

    ```python
    [len(x) for x in ['ab', 'xyz', 5, -1.0, '1.23'] if type(x) == str]
    ``` 

1. Use a list comprehension to make the list 

    ```python
    ["a", "ab", "abc", "abcd", ..., "abcdefghijklmnopqrstuvwxyz"]
    ```

    using the string

    ```python
    alphabet = "abcdefghijklmnopqrstuvwxyz"
    ```

### Thu, Oct 8

Today we practiced working with list comprehensions.

* **Workshop:** [List comprehensions](ListComprehensions.pdf)

#### Additional Practice

1. The [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes) is a classic way to create a list of prime numbers.  You start with a list of integers from 2 to any $n$.  Then you cross out all multiples of 2 after 2 itself.  Then you move to the next element in the list which is 3 and cross out all multiples of 3 (other than 3 itself).  Then you move the next element which is 5 (since 4 was already removed) and repeat until you reach a number that is greater than the square root of $n$.  Every number that is left in the list must be a prime number.  Try to write a function `remove_multiples(lst, n)` that removes any multiple of $n$ greater than $n$ itself from a list.  



### Fri, Oct 9

A **dictionary** is a special type in Python that holds **key**/**value** pairs.  

```python
# Example dictionary:
month_lengths = {'Jan': 31, 'Feb': 28, 'Mar': 31, 'Apr': 30, 'May': 31, 'Jun': 30, 
                 'Jul': 31, 'Aug': 31, 'Sep': 30, 'Oct': 31, 'Nov': 30, 'Dec': 31}
```

In the dictionary above, the keys are the months (which are strings).  The values are the numbers of days (which are integers).  To access the value in a dictionary, you use the key like you would use an index for a list.   

```python
>>> month_lengths['Apr']
```

Why are they called dictionaries?  The idea is that you can look things up, just like in a real dictionary.  In fact, you could use a Python dictionary to store words and their definitions:

```python
# Using a Python dictionary to store an English dictionary.
definitions = {
    "Aardvark": "a nocturnal burrowing mammal that eats ants and termites",
    "Abacus": "a device for making arithmetic calculations by moving beads",  
    "Abandon": "to leave completely and finally",
}
```


Things to know about dictionaries. 

1. **The keyword <u>in</u> checks keys not values.** You can use the keyword `in` to test if a key is in a dictionary, but not a value. 

    ```python
    'Feb' in month_lengths # True
    30 in month_lengths # False
    ```

2. **You can loop through keys in a dictionary.** Use a loop of the form
<center>
**for** *key* **in** *dictionary*:
</center>

3. **Dictionaries are mutable.**  You can add key/value pairs, change the values for keys, and remove key/value pairs without creating a completely new dictionary.  

    ```python
    # You can change a value in a dictionary.
    month_lengths["Feb"] = 29

    # You can add new key-value pairs to a dictionary by doing this:
    definitions["Embiggen"] = "to make bigger or more expansive"
    ```

    Dekari asked if you can do use the `+=` to change a value in a dictionary. The answer is yes:

    ```python
    # This also works:
    month_lengths["Feb"] += 1
    ```

#### Practice

1. Create a dictionary called `me` that contains three keys: `name`, `age`, and `hometown` to describe yourself. 

1. Write a loop through `me` to print three sentences that say your name, your age, and your hometown. 

1. Write a for-loop through the keys in `month_lengths` that prints a sentence for each month saying how many days it has. 

1. The keys in a dictionary must be unique.  What happens in Python if you try to create a dictionary like this:
<center>
`{'test': 1, 'test': 2}`?
</center>

1. You can make nested dictionaries:

    ```python
    contacts = {
        "Alice": {
            "phone": "555-0123",
            "email": "alice@email.com"
        },
        "Bob": {
            "phone": "555-4567",
            "email": "bob@email.com"
        }
    }
    ```

    How would you get Alice's phone number from the dictionary above? 

#### Additional Practice

1. Write a program to convert the data for each student in the file [grades.txt](https://bclins.github.io/fall24/cs261/grades.txt) into a dictionary like this:
<center>
`{'name': 'Alice', 'homework': '72, 'midterm': 89, 'final': 66}`
</center>


- - - 

### Week 8 Notes

Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Oct 12 |  | Fall break, no class
Wed, Oct 14 | [TP11][TP11] | Dictionaries - con'd 
Thu, Oct 15 |     | Dictionary comprehensions       
Fri, Oct 16 | [TP19.5][TP19.5] | Sets


### Wed, Oct 14

Last time we introduced dictionaries. Instead of using a dictionary, you could store the information for a dictionary in a list of 2 element lists like so:

#### Why Dictionaries?

```python
month_lengths_list = [['Jan', 31], ['Feb', 28], ['Mar', 31], ['Apr', 30], ['May', 31], ['Jun', 30], 
                 ['Jul', 31], ['Aug', 31], ['Sep', 30], ['Oct', 31], ['Nov', 30], ['Dec', 31]]
```
1. What are some reasons why this is less convenient than a dictionary?  

We came up with the following answers to this question:

a. It is harder to access the values for each key.
b. There is no guarantee that the keys aren't repeated.  
c. For large data sets, checking if an element is in a list is much slower than checking if a key is in a dictionary.   

#### Working with Structured Data

2. How could you store the following data in a Python dictionary?  Which column would be the best choice for a key?  Should the values be a dictionary?  A list?  

    Name | StudentID | Email | Courses 
    :---:|:---:|:---:|:--------:
    Alice Adams | 123456 | adams@college.edu | Bio 200, Eng 300, Fren 201, Math 101 
    Bob Brown | 234567 | brown@college.edu | Bio 150, Chem 380, Econ 101, Eng 301
    Charlie Clark | 345678 | clark@college.edu | Art 330, Math 101, Phys 210, Soc 275
    Daisy Davis | 456789 | davis@college.edu | Bio 410, Hist 220, Math 310, Span 202
    Edward Evans | 567890 | evans@college.edu | CS 201, Hist 105, Math 101, Psych 220

3. How could you use your dictionary to see Bob Brown's classes? 

<!--
TOO HARD:
4. How would you get a list of all of the students who are taking Math 101?

    <details>
    ```python
    [reg_data[i]["Name"] for i in reg_data if "Math 101" in reg_data[i]["Courses"]]
    ```
    </details>
-->
 

#### Practice 

1. Write a function called `letter_frequency` that inputs a string, and then returns a dictionary with letters as keys, and the number of times a letter occurs in the string as the value.  For example

    ```python
    letter_frequency("banana") # Should return {'b': 1, 'a': 3, 'n': 2}
    ```

    **Hint:** To add a new letter to a dictionary, you want a command like `d[new_letter] = 1`.  But to increase the value of a letter that you have already seen, you need a different command: `d[letter] += 1`.  Use the `in` operator to check if a letter is already in the dictionary and then use the correct command accordingly. 

#### Additional Practice

1. Write a function called `get_keys` that inputs a dictionary and returns a list of its keys. 

1. Write a function called `get_values` that inputs a dictionary and returns a list of its values. 

1. [Exercise 16.7.01 in Cafiero](https://people.hsc.edu/faculty-staff/blins/books/CafieroPython.pdf#section.16.7)

1. [Exercise 16.7.02 in Cafiero](https://people.hsc.edu/faculty-staff/blins/books/CafieroPython.pdf#page=333)


### Thu, Oct 15

Both lists and dictionaries are examples of **iterable** types in Python. An iterable is an object that you can loop through using a for-in loop.  All sequential types are iterable, but dictionaries are also iterable even though they aren't sequential. We made the following table to compare lists vs. dictionaries.  

<center>
<table>
<tr><th></th><th>Lists</th><th>Dictionaries</th></tr>
<tr><th>Accessing Elements</th><td>`a[i]`</td><td>`d[key]`</td></tr>
<tr><th>Adding New Elements</th><td>`a.append(new_element)`</td><td>`d[new_key] = new_value`</td></tr>
<tr><th>Removing Elements</th><td>`a.remove(element)` or `a.pop(i)`</td><td>`d.pop(key)`</td></tr> 
<tr><th>Looping</th><td>`for elem in a:`</td><td>`for key in d:`</td></tr>
<tr><th>Comprehensions</th><td>`[exp for var in iterable]`</td><td>`{exp1: exp2 for var in iterable}`</td></tr>
</table>
</center>

We used a dictionary comprehension to re-write the `letter_frequency` function from yesterday:

```python
def letter_frequency(string):
    return {letter: string.count(letter) for letter in string}
```

#### Practice

1. Complete the following Python function. <mark>This first problem turned out to be the hardest of the three. We ended up solving it together in class.</mark>

    ```python
    def max_key(d):
        """
        Input: A dictionary d with values that are numbers.
        Output: The key in d with the maximum value.
        Example: max_key({"a": 2, "b": 3, "c": 1}) should return "b".
        """
    ```

    **Hint:** Write a loop with an accumulator variable that represents the top key you've seen so far. 

    <!--
    <details>
    Here is the simplest solution I've been able to come up with (without using any new ideas). 

    ```python
    def max_key(d):
        """
        Input: A dictionary d with values that are numbers.
        Output: The key in d with the maximum value.
        Example: max_key({"a": 2, "b": 3, "c": 1}) should return "b".
        """
        first_key = True
        for key in d:
            if first_key or d[key] > d[best_key]:
                first_key = False
                best_key = key            
        return best_key
    ```

    A shorter (but not really better solution might be to use max(d.values()) to find the largest value, and then loop through the keys until you find the key that has that value.  That would let you ask why max(d) doesn't return what you want.
    </details>
    -->
    
2. Complete the following Python function.

    ```python
    def combine_to_dict(list1, list2):
        """
        Input: Two lists of the same length.
        Output: A dictionary with the items in list1 as keys and the items in list2 as values.
        Example: combine_to_dict(["a", "b", "c"], [1, 2, 3]) should return {"a": 1, "b": 2, "c": 3}.
        """
    ```

3. Complete the following Python function.

    ```python
    def find_keys(d, item):
        """
        Input: A dictionary d and an item. 
        Output: A list of keys that have values containing the item.
        Example: find_keys({1: "cat", 2: "dog", 3: "frog"}, "o") should return [2, 3].
        """
    ```

4. If you wrote the last function using a loop with an accumulator variable, try to re-write it with a list comprehension instead. 


Try testing your functions on the following examples.

```python
# Which of the following students has the highest grade?
grades = {
    "Alice": 85,
    "Bob": 92,
    "Charlie": 78,
    "Daisy": 96,
    "Edward": 89
}

# Which of the following students are taking Math 101?
classes = [
    "Alice": ["Bio 200", "Eng 300", "Fren 201", "Math 101"],
    "Bob": ["Bio 150", "Chem 380", "Econ 101", "Eng 301"],
    "Charlie": ["Art 330", "Math 101", "Phys 210", "Soc 275"],
    "Daisy": ["Bio 410", "Hist 220", "Math 310", "Span 202"],
    "Edward": ["CS 201", "Hist 105", "Math 101", "Psych 220"]
}
```

#### Additional Practice 


1. Write a function called `get_duplicates` that inputs a list of numbers and then returns a list containing only the numbers that appear more than once. For example:

    ```python
    get_duplicates([1, 2, 2, 3, 4, 5, 5, 6, 6, 6]) # should return [2, 5, 6]
    ```

    **Hint:** Start by creating a dictionary that shows the frequency for each number. This step is a lot like the `letter_frequency` function we wrote yesterday. 


### Fri, Oct 16

We started with this problem:

1. Write a Python function called `unique` that inputs a list and outputs a new list with all of the elements from the original list, but not repeats.  For example:

    ```python
    unique([1, 1, 2, 3, 3, 4]) # should return [1, 2, 3, 4]
    ```

    Hint: Use a loop with a list as an accumulator variable.

After that, we tested our function on a list with the words from the file [repeat_words.txt](repeat_words.txt). Our `unique` function was really slow.  

#### Searching in a List versus a Dictionary

Checking if an item is in a list is slow because you have to check elements one at a time. If the list has length $n$, then it might take as many as $n$ steps before you find the item.

* Worst case: $n$ steps
* Average case: $n/2$ steps

Checking if a key is in a dictionary is much faster because Python uses [hash tables](https://en.wikipedia.org/wiki/Hash_table) to look-up the keys in a dictionary.  Hash tables are a little complicated, but the important thing to know if that it only takes a very small number of steps to check if a key is in a dictionary, even if there are lots and lots of keys. 

2. Re-write the `unique` function by using a dictionary as the accumulator variable.  Store the items from the original list as the keys of the dictionary, and use what ever values you want (the values won't matter).  At the end, convert the dictionary to a list of keys using the `list` function. 

#### Sets in Python

A **set** is a type in Python that stores a set of items with no repeats.  You can think of it as something like a dictionary with keys but no values.  

```python
example_set = {"a", "b", 1, 2}
```

You can tell that this is a set and not a dictionary because it does not colons to separate keys from values. 

You can also create a set by using the built in `set` function which converts any iterable type to a set.  

```python
print(set([1, 2, 3, 4]))
```

3. Re-write the `unique` function so that it uses `set` to convert a list to a set and then use `list` to convert back to a list. 

Remember that sets are not **subscriptable** which means you can't access elements of a set `s` using `s[i]` or `s[key]` like you can for sequence types or dictionaries.  That is because the order in which elements appear in a set does not matter.  But sets are **iterable** so you can loop through the elements in a set. 


<!--
I ran out of time before I could do this: We used option3 to re-write the `unique()` function. 
 
```python
def unique(lst): return list(set(lst)) 
# Notice that you can define a function all on one line if it is really simple!
```

You can also use curly braces to create a set like this:

```python
example_set = {"a", "b", 1, 2}
```



<!--
ThinkPython includes the following example that shows how much faster dictionaries can be.  A word is reversible, if it is still a valid word when you reverse its letters, e.g., "part" and "trap". Compare the following two functions that both search through the list of words in [words.txt](https://bclins.github.io/fall24/cs261/words.txt) to count how many words are also valid words when they've been reversed.  

```python
with open("words.txt") as file:
    word_list = [line.strip() for line in file.readlines()]
word_dict = {word: 0 for word in word_list}

def reverse(s):
    output = ""
    for c in s:
        output = c + output
    return output

def count_reversible_words1(word_list):
    count = 0
    for word in word_list:
        if reverse(word) in word_list:
            count += 1
    print("Method 1: There are", count, "reversible words")

def count_reversible_words2(word_dict):
    count = 0
    for word in word_dict:
        if reverse(word) in word_dict:
            count += 1
    print("Method 2: There are", count, "reversible words")

count_reversible_words2(word_dict)
count_reversible_words1(word_list)
```

The reason why it is easier to check if an element is a key in a dictionary than to check if it is an element of a dictionary has to do with the algorithms.  Checking if an element is in a list uses a **linear search** algorithm which checks every element of the list one at a time until it either finds a match or reaches the end.   This can be slow if the list is very long.  Checking if a key is present in a dictionary uses a completely different algorithm called a **hash table lookup**.  That has the following steps:

* **Step 1.** Input a key.
* **Step 2.** Use a hash function to calculate a hash value for the key.  The hash function is a fast function that calculates a number that points to a location in computer memory.  
* **Step 3.** Check the computer memory at the hash value location.  This will tell you if the key is valid for the dictionary.  

Both steps 2 and 3 in the algorithm are very fast, even if the dictionary is very long.  

Notice that we defined `word_dict` in the program above using a **dictionary comprehension** which is an expression of the form

<center>
{ *expression***:** *expression* **for** *variable* **in** *sequence* }
</center>

Dictionary comprehensions work just like list comprehensions.  You can also add a boolean condition to restrict which key/value pairs are included if you want:

<center>
{ *expression***:** *expression* **for** *variable* **in** *sequence* **if** *boolean expression*}
</center>

We finished by doing the following exercise. 



### Fri, Oct 16

We also talked about using a dictionary as a **memo** in order to **memoize** a recursive function. We used this example. 

```python
# This simple recursive function is very slow when n gets big 
def fib1(n):
    """Returns the n-th Fibonacci number."""
    if n < 2:
        return n
    else:
        return fib1(n - 1) + fib1(n - 2)

known = {0: 0, 1: 1} # this is a memo variable that stores known Fibonacci numbers
def fib2(n):
    """Returns the n-th Fibonacci number (memoized version)."""
    if n in known:
        return known[n]
    else:
        known[n] = fib2(n - 1) + fib2(n - 2)
        return known[n]
```

This dramatically improves the performance of this algorithm.  Without memoization, calling `fib1(40)` took about 20 seconds on my computer.  But calling `fib2(40)` returns the answer almost instantaneously. 

-->



- - - 

### Week 9 Notes


 
Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Oct 19 | [TP19.5][TP19.5] | Set operations & comprehensions
Wed, Oct 21 | [TP12][TP12] | Tuples 
Thu, Oct 22 | [TP12][TP12] | Tuples 
Fri, Oct 23 |   | Search algorithms 

### Mon, Oct 19

#### Set Comprehensions

You can create **set comprehensions** in Python, just like list and dictionary comprehensions. 

```python
letters = {c for c in "hello world!" if c.isalpha()}
print(letters)
```

1. What is the difference between 

    ```python
    xs = {n**2 % 5 for k in range(100)}

    ys = [n**2 % 5 for k in range(100)]
    ```

2. Why can't you use `{}` to create an empty set? 

If you want to create an empty set, use the function `set()` with nothing between the parentheses.  

#### Set Methods 

Sets have different methods than dictionaries or lists, although there is some overlap.  Here are some important set methods.  

* **The add method.** To add items to a set, use the `.add(item)` method. Note that this is called add, not append!

* **The remove and discard methods.** To remove items from a set, use the `.discard(item)` method. You can also use the `.remove(item)` method, but be careful with that one since it raises an error if the item is not in the set.   

#### Set Operations

Suppose that $A$ and $B$ are sets.  Then 

* The **intersection** of $A$ and $B$ is the set of all elements that are contained in both $A$ and $B$.  
* The **union** of $A$ and $B$ is the set of all elements that are contained in $A$ or in $B$.  
* The **difference** of $A$ minus $B$ is the set of elements in $A$ that are not in $B$. 

1. Suppose we have two sets: 

    ```python
    mammals = {"dogs", "cats", "elephants", "humans"}
    pets = {"dogs", "cats", "goldfish", "turtles"}
    ```
    
    What are the intersection, union, and differences of these two sets? 

2. Write a function called `intersection` that inputs two sets `s` and `t` and returns their intersection.

3. Write a function called `difference` that inputs two sets `s` and `t` and returns the set difference `s` minus `t`. 

4. If you didn't use set comprehensions, try re-writing your functions to use set comprehensions. 




Now that we've gone to the trouble to make Python functions to perform these set operations, I should tell you that Python has special built in operators for sets.  It also uses the comparison operators `==, <, >, <=, >=` to see if two sets are equal or if one contains another. 

<center>
Operation | Python operator 
:---:|:---:
Intersection | `s & t`
Union        | `s | t`
Difference   | `s - t`
Subset       | `s <= t`
Superset     | `s >= t`
</center>

5. What happens if you try to add two sets with the `+` operator?  What if you try to multiply sets with `*`?

#### Additional Practice

1. A [quadratic residue](https://en.wikipedia.org/wiki/Quadratic_residue) modulo $n$ is the remainder of a perfect square when you divide by $n$.  For example, 16 is a perfect square and 16 divided by 7 has a remainder of 2, so 2 is a quadratic residue modulo 7.  Write a set comprehension to find all of the quadratic residues modulo 7. Hint: You only need to use the first 7 perfect squares, because after that the remainders repeat. 

2. Write a Python function that finds the set of quadratic residues modulo $n$ for any $n$. 

3. Write a Python function called `union` that returns the union of two sets without using the union operator `|` or the built in `.union` method.

<!--
3. <mark>Maybe save this for when we talk about aliasing and mutability?</mark>Here is one way to define the union function for two sets that causes an annoying side-effect when you use it.  

    ```python
    def union(s, t):
        output = s
        for item in t:
            output.add(item)
        return output
    ```

    What happens if you have two sets `small = {1, 2, 3}` and `big = {4, 5, 6}` and you call `union(small, big)`.  What is the value of the variable `small` after you call this function? Why? 
-->


### Wed, Oct 21

Today we introduced **tuples**.

1. Try entering `x = 1, 2, 3` into the Python shell.  What is `type(x)`?

A tuple is a sequence type like a list, except tuples are immutable.  You can add tuples, access values at an index, slice, and even multiply tuples by positive integers, just like lists.  But you cannot add new elements (there's no `.append()` method), remove elements (no `.remove()` or `.pop()` methods) or change the value of an element at an index. 

When entering a tuple, you can wrap the comma separated expressions in parentheses.  

```python
x = (1, 2, 3)
x = 1, 2, 3          # These are the same
```

```python
z = (1,)             
z = 1,               # These are the same (both are a tuple with one element)
```

2. Why can't you create a tuple with one element like this?

    ```python
    z = (1)
    ```

3. How many elements does the following list have.  What types are the elements?

    ```python
    y = [1, 2, (3, 4)]
    ```

4. How do you create an empty tuple? Try `z = ()`. Does that work?

#### Applications of Tuples

1. **Tuple Assignment.**  You can assign a tuple of values (on right of the assignment operator `=`) to a tuple of variables (on the left side). 

    a. Try entering `a, b = 1, 2`.  What are the values of `a` and `b`?
    b. What happens if you try `a, b, c = 1, 2`?
    c. What if you try `a, b = 1, 2, 3`?

2. **Tuple Return Values.** Some algorithms find more than one value and it would be nice if a function implementing an algorithm could return both. You can use a tuple as a return value to do this.

    ```python
    def divide(a, b):
        """Returns the quotient and the remainder for a divided by b."""
        return a // b, a % b

    # Both of these work:
    quotient, remainder = divide(17, 5)

    pair = divide(17, 5)
    ```

3. **Looping Through Index/Value Pairs in a List**. Sometimes when you loop through a list, you want both the index and value for each element.  There is a function called `enumerate()` to get these for any sequence type.  

    ```python
    colors = ["red", "green", "blue"]

    for i, item in enumerate(colors):
        print(f"Item {i} is {item}")

    # To get a better idea what the enumerate function does, try this command:
    print(list(enumerate(colors)))
    ```

4. **Looping Through Key/Value Pairs in a Dictionary**. You can do something similar to simultaneously loop through both the keys and values of dictionary using the `.items()` method.  

    ```python
    month_lengths = {'Jan': 31, 'Feb': 28, 'Mar': 31, 'Apr': 30, 'May': 31, 'Jun': 30, 
                     'Jul': 31, 'Aug': 31, 'Sep': 30, 'Oct': 31, 'Nov': 30, 'Dec': 31}

    for month, days in month_lengths.items():
        print(month, "has", days, "days.")

    # Try these commands to compare these three dictionary methods.
    print(list(month_lengths.items()))
    print(list(month_lengths.keys()))
    print(list(month_lengths.values()))
    ```

5. **Using Tuples as Keys in a Dictionary** Unlike lists, tuples are hashable, which means that they can be used as keys for dictionaries.  This is useful, for example, if you have data on a grid.  We used a dictionary to store moves on a tic-tac-toe board:

    ```python
    board = {(1,1): "X", (2,0): "0", (0,1): "X"}

    for row in range(3):
        for col in range(3):
            if (row, col) in board:
                print(board[row, col], end="")
            else:
                print(".", end="")
        print()
    ```  


### Thu, Oct 22

Today we summarized what we've learned about Python data structures (lists, dictionaries, sets, and tuples).  

* **Workshop**: [Data structures](DataStructures.pdf)

### Fri, Oct 23

Sometimes it is helpful if the elements in a list are sorted in increasing or decreasing order.  

One advantage of having a sorted list is that it is much faster to check whether an element is in a sorted list.  We compared the following two **search algorithms**:

* **Linear Search**: Given a list and a target element, loop through the elements of the list until you find one that matches the target element. 
* **Binary Search**: Given a sorted list and a target element, recursively check the middle element of the list.  There are three possibilities:
    - If it is the target element, you are done.
    - If the middle element is bigger than the target element, then recursively search the bottom half of the list. 
    - If the middle element is smaller than the target element, then recursively search the top half of the list. 

Binary search can be much faster than linear search. Suppose that a list has length $n$.  The **time complexity** of linear search is $O(n)$ which means that the number of steps to run the algorithm is roughly proportional to $n$.  That means that if a list is twice as long, the linear search will typically also take twice as long.  

Each step in a binary search cuts the length of the list by half. So the total number of steps is proportional to the **logarithm** of $n.$ In computer science we use $\log(n)$ to mean the base-2 logarithm of $n$.  Recall that a base-2 logarithm outputs the power of 2 needed to equal $n$.  So for example:

<center>
<table>
<tr><th>$n$</th><td>1</td><td>2</td><td>4</td><td>8</td><td>16</td><td>32</td><td>64</td></tr>
<tr><th>$\log(n)$</th><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td></tr>
</table>
</center>

We say that binary search has a time complexity of $O(\log(n))$.  That means if we double the length of the list, it only takes one extra step to search for a target element.  That is much faster!  The disadvantage is that binary search only works if the list is already sorted. 

We finished by talking about how to implement the binary search algorithm.  We use a recursive approach, but you could also use a while-loop (see the [Wikipedia article on binary search](https://en.wikipedia.org/wiki/Binary_search)). <mark>Note: The recursive version that I wrote is slower than the non-recursive version because each time you slice a Python list you create a new list in memory and that takes $O(n)$ time.</mark>
 
```python
def binary_search(seq, target):
    """
    Input: A sequence in increasing order and a target item to search for.
    Output: Returns True if the sequence contains the target, otherwise False.
    """
    n = len(seq)
    if n < 1:
        return target in seq
    else:
        m = (n-1) // 2
        val = seq[m]
        if val == target:
            return True
        elif val <  target:
            return binary_search(seq[m+1:], target)
        else:
            return binary_search(seq[:m], target)
```

<!-- 
Non-recursive version.  I decided this one would be a little harder to explain. But it is much faster!
```python
def binary_search(sorted_list, target):
    lo = 0
    hi = len(sorted_list) 
    while (lo < hi):
       m = (lo + hi) // 2
        if sorted_list[m] == target:
            return True
        elif sorted_list[m] < target:
            lo = m + 1
        else:
            hi = m
    return False
```
-->

Then we tested our function on a text file [misspelled.txt](misspelled.txt) that contains some misspelled words.  We started with a naive search using the **in** operator to check if words are misspelled by looking them up in the [words.txt](https://bclins.github.io/fall24/cs261/words.txt) file.  This was very slow.  Then we sped things up by using the `binary_search` function above. 

```python
with open("words.txt") as file:
    dictionary = [line.strip() for line in file]

with open("misspelled.txt") as file:
    words = [line.strip() for line in file]

count = 0
for i, word in enumerate(words):
    if word not in dictionary:
        count += 1
    if i % 1000 == 0:
        print(i)
print(f"There are {count} misspelled words.")
```


- - - 

### Week 10 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Oct 26 |  | Sorting
Wed, Oct 28 | [TP10.11][TP10.11] | Aliasing and mutability
Thu, Oct 29 | [C9.2][C9.2] | Program structure
Fri, Oct 30 | [C9.3][C9.3] | Function structure & incremental development 


### Mon, Oct 26

We started by talking about **lexicographical ordering** for sequence types. 


1. What are the values of each comparison below?

    a. `(1, 2) < (3,1)`

    b. `(1, 2, 3) > (1, 2)`

    c. `(1, 2, 3) < [2, 3, 4]`

    
After that, we did this workshop about the `sort` method and the `sorted` function.

* **Workshop:** [Sorting](Sorting.pdf)

<!--
<center>
<table class="bordered">
<tr><th>`sorted()` function</th><th>`.sort()` method</th></tr>
<tr><td>Works for any iterable type </td><td>Only works for lists</td></tr>
<tr><td>Returns a new list</td><td>Returns nothing (sorts in place)</td></tr>
<tr><td>Slightly slower</td><td>Slightly faster</td></tr>
</table>
</center>
-->

#### Additional Practice 

1. Use the `sorted` function to create a new function called `median`. The `median` function should input a list of numbers and return the median number in the list.  Recall that if a list has an even length, then the median number is the average of the two middle values. 

2. Let `words = ["this", "is", "a", "cat"]`. 

    a. Write a list comprehension to convert `words` into a list of tuples.  Each tuple in the list should be a pair with the length of a word, followed by that word, e.g., `(3, "cat")`.  

    b. Use the function `sorted` on your list of tuples.  

    c. After you have sorted your list of tuples, how could you extract a list with just the words, but still in the same order (short words first, long words last)?  


<!-- 
Exercise we didn't have time for (not sure if it is good since it is a little tricky to count the vowels):

5. Sort the words base on how many vowels they have
-->

### Wed, Oct 28

<!-- NOTE TO SELF: This seemed like it would be a lot of material, but we actually finished 10 minutes early.  So add some extra practice problems at the end next time! -->

We started by talking about the `bottom_two` function from the workshop last time.  Here is a bad way to implement the function:

```python 
def bottom_two(lst):
    """Bad implementation (mutates the list).""" 
    lst.sort()
    return tuple(lst[:2])

xs = [3, 5, 4, 1, 2]
print(bottom_two(xs))
print(xs)
```

That's a little weird, this function has a **side effect** which means that it affects the program in a way other than just the value it returns. In this case the function has the side effect of sorting the list in addition to returning its two lowest values. A **pure function** only affects the program by the value it returns.  You should usually try to write pure functions when possible.  Here is another example of a function that has a side effect. 

```python
def union(list1, list2):
    result = list1
    for item in list2:
        if item not in result:
            result.append(item)
    return result

# This function has a very weird side effect:
xs = [1, 2, 3]
ys = [3, 4, 5]
print(union(xs, ys))
print(xs)
print(ys)
```

To understand the second example, you have to understand **aliasing**. 

1. Try this code.  What happens:

    ```python
    a = [3, 2, 1]
    b = a
    b.append(4)
    print(a)
    print(b)
    ```

2. Dictionaries & sets are also mutable, so you have to watch out for aliasing. What does the following code do?

    ```python 
    old_prices = {"apples": 3, "bananas": 2, "eggs": 2}
    new_prices = old_prices
    new_prices["eggs"] = 100
    print(old_prices)
    print(new_prices)
    ```

3. Consider the following code and try to predict what it will do. 

    ```python
    def add_item(lst, item):
        lst.append(item)

    def reassign(lst):
        lst = [5]

    lst = [1, 2, 3]
    add_item(lst, 4)
    print(lst)
    reassign(lst)
    print(lst)
    ```

Why doesn't `reassign` change `xs`? The `append` method mutates an existing object and all variables referencing that object will be affected.  But the command `lst = [5]` reassigns the local variable `lst` to reference a new object in memory, but that only affects the local variable, not the old object.  


Try these experiments to get a feeling for how this works.

4. Let `a = [1, 2, 3]` and `b = a + [4]`.  Does that change `a`?  

5. What about `a = [1, 2, 3]` and `b = a` followed by `b += [4]`?  Does that change `a`?

Note that adding two lists creates a new list, but the `+=` operator does not! 

6. Let `x = "test"` and `y = x` followed by `y += "s"`. Does that change `x`? Why not?




### Thu, Oct 29

Up to now, we haven't worried much about how we structure our programs. Here is the recommended layout for a Python program.

<div class="Theorem">
1. **Docstring**. Start with a docstring that includes your name (as the author of the program) along with a brief description of what the program does. 

2. **Imports** (if any). If you need any modules, the import statements go right after the docstring, near the top of the file. 

3. **Constants** (if any). Put any global constants next. Try to use as few constants as possible, and avoid using any non-constant global variables if you can.  

4. **Function Definitions**.  These will usually be the biggest part of any program.  

5. **Main Function**.  Any code that you want to execute automatically when you run your program should be put into a function called `main()`.  It is your choice whether to put the `main()` function at the top or bottom of your program, but you always call the `main()` function at the very end of the program.  
</div>

We constructed an example Python program called `vowels.py`. 

```python
"""
Program: Vowels
Author: Brian Lins

This program has tools for working with vowels in strings.
"""

VOWELS = "aeiouAEIOU"

def count_vowels(string):
    """Returns the numbers of vowels in a string."""
    total = 0
    for c in string:
        if c in VOWELS:
            total += 1
    return total

def remove_vowels(string):
    """Removes all of the vowels from a string."""
    new_string = ""
    for c in string:
        if c not in VOWELS:
            new_string += c
    return new_string

def main():
    example_string = "The quick brown fox jumped over the lazy dog."
    print(count_vowels(example_string))
    print(remove_vowels(example_string))
    
if __name__ == "__main__":
    main() 

```

Notice the last two lines in the program. In Python there is weird recommended way to call the `main()` function: 

```python
# You can call the main function this way:
main()

# But this is the recommended way to call main:
if __name__ == "__main__":
    main()
```

This recommendation has to do with the structure of more complicated Python programs.  Python programs can import other Python programs as modules to build more complex programs.  When you import a module, you typically only want to import functions from the module.  You usually don't want any code in the module to automatically run.

Python has a special variable called `__name__` that is set when the program starts. If the program is running as a **script** (i.e., it is the program that you are running), then `__name__` is automatically assigned the value `"__main__"`. Otherwise, if the program is being imported as a **module**, then `__name__` is set to the name of the module.  

1. Create two `.py` files.  Call one `test_module.py` and the other `test_script.py`.  In each file, include the following line:

    ```python
    print(__name__)
    ```

    In the `test_script.py` file also add a line to `import test_module`.  Now run `test_script.py`.  

2. What is the type of the `__name__` variable?  

One reason Python has weird variable names like `__name__` and `__main__` with double underscores (called **dunders** for short) is so that they won't conflict with user-defined variable names.  In big programs it can be a real problem if one part of the program has a variable name that conflicts with another part.  

Another example of a dunder variable is `__doc__`.  Every function has a `__doc__` variable which is equal to that function's docstring.  This is one reason why you should get in the habit of writing a clear docstring to explain what each function does.  

3. What happens if you use an inline comment like the example below instead of a docstring?

    ```python
    def example_function():
        # This is an example function. 
        return "Hi!"
    ```
    
    What is the value of `example_function.__doc__`?

#### Practice

1. Create a Python module called `stat_tools.py`.  Your module should include a docstring with your name and a description of the program.  You should also include the following functions:

    - An `average` function that inputs a list of numbers and returns the average.
    - A `median` function that inputs a list of numbers and returns the median.  
    - A `main` function that includes some examples of how to use the other functions.  

2. Import your `stat_tools.py` module into another Python script.  Test it out and see if it works! 

#### Additional Practice

1. Add a `mode` function to your `stat_tools.py` module.  Recall that the mode is the number that occurs the most often. Hint: This one is pretty challenging, since you need to count how often each number occurs (you can use the `.count()` method).  

1. The **standard deviation** of a list of $n$ numbers $x_0, x_1, x_2, \ldots, x_{n-1}$ is defined by the formula
$$\sqrt{\sum_{i = 0}^{n-1} \frac{(x_i -\bar{x})^2}{n-1}}$$
where $\bar{x}$ is the average.  Write a Python function called `stdev` to calculate the standard deviation of a list of numbers, and add it to your `stat_tools.py` module. 

<!--
1. Given a list of $n$ numbers $x_0, x_1, \ldots, x_{n-1}$, the q-th quartile should be located at index $i$ where 
$$i = \frac{(n-1)q}{4}.$$
Therefore, if $i$ is an integer, then the $q$-th quartile is $x_i$.  However, if $i$ is not an integer, then you need to interpolate between the two points closest to that location.
In that case, the formula for the quartile is 
$$(i - k) x_k + (m - i) x_{m}$$
where 
$$k = \operatorname{floor}(i) \text{ and } m = \operatorname{ceil}(i).$$
-->

### Fri, Oct 29

We started by talking about the `from` and `as` keywords when you import modules.  

1. Suppose I create a Python module called `circles.py` that contains the following code.

    ```python
    """
    Program: circles.py
    """

    from math import pi as PI 

    def area(radius):
        return PI * radius ** 2

    def circumference(radius):
        return 2 * PI * radius
    ```

    - If I import this module into another Python program, how will I get the value of `PI`?
    
    - Is it possible to just import the `area` function without importing `PI`?


After that, we talked about the structure of functions. 
A function should do exactly what it says it will do in its docstring.  You should be able to use a function and trust that it will produced the correct output every time, without looking at how it works.  In programming, we think of a function as a **black box**, which means we can use it reliably without knowing what is inside.  

Here are somethings to keep in mind when writing functions. 

* **Use Parameters Not Global Variables.** Don't pass information into functions using global variables, especially if those global variables might change.  All of the information a function needs should be included in the list of parameters. The one exception is if you have global constants. 

* **Avoid Unintended Side Effects.** A **side effect** is when a function does more than just finding its return value. A **pure function** is one with no side effects, it just returns a value at the end.  An **impure function** might change the values of a mutable parameter (like a list or dictionary) in addition to calculating a return value.  It can be hard to debug impure functions.  One nice thing about Python is that it won't let you change the values of immutable global variables from inside a function, unless you use a special keyword.  Keep in mind that a print statement inside a function is impure, since printing output on the computer screen is a side effect!  That doesn't mean you shouldn't do it, but be sure to explicitly describe any intentional side effects of a function when you write the docstring. 

We finished by talking about **incremental design** where a programming task is broken into small manageable steps that can be tackled one at a time.  

1. Last time we wrote a program called `stat_tools` that included a `median` function.  Another useful function you might want is a function to find the first quartile (the 25th percentile) which is defined as the median of the numbers in the bottom half of the list.  

    a. If the length of a list is an odd number $n$, then what is the index of the middle element in the list? 

    b. If the length is even, then which two indices are closest to the middle?  

    c. Write a function called `bottom_half` that returns the numbers in the bottom half of a list. Hint: How could you sort the list and slice the result so that you stop at the right point?  

    d. How would you use the median function to make a `bottom_quartile` function? 



#### Additional Practice

1. What is wrong with the `caesar_shift` function below? How could it be improved?  

    ```python
    ALPHABET = "abcdefghijklmnopqrstuvwxyz"

    text = "the quick brown fox jumped over the lazy dog."

    def caesar_shift(n):
        """Shift all the letters in text by n places, wrapping back around after z."""
        output = ""
        for c in text:
            if c in ALPHABET:
                position = ALPHABET.find(c)
                new_c = ALPHABET[(position + n) % 26]
                output += new_c
            else:
                output += c
        return output

    print(caesar_shift(5))
    ```

2. Modify the `bottom_quartile` function to make a `quartile(k, nums)` function.  If the parameter `k` is 1, then it will return the 1st quartile (25th percentile), if `k` is 2, it returns the median (i.e., the 2nd quartile), and if `k` is 3, then it will return the 3rd quartile (75th percentile).



- - - 

### Week 11 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Nov 2  |                  | More string methods
Wed, Nov 4  | [TP14.2][TP14.2] | Reading & writing files         
Thu, Nov 5  | [TP14.2][TP14.2] | Reading & writing files - con'd 
Fri, Nov 6  |                  | Testing & debugging


### Mon, Nov 2

Today we did this workshop about the `join`, `replace`, `split`, and `strip` string methods.  

* **Workshop**: [String methods](StringMethods.pdf)

#### Additional Practice

1. Write a function that will find any anagrams in a sentence.  An anagram is a word that can be rearranged to form another word using every original letter exactly once.  For example, "rescue" and "secure" are anagrams for each other. Your program should use a nested loop to check every pair of words to see if they are anagrams.  It should return a list of tuples that contain anagram pairs.  For example, 

    ```python
    s = "Listen to the silent student who can study when the room is dusty"
    anagrams(s)  # [("Listen", "silent"), ("study", "dusty")]
    ```



### Wed, Nov 4

We talked about how to write to files from Python.  When you open a Python file, the default option is to open the file **read-only** which means you cannot change the file's contents.  It is possible to re-write the contents of a file if you open it with the optional `"w"` argument.  

1. Try the following short Python program:

    ```python
    file = open("example.txt", "w")
    file.write("Hello!")
    file.close()
    ```

    What is contained in the file `example.txt`?  Notice that when we open files with the optional argument `"w"`, it allows us to write the file.  Any contents that were previously in the file will get overwritten.  

2. Notice that if you use the `.write()` method multiple times, it does not add the contents on separate lines in the file. You have to add a newline character `\n` at the end of the string you are writing to get a line break.  Write a program to print the contents of this list: `fruits = ["Apple", "Banana", "Orange", "Lemon"]` each on a separate line of the file. 

3. If you would like to keep the old contents of a file and just add on to them, use `"a"` as the optional argument when you open.  Try closing the file after adding the fruit from the `fruits`.  Then open the file again and this time add `"Grapes"` without overwriting the other fruit in the file.

You can run into trouble if you forget to close a file object in Python because of the way the computer operating system handles files that are not closed.  It is recommended to use a special `with` keyword whenever you open a file in Python:

```python
with open("example.txt", "w") as file:
    file.write("Hello!")
```

This code does the exact same thing as the code in exercise 1, but this way you won't have to remember to close the file at the end.  The `with` keyword takes care of that automatically.  We will always use this approach to open files from now on. 

<!-- NOTE TO SELF: THIS NEXT EXERCISE IS REALLY TOO HARD.  I ENDED UP SPENDING A WHOLE CLASS PERIOD ON JUST THE CONVERSION FROM CELSIUS TO FAHRENHEIT AND LIST COMPREHENSIONS WITHOUT EVER GETTING TO WRITING FILES.  PICK SOMETHING THAT CAN BE DIRECTLY WRITTEN TO A FILE WITHOUT SO MUCH PRE-PROCESSING NEXT TIME. --> 

The file [average_temps.txt](https://bclins.github.io/fall24/cs261/average_temps.txt) contains data on the average high temperature in Farmville, VA for each day of the year.  Save the file on your computer and open the data:

```python
with open("average_temps.txt") as file:
    data = [line.strip().split(";") for line in file.readlines()]
```

<!-- NEXT TIME SKIP THE readlines METHOD.  JUST USE read AND split TO SPLIT AT NEWLINES. IT'S NOT BEST PRACTICE, BUT IT IS WORTH AVOIDING THE COGNITIVE OVERLOAD. 

It is also okay if the data is a list of strings instead of a list of lists.  That might be worth the extra practice. 
-->

1. Now that you have the data, write a program that converts the data from Fahrenheit to Celsius and then saves the data in new file called `celsius_temps.txt`.  Recall that the formula to convert Fahrenheit to Celsius is 
$$C = \tfrac{5}{9}(F - 32).$$


#### Additional Practice 

1. Write a program that uses the same data to find the average high temperature (in Fahrenheit) for each of the twelve months and then writes that information into a file `monthly_temps.txt`.

### Thu, Nov 5

Last time we looked at the file [average_temps.txt](https://bclins.github.io/fall24/cs261/average_temps.txt) and started a program to convert the Fahrenheit temperatures into Celsius. That was challenging, so today we did a workshop to think about how to write that program. 

* **Workshop**: [Average temperatures](AverageTemps.pdf)

After you finish the problems on the worksheet, try to write the two programs from yesterday:

1. Write a program that converts the data from Fahrenheit to Celsius and then saves the data in new file called `celsius_temps.txt`.  Recall that the formula to convert Fahrenheit to Celsius is 
$$C = \tfrac{5}{9}(F - 32).$$


2. Write a program that uses the same data to find the average high temperature (in Fahrenheit) for each of the twelve months and then writes that information into a file `monthly_temps.txt`.


### Fri, Nov 6

We started by talking about how to write the file `celsius_temps.txt` that we've been working on since Wednesday.  


Then we talked about debugging & testing programs.  

#### Types of Errors

* **Syntax errors** are errors in the structure of the program that the computer can detect before running the code. Examples include mismatched parentheses, or incomplete lines of code. 
* **Runtime errors** are errors that occur while the program is running. This category includes **type errors** where the computer tries to use a function or operator with a variable or expression of the wrong type. 
* **Semantic errors** happen when the program runs without an error message, but the output is incorrect.

Keep in mind that syntax refers to the structure and grammar of a program, while semantics refers to its meaning.  Computers are very picky about syntax, but they are completely oblivious to semantics. 

1. Download and save the program [gradebook.py](gradebook.py). Try to run the program.  What happens?  Can you fix the bugs? What types of bugs are there? 

    ```python
    """
    Grade Book Program - Debugging Exercise
     
    This program tracks student grades, calculates averages, assigns letter
    grades, and finds the top student. It contains 3 bugs. Run it, read the
    output carefully, and figure out what's wrong.
     
    Expected output (when fixed):
     
        Grade Report
        ------------
        Alice: average 91.3 -> A
        Bob: average 71.0 -> C
        Charlie: no grades yet
        Daisy: average 72.3 -> C
     
        Top student: Alice (91.3)
    """
     
    def calculate_average(grades):
        return sum(grades) / len(grades)
     
     
    def get_letter_grade(average):
        if average >= 90:
            return "A"
        elif average >= 80:
            return "B"
        elif average > 70:
            return "C"
        elif average >= 60
            return "D"
        else:
            return "F"
     
     
    def find_top_student(gradebook):
        best_name = None
        best_average = 0
     
        for name, grades in gradebook.items():
            average = calculate_average(grades)
            if average < best_average: 
                best_name = name
                best_average = average
     
        return best_name, best_average
     
     
    def print_report(gradebook):
        print("Grade Report")
        print("------------")
        for name, grades in gradebook.items():
            if len(grades) == 0:
                print(f"{name}: no grades yet")
            else:
                average = calculate_average(grades)
                letter = get_letter_grade(average)
                print(f"{name}: average {round(average, 1)} -> {letter}")
     
     
    def main():
        gradebook = {
            "Alice": [95, 88, 91],
            "Bob": [70, 71, 72], 
            "Charlie": [],
            "Daisy": [64, 73, 80],
        }
     
        print_report(gradebook)
     
        top_name, top_average = find_top_student(gradebook)
        print()
        print(f"Top student: {top_name} ({round(top_average, 1)})")
     
     
    if __name__ == "__main__":
        main()
    ```

#### Additional Practice

1. <!-- This is probably too hard!--> The following Python function does a binary search through a sorted list.  It should return the index of the target item it is searching for, or $-1$ if the target item is not in the list.  But the code has some bugs.  See if you can find all of the bugs and get the function to work on any sorted list (a list with elements in increasing order like `[3, 5, 8, 10]`.) Hint: Test the function on some simple lists like `[3, 5, 8, 10]` and `[1, 2, 3]`. Be sure to try to find targets that are in the list and targets that are not. Try using pencil and paper to see what the function does.  

    ```python
    def binary_search(sorted_list, target):
        """A binary search function with some bugs."""
        left, right = 0, len(sorted_list)
        while left < right:
            mid = (left + right) / 2
            if sorted_list[mid] == target:
                return mid
            elif sorted_list[mid] < target:
                left = mid
            else:
                right = mid - 1
        return -1
    ```

<!--
Today we did several examples of **nested loops.**

1. <mark> Write a program to look for anagrams in a string. </mark>

1. Create a list of all 52 playing cards in the form *rank of suit*.  For example, your list should include the `"Jack of Hearts"` and the `"Two of Clubs"` as well as all the other valid combinations.

    ```python
    suits = ['Hearts', 'Diamonds', 'Clubs', 'Spades']
    ranks = ['Two', 'Three', 'Four', 'Five', 'Six', 'Seven',
    'Eight', 'Nine', 'Ten', 'Jack', 'Queen', 'King', 'Ace']
    ```

Consider the following registration data for 26 students at one school. 
```python
registration_data = [
    {'name': 'Alice Adams', 'classes': ['Engl 490', 'Span 330', 'Phys 260', 'Engl 450', 'Math 260']}, 
    {'name': 'Bob Brown', 'classes': ['Biol 450', 'Govt 330', 'Fren 301', 'Germ 101', 'Phys 450']}, 
    {'name': 'Charlie Clark', 'classes': ['Span 490', 'Span 201', 'Germ 260', 'Hist 301', 'Govt 301']}, 
    {'name': 'Daisy Davis', 'classes': ['Govt 201', 'Span 201', 'Hist 260', 'Math 201', 'Chem 101']}, 
    {'name': 'Edward Evans', 'classes': ['Biol 450', 'Fren 450', 'Econ 102', 'Fren 260', 'Fren 330']},
    {'name': 'Fiona Foster', 'classes': ['Hist 330', 'Hist 490', 'Chem 101', 'Germ 490', 'Econ 102']},
    {'name': 'George Green', 'classes': ['Span 330', 'Hist 260', 'Chem 301', 'Govt 490', 'Govt 102']},
    {'name': 'Hannah Hill', 'classes': ['Biol 490', 'Fren 301', 'Engl 260', 'Engl 301', 'Germ 450']},
    {'name': 'Isaac Ives', 'classes': ['Span 330', 'Econ 201', 'Fren 330', 'Biol 450', 'Math 260']},
    {'name': 'Jessica Johnson', 'classes': ['Engl 201', 'Econ 102', 'Span 101', 'Govt 330', 'Chem 490']},
    {'name': 'Kevin King', 'classes': ['Biol 330', 'Span 260', 'Biol 260', 'Germ 301', 'Math 102']},
    {'name': 'Lily Lewis', 'classes': ['Span 301', 'Biol 102', 'Math 330', 'Fren 450', 'Engl 101']},
    {'name': 'Michael Miller', 'classes': ['Biol 450', 'Fren 102', 'Fren 201', 'Phys 102', 'Math 102']},
    {'name': 'Nora Nelson', 'classes': ['Math 260', 'Fren 101', 'Biol 101', 'Engl 301', 'Germ 260']},
    {'name': 'Oliver Owens', 'classes': ['Econ 260', 'Fren 450', 'Biol 260', 'Engl 490', 'Germ 330']},
    {'name': 'Patricia Parker', 'classes': ['Phys 101', 'Fren 201', 'Hist 201', 'Germ 330', 'Germ 102']},
    {'name': 'Quinn Quinn', 'classes': ['Biol 301', 'Econ 260', 'Biol 101', 'Biol 201', 'Span 101']},
    {'name': 'Rachel Roberts', 'classes': ['Biol 450', 'Econ 301', 'Chem 330', 'Germ 260', 'Span 490']},
    {'name': 'Samuel Smith', 'classes': ['Hist 260', 'Econ 101', 'Germ 301', 'Govt 301', 'Math 450']},
    {'name': 'Tina Taylor', 'classes': ['Govt 450', 'Hist 101', 'Span 201', 'Fren 330', 'Hist 201']},
    {'name': 'Ulysses Underwood', 'classes': ['Engl 201', 'Phys 101', 'Engl 101', 'Econ 260', 'Chem 260']},
    {'name': 'Vanessa Vincent', 'classes': ['Econ 201', 'Span 101', 'Engl 201', 'Math 260', 'Phys 301']},
    {'name': 'William Wilson', 'classes': ['Math 490', 'Math 201', 'Biol 102', 'Germ 260', 'Germ 102']},
    {'name': 'Xavier Xander', 'classes': ['Germ 301', 'Govt 101', 'Govt 102', 'Chem 490', 'Hist 102']}, 
    {'name': 'Yolanda Young', 'classes': ['Hist 301', 'Chem 102', 'Govt 330', 'Chem 101', 'Econ 330']},
    {'name': 'Zachary Zimmerman', 'classes': ['Biol 330', 'Chem 330', 'Hist 201', 'Phys 490', 'Chem 260']}
]   
```


2. Create a set object with all of the courses these students have registered for. 

3. Create a dictionary object that counts how many students have signed up for each course.  

4. Which students signed up for Span 201? 

5. Which courses have the most students signed up?  
-->

- - - 

### Week 12 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Nov 9  | [TP14][TP14] | Introduction to classes
Wed, Nov 11 | [TP15][TP15] | Magic methods
Thu, Nov 12 | [TP15][TP15] | Static versus instance methods
Fri, Nov 13 | [TP15][TP15] | Calling magic methods

### Mon, Nov 9

Up to now, when we need a data type to represent complicated data, we've either used a list or a dictionary (or maybe a string, tuple, or set).  But sometimes it would be nice if we could create our own custom data types.  **Object-oriented programming** is a programming paradigm that allows users to create new data types that include both data and functions for working with that data.  Python uses **class objects** to implement object oriented programming.  

<!--Before we construct our first Python class, let's look at some data.  The files [sunrise.tsv](https://bclins.github.io/fall24/cs261/sunrise.tsv) and [sunset.tsv](https://bclins.github.io/fall24/cs261/sunset.tsv) contain tables stored in tab separated value format with the times of sunrise and sunset for every day of the year (2024) here at Hampden-Sydney (source: <https://gml.noaa.gov/grad/solcalc/>). Here is a link if you want to [preview the sunset data](https://bclins.github.io/fall24/cs261/sunset.html).-->

Here is data about the [time of sunset](https://bclins.github.io/fall24/cs261/sunset.html) every day in Hampden-Sydney (source: <https://gml.noaa.gov/grad/solcalc/>). If we want to write a program to work with sunset times, we could convert all of this data to integers (minutes).  That would work, but then we would also need to write some helper functions.  For example, we would need:

* A function to convert a string like `"1:30"` to an integer number of minutes. 

* A function to convert a number of minutes like 90 to a string like `"1:30"`. 

We might also want functions to find the difference and sum of two different times:

* We could create a function called `time_difference()` that would find the difference between two time strings like `"1:30"` and `"2:45"` and return `"1:15"`.  

* We could create a function called `add_times()` that would add times together.  

There are other functions we could probably think of too.  Since all of these functions are only for working with one special type of data, a better approach would be to create a Python class.  A **class** is a custom data type that you can define in Python.  Usually we use a capitalized word as the name of a class, and then define the class using code like the following:

```python
class Time:
    def __init__(self, hours, minutes):
        self.hours = hours
        self.minutes = minutes
```

This is a very basic class.  The special function called `__init__` inside the class is the **constructor function** which tells Python how to construct an **instance** of the `Time` class.  To call this special function, all we need to do is this:

```python
x = Time(5, 40)
```

Now the variable `x` is an instance of the `Time` class.  We also say that `x` is a `Time` **object**.  When we initialized this `Time` object, we passed two arguments, hours and minutes.  Then we told Python to set the values of `self.hours` and `self.minutes` to those two numbers.  Now the object `x` has two **attributes**, `.hours` and `.minutes`.  We can access the values of these attributes using dot-notation:

```python
print(x.hours)
print(x.minutes)
```

So far this class is very basic.  Let's add some functionality by adding a **method** to convert a `Time` object to minutes.  


```python
class Time:
    def __init__(self, hours, minutes):
        self.hours = hours
        self.minutes = minutes
    def to_minutes(self):
        return 60 * self.hours + self.minutes

```

Now when we initialize a `Time` object, it will have a `.to_minutes()` method that we can use to convert it to an integer.  Things to know about objects:

1. Objects are mutable.  Try changing the value of the hours or minutes of x. 

2. Classes are a way to create new types.  What happens when you try to find `type(x)`?  

3. Classes are a way to organize new data types and the functions that are commonly used on them.  

#### Practice

1. What happens when you try to print a `Time` object? Could you write a function called `print_time(time_object)` that would do a better job?  

2. Re-write the `print_time()` function as a method of the `Time` class. 

3. Add a method called `add_minutes` to the `Time` class.  It should work like this:

    ```python
    y = Time(12, 30)
    y.add_minutes(45)
    y.print_time() # Should print 1:15. 
    ```

4. Write a method called `add_time`.  It should allow you to add one `Time` object to another, returning a new `Time` object like so:

    ```python
    x = Time(5, 40)
    y = Time(1, 30)
    z = x.add_time(y)
    z.print_time() # Should print 7:10
    ```

#### Additional Practice 

1. Create a Python class called `Book`.  Each `Book` object should have a title, author, version, publisher, and year.  It should have a method called create reference that prints a reference string for the book.  For example, here is an example reference for a book:

    Downey, Allen. Think Python. Second Edition, Green Tree Press, 2015.



### Wed, Nov 11

We introduced **magic methods** in Python which are special methods with double underscore names that tell Python how to do common things you might want to do with objects like how to convert them to strings or add them together.  We looked at these example magic methods.

<center>
<table class="bordered">
<tr><th>Magic Method</th><th>Purpose</th></tr>
<tr><td>`__str__`</td><td>Tells Python how to convert the objects into strings.</td></tr>
<tr><td>`__add__`</td><td>Tells Python how to add objects with the `+` operator.</td></tr>
<tr><td>`__eq__`</td><td>Tells Python when objects are equal (for  the `==` operator).</td></tr>
<tr><td>`__lt__`</td><td>Tells Python how to decide if `object1 < object2`.</td></tr>
</table>
</center>


We wrote the `__str__` and `__add__` methods in class:

```python

class Time:
    def __init__(self, hours, minutes):
        self.hours = hours
        self.minutes = minutes

    def __str__(self):
        return f"{self.hours}:{self.minutes}"

    def __add__(self, other):
        hours = self.hours + other.hours + (self.minutes + other.minutes) // 60
        minutes = (self.minutes + other.minutes) % 60
        return Time(hours, minutes)

    def to_minutes(self):
        return 60 * self.hours + self.minutes
```

#### Practice 

1. Write a `__eq__` method for our `Time` class. 

2. Write a `__lt__` method for our `Time` class. Hint: Use the `to_minutes` method to help make the comparisons. 


#### Additional Practice 

1. Write a function called `time_difference(time1, time2)` that calculates the difference between two time objects and returns the result as a time object.  

2. Python has a magic method for subtraction called `__sub__` which defines how the minus operator `-` works.  Define this method for the objects in our `Time` class. Your method should work like this to create a new time object:

    ```python
    x = Time(2, 45)
    y = Time(1, 30)
    z = x - y
    print(z) # Should get 1:15
    ```


### Thu, Nov 12

We've been working on a `Time` class for Python.  Today we saved our code in a program called `time_module.py` (note that you can't use `time.py` because Python has a built in `time` library) and imported it into another program. 

#### Static Methods

It is possible to write methods that don't input the special `self` variable.  A method that doesn't input `self` is called a **static method**.  Static methods are very common in some languages, but seem to be less common in Python.  But sometimes it is helpful to avoid name collisions if a function that goes with a class is included as a static method instead of being a standalone function.  

```python
class Time:
    def __init__(self, hours, minutes):
        self.hours = hours
        self.minutes = minutes

    # This is an instance method:
    def to_minutes(self):
        return 60 * self.hours + self.minutes

    # This is a static method:
    def from_minutes(mins):
        return Time(mins // 60, mins % 60)

```

To call a static method like `from_minutes()`, you use the name of the class followed by the method name:

<center>
**Class_name**.<span style="color:red">**method_name**</span>(*any arguments*)
</center>

1. How would you call the static method `from_minutes()` above to convert 75 minutes to a Time object?  

2. Write a static method for the `Time` class called `from_string` that inputs a string like `"5:40"` and creates a new Time object. 


#### Instance Methods

Any method that has the special variable `self` as its first parameter is called an **instance method** and you should call these method with the following syntax:

<center>
<span style="color:blue">**object_name**</span>.<span style="color:red">**method_name**</span>(*any additional arguments*)
</center>

The object called <span style="color:blue">**object_name**</span> gets passed into the function called <span style="color:red">**method_name**</span> as `self`.  But this also works (and is equivalent):

<center>
**Class_name**.<span style="color:red">**method_name**</span>(<span style="color:blue">**object_name**</span>, *any additional arguments*)
</center>

Consider the following class called `Length` that constructs Length objects with two attributes: a value that is a number and units that are strings like `"inches"`, `"feet"`, `"yards"`, `"miles"`, `"meters"`, etc.  

```python
class Length:
    def __init__(self, value, units):
        self.value = value
        self.units = units
    def convert_to(self, new_units):
        conversion_factor = {("inches", "feet"): 1/12, ("feet", "inches"): 12}
        self.value *= conversion_factor[self.units, new_units]
        self.units = new_units
```


3. How would we call the `convert_to` method to convert `x = Length(9, "inches")` into feet?
        
    <details>

    a. `convert_to(x, "feet")`
    a. `"feet".convert_to(x)`
    a. **`x.convert_to("feet")`** <-- This is the best way to call the method.
    a. `Length.convert_to("feet")`
    a. **`Length.convert_to(x, "feet")`** <-- But this also works!

    </details>

4. What happens if you call `x.convert_to()`?  Why do you get an error message saying it is missing a positional argument?  Why does `x.convert_to(x, "feet")` say it takes 2 positional arguments but 3 were given?  

#### Pure vs. Impure Methods

Just like any other functions in Python, methods can be [pure](#:~:text=pure function) or [impure](#:~:text=impure function).  It is very common for instance methods to not return any value, but instead mutate the object in place. 

3. Which of the following four categories describes the method `convert_to` from the Length class?  

<center>
<table class="bordered">
<tr><th>&nbsp;</th><th>Mutate in place</th><th>Return new object</th></tr>
<tr><th>Instance method</th><td>?</td><td>?</td></tr>
<tr><th>Static method</th><td>?</td><td>?</td></tr>
</table>
</center>

#### Additional Practice

1. Modify the `Length` class to allow lengths in yards and miles in addition to feet and inches.

1. Try rewriting the `convert_to` method for the `Length` class so that it is a pure instance method, that is, it returns a new `Length` object. Then try re-writing it to be a static method that is pure and then a static method that modifies a Length object in place. Test each version to make sure they all work.  

<!--2. How could we read the tab-separated values in this table: [sunset data](https://bclins.github.io/fall24/cs261/sunset.html) and converting each sunset to a time object?  -->

### Fri, Nov 13 

Today we did a workshop.

* **Workshop:** [Classes and methods](ClassMethods.pdf)

<!--

We started today by reviewing how to call methods.  Suppose that we use our Length class from yesterday and define a length object as follows:
 
```python
x = Length(9, "inches")
```


We talked about the error messages you get, and how you need to understand that the object that owns the instance method is what gets passed as the `self` variable.  

Then we talked about how magic methods often break the pattern for calling methods.  For example, to call the `__init__` method you could try:

<center>
**Class_name**.__init__(<span style="color:blue">**object_name**</span>, *other arguments*)
</center>

but that typically won't work since the object you are trying to construction doesn't exist yet so it doesn't make sense to try to use 
<span style="color:blue">**object_name**</span> yet.  Instead, you call the `__init__` method using a special expression:

<center>
<span style="color:blue">**object_name**</span> = **Class_name**(*other arguments*)
</center>

We talked about how other magic methods like `__str__` and `__add__` also have special ways to call them.  For example you can call the `__str__` method using the special builtin `str()` function and you call the `__add__` method using the `+` operator.  The object on the left side of `+` gets passed to `__add__(self, other)` as `self` and the object on the right side becomes `other`.  

<!--
Another common issue with Python classes is that Python will let you do thing like this:

```python 
class Example
    test = 5
    this = "hello"
```

The variables `test` and `this` belong to the class Length.  They are sometimes called **static variables** to distinguish them from **instance variables** that belong to objects.  

2. Try the following commands with the Example class above.  What happens?  

```python
x = Example
print(x.test)
print(Example.this)
x.test = 4
print(x.test)
```

-->

- - - 

### Week 13 Notes



Day  | Section  | Topic
:-----:|:---:|:-----------------------
Mon, Nov 16 | [TP16][TP16] | Type conversion and casting
Wed, Nov 18 |  | Sequence and iterator types
Thu, Nov 19 |  | Review
Fri, Nov 20 |  | **Midterm 2**


### Mon, Nov 16

We started with this warm-up problem.

1. Consider the Fraction class below.  Define functions to add and multiply fractions. Also define a `__str__` method. Recall that to add two fractions, they need a common denominator:
$$\frac{a}{b} + \frac{c}{d} = \frac{ad}{bd} + \frac{bc}{bd} = \frac{ad + bc}{bd}.$$

    ```python
    import math 

    class Fraction:
        def __init__(self, num, denom):
            """Creates a fraction with given numerator and denominator."""
            self.n = num
            self.d = denom
            # check if the fractions are reduced
            gcd = math.gcd(num, denom)
            if gcd != 1:
                self.n //= gcd
                self.d //= gcd

        # Add your own code to define these functions
        def __str__(self):

        def __add__(self, other):

        def __mul__(self, other):

    ```

This class has some limitations.

* You can only add two Fraction objects, not fractions plus integers or fractions plus floats.

* It would be nice if we could input Fractions other ways: (i) integers are fractions (with denominators equal to 1), (ii) what about strings like "4/5"?  

* What about multiplying by integers or floats?

* What if you want to convert a Fraction class object to a float? 

#### Casting 

Converting an object of one type to another type is called **casting**.  In Python, we typically cast objects to a new type by using the constructor function for that type.   
 
2. Each of the standard types has a constructor function (e.g., `int` for integers, `str` for strings, `float` for floating point numbers, `list` for lists, etc.).  When you construct a new class, you can define how each of these functions works with your class by using the corresponding magic method. Define a `__float__` method for the Fraction type that will convert a Fraction object to a float. 


In class, we wrote the following code to extend the `__add__` method to allow adding integers and floats to fractions. 

```python
    def __add__(self, other):
        if isinstance(other, Fraction):
            return Fraction(self.n * other.d + self.d + other.n, self.d * other.d)
        elif isinstance(other, int):
            return Fraction(self.n + self.d * other, self.d)
        elif isinstance(other, float):
            return self.n / self.d + other
```


3. Modify the `__mul__` method for the Fraction class to allow multiplication by integers and floats. 

#### Default Parameter Values

You can let functions work with variable numbers of arguments by using [default parameter values](https://docs.python.org/3/tutorial/controlflow.html#default-argument-values). For example, if you could assume that the denominator is 1, then when the user tries to cast an int to a Fraction by entering `Fraction(4)`, it will work. We implemented this by modifying the constructor function:

```python
class Fraction:
    def __init__(self, num, denom = 1):
        """Creates a fraction with given numerator and denominator."""
        self.n = num
        self.d = denom
        # check if the fractions are reduced
        gcd = math.gcd(num, denom)
        if gcd != 1:
            self.n //= gcd
            self.d //= gcd
```


#### Additional Practice 

1. Add functionality to the Fraction constructor function to allow casting from a string (such as `"4/5"`) to Fraction.  

2. If your Fraction class allows you to add `Fraction(1, 2) + 1`, then try to compute `1 + Fraction(1, 2)`.  What error do you get? 

3. In order to fix the error, you need to define reverse addition using the `__radd__` method which will tell python how to handle `other + self` situations.  You can do this by just adding a single line of code into the body of the class:

    ```python
    __radd__ = __add__
    ```

    This tells python that `other + self` is the same as `self + other`. Make sure you put this line inside the class definition, but not as part of any other method definition. Try this and make sure you can get it to work by testing some examples like `1 + Fraction(1, 2)`. 


### Wed, Nov 18

Today we talked about the cheat sheet and study guide for midterm 2.

* **Example**: [Python cheat sheet](CheatSheet.pdf) 
* **Example**: [Midterm 2 study guide](CheatSheet.pdf#page=2)

There will be a copy of the cheat sheet included with the midterm.  

<!--We also talked about [sequence types](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range) and [iterator types](https://docs.python.org/3/library/stdtypes.html#iterator-types).  -->

<!--A [sequence type](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range) are types like lists, tuples, and ranges that implement a common set of features including the `len` function, subscripting with indices, slicing, using the `+` operator for concatenation, and methods like `.find()` and `.count()`.   It is possible to add these features to a custom class by using magic methods like `__len__()`, `__getitem__()`, and so on. 

Here is a table of features implemented by (most) sequence types:  


<center>
<table class="bordered">
<tr><th>Operators</th><th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Functions&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th><th>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Methods&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</th></tr>
<tr><td>`x in s` or `x not in s` </td><td>`len(s)`</td><td>`s.find(x)`</td></tr>
<tr><td>`s + t`</td><td>`max(s)`</td><td>`s.count(x)`</td></tr>
<tr><td>`s * n` or `n * s`</td><td>`min(s)`</td><td></td></tr>
<tr><td>`s[i]` or `s[i:j]` or `s[i:j:k]`</td><td></td><td></td></tr>
</table>
</center>

Every sequence type is also an [iterator types](https://docs.python.org/3/library/stdtypes.html#iterator-types). But not all iterator types are sequences.  For example, sets and dictionaries are iterators but not sequences. There are lots of other iterator types that don't implement all of the features of sequence types. For example, we you have a dictionary `d`, both `d.values()` and `d.items()` are iterator types.

1. Create a dictionary `d` and then print the types of `d.values()` and `d.items()`.  

Iterator types don't have many common features, but most implement the following: 

<center>
<table class="bordered">
<tr><th>Operators</th><th>Functions</th></tr>
<tr><td>`x in s`</td><td>`enumerate(s)`</td></tr>
<tr><td>`x not in s`</td><td>`sorted(s)`</td></tr>
</table>
</center>

Iterator types implement two magic methods `__iter()__` and `__next()__` that let you loop through any iterator type using a for-in loop.  Iterators also let you use the `enumerate(iterator)` function to loop pairs of indices and values in an iterator. 

In addition to common features shared by many classes, most classes in Python also have special methods that are only available for that class.  Here is a list of methods you should know:  

<center>
<table class="bordered">
<tr><th>List</th><th>Strings</th><th>Dictionaries</th><th>Sets</th><th>File Objects</th></tr>
<tr><td>`a.append(item)`</td><td>`s.join(str_list)`</td><td>`d.items()`</td><td>`a.add(elem)`</td><td>`f.read()`</td></tr>
<tr><td>`a.sort()`</td><td>`s.split()`</td><td>`d.values()`</td><td></td><td>`f.write()`</td></tr>
<tr><td></td><td>`s.strip()`</td><td>`d.keys()`</td><td></td><td></td></tr>
</table>
</center>

Another special thing to know about file objects is that we usually open them using the `with` keyword so that we don't have to remember to close them.  
-->

We finished with some additional practice problems about classes and objects. We started by reviewing [Exercise 6 from the Classes & Methods workshop](https://bclins.github.io/fall26/coms261/ClassMethods.pdf#page=2).

#### Practice

1. Add a method to the Playlist class called `by_artist(self, artist)`.  It should return a new playlist object containing all songs from the original playlist by a given artist. 

2. Look at the Family and Person classes from the [Exercise 6 in the midterm 2 review problems](https://bclins.github.io/fall26/coms261/midterm2review.pdf#page=3).  Add a new method called `add_member(self, name, age)` to the Family class.  It should add a new family member to any Family object. 

3. Write a list comprehension that creates a list of the names of every member in a Family. 

<!--
We finished with these practice problems.  

2. Each line of the file [movies.txt](movies.txt) starts with the name of a person, and then a list of their favorite movies (separated by commas).  Save the file and then load its contents into Python.  Then convert the data in to a dictionary with each person's name as a key and a list with movie preferences as the values. You can start with this code:

    ```python
    with open("movies.txt") as file:
        data_list = [line.strip().split(",") for line in file.readlines()]
    ```

3. How could you combine all of the movie preferences to get a list of the favorite movies with no repeats?  

-->

### Thu, Nov 19

Today we went over the [midterm 2 review problems](midterm2review.pdf). We also talked about some of the [review problems from two years ago](https://bclins.github.io/fall24/cs261/practicemidterm2.pdf). 


<!-- NOTE TO SELF: Come up with better examples for tracing next time! -->

- - - 

### Week 14 Notes



Day  | Section  | Topic
:---:|:---:|:---------
Mon, Nov 23 | [TP17][TP17] | Inheritance
Wed, Nov 25 |  | Thanksgiving break, no class
Thu, Nov 26 |  | Thanksgiving break, no class
Fri, Nov 27 |  | Thanksgiving break, no class

### Mon, Nov 23

Today we talked about the practical exams that we'll be doing after the break.  I'll work out a (semi-random) schedule for the practical exams, but basically everyone will have a 15 minute time slot on one class time between Wednesday, Dec 2 and Monday, Dec 7.  During that time slot, you'll have to show me how to solve as many small coding exercises as you can.  I'll give you a grade based on how many exercises you can solve, how challenging the exercises are, and how much help you need to solve them.  

**Example:** [Practical exam questions](PracticalExam.pdf)


#### Inheritance

A **subclass** is a specialized version of another class (called the **superclass**). Here is an example: 

```python
class Counter(dict):
    def __init__(self, iterator):
        for item in iterator:
            if item in self:
                self[item] += 1
            else:
                self[item] = 1

x = Counter([1,1,1,2,2,2,2,3,3,3])
y = Counter("banana")
print(x)
print(y)
print(type(x))
print(x.values())
```

Notice that we are redefining how the class initialization function works here.  Instead of working the same way as the `dict` function, now it returns the counts for a single iterable.  But aside from that, `Counter` objects will **inherit** the same methods as a dictionary object.

#### Practice

1. Create a class called `Rectangle` that has two attributes: `length` and `width`.  Create two methods called `perimeter` and `area`.  Then define a subclass called `Square` that has its own initialization function.  Test it to make sure that the area and perimeter functions still work. 

<!--
You should cover the **Liskov substitution principle**.  You should always make sure that the subclass is usable everywhere that the superclass can be used.  Give an example where you break this rule by overriding a method.  Then describe the correct way to override a method so that the inputs are allowed to be supertypes of the old inputs and the outputs must be subtypes of the old output.  Maybe use scale and translate methods for squares & rectangles?  
-->

<!--
See this comment <https://stackoverflow.com/questions/18405618/extending-built-in-python-dict-class> to understand the `super(Counter, self).__init__()` line.


<!--
Today we introduced **inheritance**.  We started by drawing some shapes using the **Tkinter** module.  

```python
from tkinter import *

root = Tk()
canvas = Canvas(root, bg = "white", height = 400, width = 600)
left, top, right, bottom = 50, 100, 200, 150
canvas.create_rectangle(left, top, right, bottom, fill = "red")
canvas.pack()
root.mainloop()
```

Notice that `bg`, `height`, `width` and `fill` are special **keyword arguments** that must include the keyword when you call the function. An advantage of keyword arguments is that you can put them in any order (as long as they come after the non-keyword arguments).   

1. Now create a class called `Rectangle` which has attributes `left`, `top`, `width`, `height`, and `color`.  It should also have a method `.show(canvas)` that inputs a Canvas object and adds a rectangle widget to that object.  

After we created the `Rectangle` class, we talked about how to create a subclass of rectangles called `Squares`.  To create a `Square`, you don't need both the height and width.  Python lets you create a **subclass** using the following syntax.   

```python
class Square(Rectangle):
    __init__(self, left, top, width, color): 
        self.left = left
        self.top = top
        self.width, self.height = width, width
        self.color = color
```

Any method or attribute of a subclass that you don't redefine is **inherited** from the **superclass**.  In this case, the `Square` subclass inherits the `show` method from the `Rectangle` superclass.  

Here was out final code for the day:

```python
from tkinter import *

def main():
    root = Tk()
    canvas = Canvas(root, bg = 'white', height=400, width=600)
    left, top, right, bottom = 100, 50, 500, 150
    canvas.create_rectangle(left, top, right, bottom, fill = 'red')
    my_rectangle = Rectangle(50, 200, 100, 50, 'blue')
    my_square = Square(200, 200, 50, 'green')
    my_rectangle.show(canvas)
    my_square.show(canvas)
    canvas.pack()
    root.mainloop()

class Rectangle:
    def __init__(self, left, top, width, height, color):
        self.left = left
        self.top = top
        self.width = width
        self.height = height
        self.color = color
    def show(self, canvas):
        """Add the rectangle to a Tk Canvas object"""
        canvas.create_rectangle(self.left, self.top, self.left + self.width,
                                self.top + self.height, fill=self.color)
         
class Square(Rectangle):
    def __init__(self, top, left, width, color):
        self.top = top
        self.left = left
        self.width = width
        self.height = width
        self.color = color

if __name__ == "__main__":
    main()
```
-->

- - - 

### Week 15 Notes



Day  | Section  | Topic
:---:|:---:|:---------
Mon, Nov 30 |  | Inheritance
Wed, Dec 2  |  | Practical exams
Thu, Dec 3  |  | Practical exams
Fri, Dec 4  |  | Practical exams
Mon, Dec 7  |  | Review


### Mon, Nov 30

Today we discussed the [schedule for the practical exams](PracticalExamSchedule.html).  We also talked about the final exam which will be on Saturday, Dec 12 from 2:00 - 5:00pm.  Here are some [final exam review problems](https://bclins.github.io/fall24/cs261/practicefinal.pdf).

#### Practice

Last time we talked about about making a Counter class that inherits properties of a dictionary. Python has a module called `collections` that contains a `Counter` class.  Import that class and use it to answer the following question about the registration data below.

1. Write a loop through the registration data that creates a Counter object for each student's classes. 

2. Add an accumulator variable `total_counts` that will keep track of how many students are signed up for each class. To create an empty Counter use the command `Counter()`. 

```python
registration_data = [
    {'name': 'Alice Adams', 'classes': ['Engl 490', 'Span 330', 'Phys 260', 'Engl 450', 'Math 260']}, 
    {'name': 'Bob Brown', 'classes': ['Biol 450', 'Govt 330', 'Fren 301', 'Germ 101', 'Phys 450']}, 
    {'name': 'Charlie Clark', 'classes': ['Span 490', 'Span 201', 'Germ 260', 'Hist 301', 'Govt 301']}, 
    {'name': 'Daisy Davis', 'classes': ['Govt 201', 'Span 201', 'Hist 260', 'Math 201', 'Chem 101']}, 
    {'name': 'Edward Evans', 'classes': ['Biol 450', 'Fren 450', 'Econ 102', 'Fren 260', 'Fren 330']},
    {'name': 'Fiona Foster', 'classes': ['Hist 330', 'Hist 490', 'Chem 101', 'Germ 490', 'Econ 102']},
    {'name': 'George Green', 'classes': ['Span 330', 'Hist 260', 'Chem 301', 'Govt 490', 'Govt 102']},
    {'name': 'Hannah Hill', 'classes': ['Biol 490', 'Fren 301', 'Engl 260', 'Engl 301', 'Germ 450']},
    {'name': 'Isaac Ives', 'classes': ['Span 330', 'Econ 201', 'Fren 330', 'Biol 450', 'Math 260']},
    {'name': 'Jessica Johnson', 'classes': ['Engl 201', 'Econ 102', 'Span 101', 'Govt 330', 'Chem 490']},
    {'name': 'Kevin King', 'classes': ['Biol 330', 'Span 260', 'Biol 260', 'Germ 301', 'Math 102']},
    {'name': 'Lily Lewis', 'classes': ['Span 301', 'Biol 102', 'Math 330', 'Fren 450', 'Engl 101']},
    {'name': 'Michael Miller', 'classes': ['Biol 450', 'Fren 102', 'Fren 201', 'Phys 102', 'Math 102']},
    {'name': 'Nora Nelson', 'classes': ['Math 260', 'Fren 101', 'Biol 101', 'Engl 301', 'Germ 260']},
    {'name': 'Oliver Owens', 'classes': ['Econ 260', 'Fren 450', 'Biol 260', 'Engl 490', 'Germ 330']},
    {'name': 'Patricia Parker', 'classes': ['Phys 101', 'Fren 201', 'Hist 201', 'Germ 330', 'Germ 102']},
    {'name': 'Quinn Quinn', 'classes': ['Biol 301', 'Econ 260', 'Biol 101', 'Biol 201', 'Span 101']},
    {'name': 'Rachel Roberts', 'classes': ['Biol 450', 'Econ 301', 'Chem 330', 'Germ 260', 'Span 490']},
    {'name': 'Samuel Smith', 'classes': ['Hist 260', 'Econ 101', 'Germ 301', 'Govt 301', 'Math 450']},
    {'name': 'Tina Taylor', 'classes': ['Govt 450', 'Hist 101', 'Span 201', 'Fren 330', 'Hist 201']},
    {'name': 'Ulysses Underwood', 'classes': ['Engl 201', 'Phys 101', 'Engl 101', 'Econ 260', 'Chem 260']},
    {'name': 'Vanessa Vincent', 'classes': ['Econ 201', 'Span 101', 'Engl 201', 'Math 260', 'Phys 301']},
    {'name': 'William Wilson', 'classes': ['Math 490', 'Math 201', 'Biol 102', 'Germ 260', 'Germ 102']},
    {'name': 'Xavier Xander', 'classes': ['Germ 301', 'Govt 101', 'Govt 102', 'Chem 490', 'Hist 102']}, 
    {'name': 'Yolanda Young', 'classes': ['Hist 301', 'Chem 102', 'Govt 330', 'Chem 101', 'Econ 330']},
    {'name': 'Zachary Zimmerman', 'classes': ['Biol 330', 'Chem 330', 'Hist 201', 'Phys 490', 'Chem 260']}
]   
```

### Wed, Dec 2 - Mon, Dec 7 (Practical Exams)

We spent the last four days of class doing practical exams. One of the problems has a data set that goes along with it, so I'm putting that data here:

```python
data = [("Jan 1", 48), ("Jan 2", 48), ("Jan 3", 48), ("Jan 4", 48), ("Jan 5", 48), ("Jan 6", 48), ("Jan 7", 48), ("Jan 8", 47), ("Jan 9", 47), ("Jan 10", 47), ("Jan 11", 47), ("Jan 12", 47), ("Jan 13", 47), ("Jan 14", 47), ("Jan 15", 47), ("Jan 16", 47), ("Jan 17", 47), ("Jan 18", 47), ("Jan 19", 47), ("Jan 20", 47), ("Jan 21", 47), ("Jan 22", 48), ("Jan 23", 48), ("Jan 24", 48), ("Jan 25", 48), ("Jan 26", 48), ("Jan 27", 48), ("Jan 28", 48), ("Jan 29", 48), ("Jan 30", 48), ("Jan 31", 48), ("Feb 1", 49), ("Feb 2", 49), ("Feb 3", 49), ("Feb 4", 49), ("Feb 5", 49), ("Feb 6", 49), ("Feb 7", 50), ("Feb 8", 50), ("Feb 9", 50), ("Feb 10", 50), ("Feb 11", 50), ("Feb 12", 50), ("Feb 13", 51), ("Feb 14", 51), ("Feb 15", 51), ("Feb 16", 51), ("Feb 17", 52), ("Feb 18", 52), ("Feb 19", 52), ("Feb 20", 52), ("Feb 21", 52), ("Feb 22", 53), ("Feb 23", 53), ("Feb 24", 53), ("Feb 25", 53), ("Feb 26", 54), ("Feb 27", 54), ("Feb 28", 54), ("Mar 1", 54), ("Mar 2", 55), ("Mar 3", 55), ("Mar 4", 55), ("Mar 5", 56), ("Mar 6", 56), ("Mar 7", 56), ("Mar 8", 56), ("Mar 9", 57), ("Mar 10", 57), ("Mar 11", 57), ("Mar 12", 58), ("Mar 13", 58), ("Mar 14", 58), ("Mar 15", 58), ("Mar 16", 59), ("Mar 17", 59), ("Mar 18", 59), ("Mar 19", 60), ("Mar 20", 60), ("Mar 21", 60), ("Mar 22", 61), ("Mar 23", 61), ("Mar 24", 61), ("Mar 25", 62), ("Mar 26", 62), ("Mar 27", 63), ("Mar 28", 63), ("Mar 29", 63), ("Mar 30", 64), ("Mar 31", 64), ("Apr 1", 64), ("Apr 2", 65), ("Apr 3", 65), ("Apr 4", 66), ("Apr 5", 66), ("Apr 6", 66), ("Apr 7", 67), ("Apr 8", 67), ("Apr 9", 67), ("Apr 10", 68), ("Apr 11", 68), ("Apr 12", 68), ("Apr 13", 69), ("Apr 14", 69), ("Apr 15", 69), ("Apr 16", 70), ("Apr 17", 70), ("Apr 18", 70), ("Apr 19", 71), ("Apr 20", 71), ("Apr 21", 71), ("Apr 22", 72), ("Apr 23", 72), ("Apr 24", 72), ("Apr 25", 72), ("Apr 26", 73), ("Apr 27", 73), ("Apr 28", 73), ("Apr 29", 73), ("Apr 30", 73), ("May 1", 74), ("May 2", 74), ("May 3", 74), ("May 4", 74), ("May 5", 74), ("May 6", 75), ("May 7", 75), ("May 8", 75), ("May 9", 75), ("May 10", 75), ("May 11", 75), ("May 12", 76), ("May 13", 76), ("May 14", 76), ("May 15", 76), ("May 16", 76), ("May 17", 77), ("May 18", 77), ("May 19", 77), ("May 20", 77), ("May 21", 77), ("May 22", 77), ("May 23", 78), ("May 24", 78), ("May 25", 78), ("May 26", 78), ("May 27", 79), ("May 28", 79), ("May 29", 79), ("May 30", 79), ("May 31", 80), ("Jun 1", 80), ("Jun 2", 80), ("Jun 3", 81), ("Jun 4", 81), ("Jun 5", 81), ("Jun 6", 81), ("Jun 7", 82), ("Jun 8", 82), ("Jun 9", 82), ("Jun 10", 83), ("Jun 11", 83), ("Jun 12", 83), ("Jun 13", 84), ("Jun 14", 84), ("Jun 15", 84), ("Jun 16", 84), ("Jun 17", 85), ("Jun 18", 85), ("Jun 19", 85), ("Jun 20", 86), ("Jun 21", 86), ("Jun 22", 86), ("Jun 23", 86), ("Jun 24", 87), ("Jun 25", 87), ("Jun 26", 87), ("Jun 27", 87), ("Jun 28", 87), ("Jun 29", 88), ("Jun 30", 88), ("Jul 1", 88), ("Jul 2", 88), ("Jul 3", 88), ("Jul 4", 88), ("Jul 5", 88), ("Jul 6", 89), ("Jul 7", 89), ("Jul 8", 89), ("Jul 9", 89), ("Jul 10", 89), ("Jul 11", 89), ("Jul 12", 89), ("Jul 13", 89), ("Jul 14", 89), ("Jul 15", 89), ("Jul 16", 89), ("Jul 17", 89), ("Jul 18", 89), ("Jul 19", 89), ("Jul 20", 89), ("Jul 21", 89), ("Jul 22", 89), ("Jul 23", 89), ("Jul 24", 89), ("Jul 25", 88), ("Jul 26", 88), ("Jul 27", 88), ("Jul 28", 88), ("Jul 29", 88), ("Jul 30", 88), ("Jul 31", 88), ("Aug 1", 88), ("Aug 2", 88), ("Aug 3", 88), ("Aug 4", 88), ("Aug 5", 88), ("Aug 6", 88), ("Aug 7", 88), ("Aug 8", 87), ("Aug 9", 87), ("Aug 10", 87), ("Aug 11", 87), ("Aug 12", 87), ("Aug 13", 87), ("Aug 14", 87), ("Aug 15", 87), ("Aug 16", 87), ("Aug 17", 87), ("Aug 18", 87), ("Aug 19", 87), ("Aug 20", 86), ("Aug 21", 86), ("Aug 22", 86), ("Aug 23", 86), ("Aug 24", 86), ("Aug 25", 86), ("Aug 26", 86), ("Aug 27", 85), ("Aug 28", 85), ("Aug 29", 85), ("Aug 30", 85), ("Aug 31", 85), ("Sep 1", 84), ("Sep 2", 84), ("Sep 3", 84), ("Sep 4", 84), ("Sep 5", 84), ("Sep 6", 83), ("Sep 7", 83), ("Sep 8", 83), ("Sep 9", 83), ("Sep 10", 82), ("Sep 11", 82), ("Sep 12", 82), ("Sep 13", 81), ("Sep 14", 81), ("Sep 15", 81), ("Sep 16", 80), ("Sep 17", 80), ("Sep 18", 80), ("Sep 19", 79), ("Sep 20", 79), ("Sep 21", 79), ("Sep 22", 79), ("Sep 23", 78), ("Sep 24", 78), ("Sep 25", 78), ("Sep 26", 77), ("Sep 27", 77), ("Sep 28", 76), ("Sep 29", 76), ("Sep 30", 76), ("Oct 1", 76), ("Oct 2", 75), ("Oct 3", 75), ("Oct 4", 75), ("Oct 5", 74), ("Oct 6", 74), ("Oct 7", 74), ("Oct 8", 73), ("Oct 9", 73), ("Oct 10", 73), ("Oct 11", 72), ("Oct 12", 72), ("Oct 13", 72), ("Oct 14", 71), ("Oct 15", 71), ("Oct 16", 71), ("Oct 17", 70), ("Oct 18", 70), ("Oct 19", 70), ("Oct 20", 70), ("Oct 21", 69), ("Oct 22", 69), ("Oct 23", 69), ("Oct 24", 68), ("Oct 25", 68), ("Oct 26", 68), ("Oct 27", 67), ("Oct 28", 67), ("Oct 29", 67), ("Oct 30", 66), ("Oct 31", 66), ("Nov 1", 66), ("Nov 2", 65), ("Nov 3", 65), ("Nov 4", 65), ("Nov 5", 64), ("Nov 6", 64), ("Nov 7", 64), ("Nov 8", 63), ("Nov 9", 63), ("Nov 10", 62), ("Nov 11", 62), ("Nov 12", 62), ("Nov 13", 61), ("Nov 14", 61), ("Nov 15", 61), ("Nov 16", 60), ("Nov 17", 60), ("Nov 18", 60), ("Nov 19", 59), ("Nov 20", 59), ("Nov 21", 58), ("Nov 22", 58), ("Nov 23", 58), ("Nov 24", 57), ("Nov 25", 57), ("Nov 26", 57), ("Nov 27", 56), ("Nov 28", 56), ("Nov 29", 56), ("Nov 30", 55), ("Dec 1", 55), ("Dec 2", 55), ("Dec 3", 54), ("Dec 4", 54), ("Dec 5", 54), ("Dec 6", 53), ("Dec 7", 53), ("Dec 8", 53), ("Dec 9", 53), ("Dec 10", 52), ("Dec 11", 52), ("Dec 12", 52), ("Dec 13", 51), ("Dec 14", 51), ("Dec 15", 51), ("Dec 16", 51), ("Dec 17", 51), ("Dec 18", 50), ("Dec 19", 50), ("Dec 20", 50), ("Dec 21", 50), ("Dec 22", 50), ("Dec 23", 49), ("Dec 24", 49), ("Dec 25", 49), ("Dec 26", 49), ("Dec 27", 49), ("Dec 28", 49), ("Dec 29", 48), ("Dec 30", 48), ("Dec 31", 48)]
```

<!--
#### Important Python Modules

Python has lots of important modules.  Here is a list of some popular examples. 

Topic | Modules
:---|:---
AI, machine learning | PyTorch
Data science, statistics | pandas
Games | PyGame
Graphical user interfaces | tkinter
Graphing & data visualization | matplotlib
Numerical computing | numpy, scipy

Python libraries are often combined and they make a lot of things much easier, but each one has its own rules and learning curve.  

```python
import pandas as pd
import matplotlib.pyplot as plt

data = pd.read_csv("https://bclins.github.io/fall24/cs261/average_temps.txt", sep = ";", header = None)
plt.plot(data[1])
plt.show()
```

<!--
```python
def median(nums):
    while len(nums) < 2:
        nums.pop(0) # This removes the first item from a list
        nums.pop()  # This removes the last item from a list
    if len(nums) == 2:
        return sum(nums) / 2
    else: 
        return nums[0]

a = [2, 4, 6, 8, 10, 12]
print(median(a))
```

1. What is the value of the list `nums` each time the while-loop condition is checked?

2. What does this program print when it is run?

3. Describe two bad things about the way this median function is implemented.  
-->




<!--


### Mon, Dec 2

Last time we defined classes to represent rectangles and squares.  

1. Add a method called `.translate(dx, dy)` that shifts the coordinates of a rectangle or square horizontally by `dx` and vertically by `dy`.  Where should you put the method?  

There is nothing stopping us from defining a translate method differently for squares than for rectangles.  For example, we could have the square's version take a tuple containing a coordinate pair.  Although Python would allow this, it is a bad idea because functions/methods that work for a superclass should still work for a subclass too. Subclasses can have additional features, but they shouldn't lose old features and they should behave the way you expect members of the superclass to behave.  

<!--
Consider the following classes:

```python
class Deck:
    def __init__(self):
        self.card_list = []
        for suit in "CDHS":
            for rank in ["2","3","4","5","6","7","8","9","10","J","Q","K","A"]:
                self.card_list.append(suit+rank)    
    def shuffle(self):
        random.shuffle(self.card_list)
    def pop_card(self):
        return self.card_list.pop()
    def replace_card(self, card):
        self.card_list.append(card)

class Hand(Deck):
    def __init__(self, cards):
        self.card_list = cards
```
-->

<!--
* You should cover the **Liskov substitution principle**.  You should always make sure that the subclass is usable everywhere that the superclass can be used.  Give an example where you break this rule by overriding a method.  Then describe the correct way to override a method so that the inputs are allowed to be supertypes of the old inputs and the outputs must be subtypes of the old output.  Maybe use scale and translate methods for squares & rectangles?  

One thing that you can do is create subclasses of standard classes, like dict:

```python
class Counter(dict):
    def __init__(self, iterator):
        super(Counter, self).__init__()
        for item in iterator:
            if item in self:
                self[item] += 1
            else:
                self[item] = 1

x = Counter([1,1,1,2,2,2,2,3,3,3])
print(x)
print(type(x))
for key, val in x.items():
    print(key, val) 
```


<!--
See this comment <https://stackoverflow.com/questions/18405618/extending-built-in-python-dict-class> to understand the `super(Counter, self).__init__()` line.

### Wed, Dec 4

Today as an in-class activity we started creating a checker board class using Tkinter.  

<center>
<img src="checkers.png" width=401></img>
</center>

Some tips to keep in mind:

1. It might help to have a global constant `SQUARE_SIZE`.  

2. If you add the row and column number, the light squares are even and the dark squares are odd. 

3. When you initialize the `Board` class, you should draw the squares on the board using 

    ```python
    canvas.create_rectangle(left, top, right, bottom, fill = color)
    ```

    It might help to have two different colors `LIGHT_SQUARE` and `DARK_SQUARE` stored as constants. 

4. The `Board` class should also have checkers.  

5. Each checker should be a `Checker` object with a position (column and row) and a color.  You should also pass the canvas object as a parameter so you can draw the checker when you initialize it.  Use the function    

    ```python
    canvas.create_oval(left, top, right, bottom, fill = color)
    ```

    It might help to have constants `DARK_CHECKER`, `LIGHT_CHECKER`, and `CHECKER_RADIUS`. 

### Thu, Dec 5

Today we talked about some ways to develop the checker board that we started yesterday.  Then at the end of class, I showed briefly how to add interactivity to the program. 

To add the ability to move checkers, you can add these lines to the `__init__` method for the checkers:

```python
    """To make the checkers interactive, you'll need to store the return value of 
    canvas.create_oval() as an attribute so you can change it when the user drags 
    the checkers. You'll also need to keep the canvas as an attribute as well.
    """
    self.canvas = canvas
    self.oval = canvas.create_oval(x - r, y - r, x + r, y + r, fill=color)

    #  Attributes to keep track of how far the checker has moved
    self.offset_x = 0
    self.offset_y = 0

    # Bind mouse events to the checker object
    canvas.tag_bind(self.oval, "<ButtonPress-1>", self.on_click)
    canvas.tag_bind(self.oval, "<B1-Motion>", self.on_drag)
    canvas.tag_bind(self.oval, "<ButtonRelease-1>", self.on_release)
```

Then you also need to add three methods to the `Checker` class:

```python
    def on_click(self, event):
        # Save the offset of the mouse click relative to the checker's top-left corner
        self.offset_x = event.x - self.canvas.coords(self.oval)[0]
        self.offset_y = event.y - self.canvas.coords(self.oval)[1]

    def on_drag(self, event):
        # Update the checker's position as the mouse moves
        x1, y1, x2, y2 = self.canvas.coords(self.oval)
        width = x2 - x1
        new_x1 = event.x - self.offset_x
        new_y1 = event.y - self.offset_y
        self.canvas.coords(self.oval, new_x1, new_y1, new_x1 + width, new_y1 + width)
 
    def on_release(self, event):
        # Snap checkers into center of nearest square when you release the mouse button
        x1, y1, x2, y2 = self.canvas.coords(self.oval)
        r = (x2 - x1) // 2
        # Need to calculate the center of the nearest square to our checker
        x = ((x1 + x2) // (2 * SQUARE_SIZE) + 0.5) * SQUARE_SIZE
        y = ((y1 + y2) // (2 * SQUARE_SIZE) + 0.5) * SQUARE_SIZE
        self.canvas.coords(self.oval, x-r, y-r, x+r, y+r)
```

You can take a look at the final program here:

* **Example**: [checkers.py](checkers.py)

### Fri, Dec 6

Today we introduced [Google Colab]() as an alternative to using an integrated development environment (IDE) like Thonny.  We also introduced graphing by importing `matplotlib.pyplot`.  

```python
import matplotlib.pyplot as plt
from math import *

def f(x): return cos(x) - x + 3

xs = [k / 100 for k in range(1000)]
ys = [f(x) for x in xs]
plt.plot(xs, ys) + plt.plot(xs, [0 for x in xs])
plt.show() 
```

<center>
<img src="example_plot.png" width = 400></img>
</center>


We did two exercises in class.  

1. We revisited an old exercise from November 1st, where we had data about which classes a list of students had registered for.  

    ```python
    registration_data = [
        {'name': 'Alice Adams', 'classes': ['Engl 490', 'Span 330', 'Phys 260', 'Engl 450', 'Math 260']}, 
        {'name': 'Bob Brown', 'classes': ['Biol 450', 'Govt 330', 'Fren 301', 'Germ 101', 'Phys 450']}, 
        {'name': 'Charlie Clark', 'classes': ['Span 490', 'Span 201', 'Germ 260', 'Hist 301', 'Govt 301']}, 
        {'name': 'Daisy Davis', 'classes': ['Govt 201', 'Span 201', 'Hist 260', 'Math 201', 'Chem 101']}, 
        {'name': 'Edward Evans', 'classes': ['Biol 450', 'Fren 450', 'Econ 102', 'Fren 260', 'Fren 330']},
        {'name': 'Fiona Foster', 'classes': ['Hist 330', 'Hist 490', 'Chem 101', 'Germ 490', 'Econ 102']},
        {'name': 'George Green', 'classes': ['Span 330', 'Hist 260', 'Chem 301', 'Govt 490', 'Govt 102']},
        {'name': 'Hannah Hill', 'classes': ['Biol 490', 'Fren 301', 'Engl 260', 'Engl 301', 'Germ 450']},
        {'name': 'Isaac Ives', 'classes': ['Span 330', 'Econ 201', 'Fren 330', 'Biol 450', 'Math 260']},
        {'name': 'Jessica Johnson', 'classes': ['Engl 201', 'Econ 102', 'Span 101', 'Govt 330', 'Chem 490']},
        {'name': 'Kevin King', 'classes': ['Biol 330', 'Span 260', 'Biol 260', 'Germ 301', 'Math 102']},
        {'name': 'Lily Lewis', 'classes': ['Span 301', 'Biol 102', 'Math 330', 'Fren 450', 'Engl 101']},
        {'name': 'Michael Miller', 'classes': ['Biol 450', 'Fren 102', 'Fren 201', 'Phys 102', 'Math 102']},
        {'name': 'Nora Nelson', 'classes': ['Math 260', 'Fren 101', 'Biol 101', 'Engl 301', 'Germ 260']},
        {'name': 'Oliver Owens', 'classes': ['Econ 260', 'Fren 450', 'Biol 260', 'Engl 490', 'Germ 330']},
        {'name': 'Patricia Parker', 'classes': ['Phys 101', 'Fren 201', 'Hist 201', 'Germ 330', 'Germ 102']},
        {'name': 'Quinn Quinn', 'classes': ['Biol 301', 'Econ 260', 'Biol 101', 'Biol 201', 'Span 101']},
        {'name': 'Rachel Roberts', 'classes': ['Biol 450', 'Econ 301', 'Chem 330', 'Germ 260', 'Span 490']},
        {'name': 'Samuel Smith', 'classes': ['Hist 260', 'Econ 101', 'Germ 301', 'Govt 301', 'Math 450']},
        {'name': 'Tina Taylor', 'classes': ['Govt 450', 'Hist 101', 'Span 201', 'Fren 330', 'Hist 201']},
        {'name': 'Ulysses Underwood', 'classes': ['Engl 201', 'Phys 101', 'Engl 101', 'Econ 260', 'Chem 260']},
        {'name': 'Vanessa Vincent', 'classes': ['Econ 201', 'Span 101', 'Engl 201', 'Math 260', 'Phys 301']},
        {'name': 'William Wilson', 'classes': ['Math 490', 'Math 201', 'Biol 102', 'Germ 260', 'Germ 102']},
        {'name': 'Xavier Xander', 'classes': ['Germ 301', 'Govt 101', 'Govt 102', 'Chem 490', 'Hist 102']}, 
        {'name': 'Yolanda Young', 'classes': ['Hist 301', 'Chem 102', 'Govt 330', 'Chem 101', 'Econ 330']},
        {'name': 'Zachary Zimmerman', 'classes': ['Biol 330', 'Chem 330', 'Hist 201', 'Phys 490', 'Chem 260']}
    ]   
    ```

    Make a list (including repeats) of all classes the students have signed up for.  Then use the `Counter` class from the `collections` library to create a `Counter` with keys equal to the different courses and values equal to the number of these students who have signed up for each course.  

2. Suppose we have imported `cos` from the `math` library. Consider the function

    ```python
    def f(x): return cos(x) - x + 3
    ```

    Write a recursive function `find_roots(f, a, b, precision = 10**(-6))` that can find the root of the function `f`.  Recall the algorithm (which we also discussed on Nov 6) has these steps:

    a. Find the midpoint of `a` and `b`.  
    b. If `f(m) == 0` or `b` and `a` are really really close, then return `m`. 
    c. If `f(a) * f(m) < 0`, then the root must be between `a` and `m`, so use recursion.
    d. Otherwise the root must be between `m` and `b`, so use recursion. 

### Mon, Dec 9

Today we talked about a few of the problems from the [final exam review](practicefinal.pdf). It particular we talked about how to understand a recursive function by using a stack diagram.  

We also looked at this program:

```python
def median(nums):
    while len(nums) < 2:
        nums.pop(0)
        nums.pop()
    if len(nums) == 2:
        return sum(nums) / 2
    else: 
        return nums[0]

a = [2,4,6,8,10,12]
print(median(a))
```

1. What is the value of the list `nums` each time the while-loop condition is checked?

2. What does this program print when it is run?

3. Describe two bad things about the way this median function is implemented.  

-->

- - - 

[TP1]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.1>
[TP2]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.2>
[TP3]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.3>
[TP4]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.4>
[TP5]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.5>
[TP6]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.6>
[TP7]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.7>
[TP7.2]:  <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.7.2>
[TP7.3]:  <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.7.3>
[TP8]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.8>
[TP9]:    <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.9>
[TP10]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.10>
[TP10.7]: <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.10.7>
[TP10.11]:<https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.10.11>
[TP11]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.11>
[TP12]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.12>
[TP13]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.13>
[TP14]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.14>
[TP14.2]: <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.14.2>
[TP15]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.15>
[TP16]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.16>
[TP17]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.17>
[TP18]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.18>
[TP19]:   <https://greenteapress.com/thinkpython2/thinkpython2.pdf#chapter.19>
[TP19.2]: <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.19.2>
[TP19.5]: <https://greenteapress.com/thinkpython2/thinkpython2.pdf#section.19.5>


[C2]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.2>
[C3]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.3>
[C4]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.4>
[C5]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.5>
[C6]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.6>
[C7]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.7>
[C8]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.8>
[C9]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.9>
[C10]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.10>
[C11]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.11>
[C12]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.12>
[C13]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.13>
[C14]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.14>
[C15]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.15>
[C16]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.16>
[C17]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#chapter.17>

[C2.6]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#section.2.6>
[C9.2]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#section.9.2>
[C9.3]:  <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#section.9.3>
[C10.1]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#section.10.1>
[C10.3]: <https://www.uvm.edu/~cbcafier/itpacs/itpacs_cafiero.pdf#section.10.3>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
