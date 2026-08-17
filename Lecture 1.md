
Object Oriented Software development

  

Write object oriented programs in java

Use an IDE to develop software

Abstract a problem specification the object oriented way

design a software solution not just write it

apply programming techniques, frameworks, and conventions, to other object oriented languages

In addition students should understand the need for lifelong learning, and gain the capacity to do so

  

Subject coordinator/lecturer

- Tanya Linden
    

Lecturers

- Shanika Karunasekera
    
- Josh Burridge
    

Tutors

- Stefan Marbun
    
- Nadeeshan Dissanayake Mudiyanselage
    
- Dimuthu Kariyawasan
    
- Trina Dey
    
- Henry Pit
    
- Kucy Martin
    
- Farzaneh Zirak
    

Interacting with staff

- Canvas Ed discussions
    
- Email for personal questions only from your student email account
    
    - Include the subject code (SWEN20003) and student id otherwise your answer will not be acknowledged
        
- Consultations will start from Week 4
    

  

Student representatives

2-3 Volunteers

- Must be courageous to speak truth to power!
    
- Must attend all lectures and all tutorials
    
- Must agree to have name and email address listed on Canvas for other students to be able to get in touch
    
- Be a point of contact for other students to discuss any issues/concerns about the subject
    
- where appropriate, let me know about any concerns with the subject (without identifiying the student who raised with them)
    
- attend the student-staff liaison committee (SSLC) meeting to feed back on subject experience, issues, concerns, highlights, etc. Often at this point enthusiastic student reps might run a class survey, etc. to collate information
    
- No extra credit for this task but you can put it on your CV
    
- More than 3 applicants will result in a random draw, WHEEL OF NAMES!!!!!!
    
- Volunteer by emailing [lindent@unimelb.edu.au](mailto:lindent@unimelb.edu.au) explaining how you envisafe your contribution to students’ benfit in this subject
    

  

  

Resources

- Subject notes
    
- Java. An introduction to Problem Solving and Programming, Global Edition, 8th Edition by Walter Savitch (optiona), you do not have to buy it however Promo Code from the publish (BTUMELB, valid from the 27th of July to the 31st of August)
    
- Ed platform
    
- Java tutorials on the internet (we cannot guarantee their quality)
    

  

Software

- Java OpenJDK 25 (recommended not Oracle) [Not using 26]
    
- JavaFX
    
- IntelliJ Integrated Development Environment (IDE) – Latest Version
    
- Git and Github – provided by the university
    
- Gradle (use it through intellij)
    
- PlantUML (available online)
    

  

  

Assessment

In vlass activity 1 – 2.5%

Week 3 Tute (group, 3 students)

In class acitivity 2 – 2.5%

Week 5 tute (group, 3 students)

  

Project 1 (individual) – 10%

Published in Week 4

Due end of Week 6

In-Class report on Project 1 in Week 8 tute – 10%

  

In-Class activity 3 – 5%

In Week 7 tute (group, 3 students)

  

Project 2 (individual) – 10%

Related to project 1

Due end of Week 10

In-Class report on Project 2 in Week 12 Tute – 10%

  

  

End of Semester Exam – 50%

On campus – in person

Closed book 2 hours

  

Hurdle 1 Project 1+2 must be >= 10%

  

Hurdle 2 Exam must be >= 25%

  

Check LMS for deadlines

Keep your drafts


Understand java portability and platofrm independence
Fet familiar with basic java syntax (similar to C)

learn java primitive data types
understand basics of classes and objects

Java good to have on CV

Platform independent because a java compiler translates the source code into byte code

But there is a platform dependent java virtunal machine that interprets byte code; it's the execution engine.

JRE - Java Run-time environment contains JVM and core libraries that allow the basic code to run

Source code -compile> byte code -run via java interpreter>running program

> javac Example.java

Example.java -> Example.class

> java Example

simple java application

public class Example {
	public static void main (String[] args)
	{
		System.out.println("This is a boring example! \n");
	}
}


Java is case sensitivie
All code in java must be inside a class
a class must be saved into a file with the same name and extension .java
all applications must have a main() method, The (Java interpreter starts execution with the code in main.)

Every statement must end with the semicolon (;)

Beginning and end of a block of code is denoted with curly brackets

Reserved words (or keywords) have specific meaning for the compiler
When the compiler encounters the keyword class, it knows that the following word is the class name. 

Java is a strongly typed langauge, which means
the type of each variable must be declared
A variable's type determines the set of values it can contain
the compiler enforces data typing
8 primitive data types
4 integer types
	byte -128 to 127
	short -32768 to 32767
	int -2147483648 to 2147483647
	long 
2 floating point types
	float (6-7 significant decimal digits)
	double (15 significant decimal digits)
character
	char
	Uses unicode encoding scheme (2 byte code)
	Strings are not primitive data types
	literal values are enclosed in single quotes, 'A' '3'
boolean
	true and false (no double quotes as they are reserved [all lowercase])
	cannot be converted to any other data type


Strings a character string is an object in java
String literals are enclosed in double quotes
Empty string ""
To output strings in a command line window we use System.out.print and System,out.println
The difference will be explored in practicals

String concatenation appends one string to the end of another

System.out.println("apple" + "orange") = appleorange
System.out.println("apple" + " " + "orange") = apple orange

Escape sequences

\\' Single quote, \\" Double quote, \\n new line \\m 

/* \*/ used for multiline comments

// Used for single lines

/\*\* \*/ used for documentation

Objects around us we perceive the world as filled with objects which act one upon the other and which enter into numerous relationships

Objects a person, a car, an apple, a house are examples of real life objects which can be modelled. We model objects by specifiying their attributes or properties and their behaviours (what an object can do).
Attributes and behaviour are defined based on case study requirements.
Example. Object A car
Attributes: registration number, make, model, year of manufacturing, colour

Imagine that you are developing an application for a library what objects would need to be designed for such an applications

Library, Member, Book, Catalogue

Class behaviour

represented by a set of methods or operations
In UML more accurate definitions are used

Operations are actions or services that can be requested from an object

Methods implemented operations (like a function)

Naming conventiosn to follow

Variables and Objects
	camelCase
Methods
	same as variables typically the first word is a verb
		e.g. getSize isValid
Classes
	Each word starts with a capital letter including the first word
Constants
	Should be written entirely in capitals with words separated by underscores
		MAX_TIME
		NUM_STUDENTS


UML
is a notation to record design decisions in object oriented approach stands for unified modelling language

It is a langueage for specifiying visualizing constructing and documenting software systems

It is a set of agreed notations for software development

Quite complex

There are software tools that use UML to help developers record their designs

We will only create class diagrams


Implementation (basics)

class Book {
	String isbn;
	String author;
	String title;
	short year;
	String publisher;
}


java library

The java standard library comes built into the java development kit (JDK)

java library contains some fundamental classes and classes that provide commonly used functionality These classes are organised into packages

Packages are directories that organise related classes and interfaces (stored as folders on a computer)
Programmer can organise their classes into their own packages
Packages may have same class and method names, but they differ by package name (will learn more later), e.g. ibm.mathlib.\*, microsoft.mathlib.\*

By default Java imports java.lang.\* package, therefore this statement is optional but you will need to import other packages that are not loaded by default

The math class 

java.lang package contains fundamental language classes such as String, Math and System

we can import one class at a time

import java.time.LocalDate;
public class Today {
	public static void main(String[] args) {
		LocalDate today = LocalDate.now(); // use class function
		System.out.println("Today is " + today);
	}
}

note class Date from java.util has been deprecated so do not use.

import 

