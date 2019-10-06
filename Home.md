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

