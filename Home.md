# Intro to Java
Learn basic Java keywords, create variables and learn basic Java code syntax
Learn how to use methods (functions)
Learn how to use various types of conditional statements
Learn how to read, update, and save a file in Java

## Objective
Java technology is used to develop applications for a **wide** range of **environments**. 

`Wide`: Mobile Applications (such as Android apps), Scientific, Enterprise and Web Applications 

## Java platform overview

_**The Java language**_
* Like any programming language, the Java language has its own structure, syntax rules, and programming paradigm. ![Java Syntax](https://media.giphy.com/media/8L2mc89iC1fTq/giphy.gif)
* The Java language’s programming paradigm is based on the concept of Object Oriented Programming (OOP), which the language’s features support.
* _Code blocks_ are modularized into methods and delimited by braces ({ and }), and variables are declared before they are used.

_**The Java compiler**_

Source code is written by programmers in **.java** file. These .java files are converted to bytecode and saved in .class files by the java compiler. ![Byte Code](https://media.giphy.com/media/ko7twHhomhk8E/giphy.gif)

_**Java virtual machine (JVM)**_
* When you run a program, the JVM reads and interprets .class files and executes the program’s instructions on the native hardware platform for which the JVM was written. 
* The JVM is the heart of the Java language’s “write-once, run-anywhere” principle.

## Object-oriented programming concepts and principles
_**What is an object?**_
An object is a self-contained entity that contains attributes and behavior, and nothing more. 
Let's consider an example of a _Person_. 

What attributes can a person have? Some common ones include:
* Name
* Age
* Height
* Weight
* Profession 
* Gender

Behavior 

An actual person can do all sorts of things, but object behaviors usually relate to application context of some kind. In a business-application context, for instance, you might want to ask your Person object, “What is your body mass index (BMI)?” In response, Person would use the values of its height and weight attributes to calculate the BMI.

_**Object Oriented Programming is a lot more than what is mentioned above. For further learning, please refer to Object Oriented Programming articles online, and/or attend the Java - Intermediate class.**_

Basic Intro is done! Let's code away!!
***
```
//This is a simple Java program.
public class Simple {
  public static void main(String[] args) {
    System.out.println("Programming is great fun!");
  }
}
```
***
Let's deconstruct the above code -
* The "//" marks the beginning of a comment. Anything you type here is ignored by the compiler. Mostly used for documentation.

* _class_ Simple - This is called class header and marks the beginning of a class definition. For now, remember that Java program requires at-least one class. So, what about `public`, `class`, and `Simple`. Do the have meanings? Yes
* * public is a java keyword. Written as-is in lowercase. It is called an _access specifier_, and controls access. _public_ means that this is "open to public".
* * class like mentioned above indicates the beginning of class definition.
* * Simple is the class name. You can customize this. Call it Pizza, Dog, anything... 

* `public static void main(String[] args)` - This is called _method header_. Every stand-alone java program must have this. This is the "Start" button. So many words, but for now just know that **main** is the name of the method, and rest of the words are required to properly define it.

* `System.out.println("Programming is great fun!");` - This prints the sentence to the screen. Anything within quotation marks("") is called _string literal_.

* Semicolons are used after a statement. They are not required for comments, class header, method header, brace } character.

***
Variables and Literals

A variable is a named storage location in computer memory. A literal is a value that is written into the code of a program.
``` 
  public static void main(String[] args) {
    int value;

    value = 5;
    System.out.print("The variable is ");
    System.out.println(value);
  }
```
* `int value;` - Variable definition
* `value = 5;` - Variable decleration
* Literal is 5, commonly assigned to a variable. 

***
## What is int?
int is Integer (a primitive data type) and a type of keyword.
Basic data types:
int - Integer (ranges from -2,147,483,648 to 2,147,483,647)
float, double - Handles decimals
String - string literals. 

```
    float account_balance;
    int miles;
    String name;
    
    account_balance = 1100.12f;
    miles = 5;
    name = "John Doe";
    System.out.print(name+ " has an account balance of $"+account_balance);
    System.out.println(". Library is about "+miles+" miles away from where "
    +name+"'s apartment'");
```
Arithmetic Operators

`+,-,-*,/,%`

Other important notes about working with data types 
* Conversion
* Integer division
* Math class

### Create named constants
Use _final_ keyword to indicate that the variable cannot change during the execution of programs. Example, PI value, interest rate etc. 

### Reading keyboard input
`Scanner keyboard = new Scanner(System.in);`
* System.in - refers to the standard input device. Sorry, it is not as straightforward. We will re-visit what's going on here in a bit. But know that this enables entry from keyboard.

```
    Scanner keyboard = new Scanner(System.in);
  
    System.out.print("Enter your name: ");
    String name;
    name = keyboard.nextLine();
  
    System.out.print("Enter your account balance: ");
    float account_balance;
    account_balance = keyboard.nextFloat();
    
    System.out.print(name+ " has an account balance of $"+account_balance);
```

***
## Decision Structures
### The _if_ statement
Used to create a decision structure which allows the program to have more than one path of execution. The _if_ statement causes one or more statements to execute only when the statement is *true*.

_Is it cold outside? If yes, wear a coat._
### Relational Operators
```
>  - Greater than

<  - Less than

>= - Greater than or equal to

<= - Less than or equal to

== - Equal to

!= - Not equal to
```
Let's put this together. 

```    
 Scanner keyboard = new Scanner(System.in);
 System.out.print("Enter your name: ");
 String name;
 name = keyboard.nextLine();
 System.out.print("Enter your score on math exam: ");
 float math_score;
 math_score = keyboard.nextFloat();
 if (math_score > 90) {
    System.out.print(name+ " has got a grade of A on math exam");
 } 
```

## Logical Operators
Connect two or more relational expressions.
###  && 
AND - Connects two expressions, and both expressions must be *true* for the expression to be *true*.
###  ||
OR- Connects two expressions, and one or both expressions must be *true* for the expression to be *true*.
###  !
NOT - Reverses the evaluation of an expression

## Loops
A loop is a part of program that repeats
### while Loop
While the expression is true, keeps evaluating
```
while (temperature < 70) {
  System.out.println("Too cold. Don't go outdoors.");
  temperature = //what is the temperature
}
System.out.println("It is pleasant outside.");
```

### do-while Loop
It is a **post-test** loop, which means it will execute code expression at-least one time, and test condition at the end.
```
do {
 Statement
} while (expression);
```

### for Loop
The *for* lop is performing a known number of iterations.
``` 
for (Initialize; Test; Update) {
 Statement
}
```
 
