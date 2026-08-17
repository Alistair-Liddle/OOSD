

Abstraction

abstraction is the process of creating self-contained units of software that allows the solution to be parameterized and therefore more general purpose

abstraction the fundamental concept the differentiates procedural programming languages such as C from OO Languages such as Java, C++, C#

float calculate_average (float a, float b) {
	float result;
	result = (a+b)/2;
	return result;
}



abstraction in OO languages is provided through and abstract data type (ADT), i.e. class.

Class: Fundamental unit of abstraction in OO Programming. Represents an "entity" that is part of a problem.

Contains attributes and methods
Defines a new data type (non-primitive)

Encapsulation is a fundamental concept in software development that refers to bundling data (attributes) and the methods that operate to some of the object's internal components.

A class encapsulates data and the methods that operate on the data into a single unit.

This method of encapsulation is unique to OO programming and is not provided by the procedural programming paradigm.

Imagine that city planners request an application that will allow them mapping important ares of a cit, requiring the ability to draw different types of shapes, circles, squares, rectangles. It should display their geometrical properties such as area, circumference, length. It shousl also allow different types of actions such as moving, resizing to be performed on shapes.

What fundamental classes do we need to design this application

```java
class Circle {
	double centreX;
	double centreY;
	double radius;
	double computeCircumference () {
		double circum = 2 * Math.PI * radius;
		return circum;
	}
	double computeArea() {
		double area = Math.PI * radius * radius;
		return area;
	}
	void resize (double factor) {
		radius = radius * factor;
	}
	void move(float moveX, float moveY) {
		centreX = centreX + moveX;
		centreY = centreY + moveY;
	}
}
```

The attributes added to the circle class in the above example are referrred to as instance variables

These attributes maintain the state of the object;
	i.e. by giving values to centreX, centreY, and radius we define a circle object with particular size and positions
Books and newspapers will gain "Data Members"

Behaviour is defined by methods, (what an object can do)

Method SYntax is the same as in C

If the method returns data, the data type must be specified in the method definition, otherwise it is defined as void

If the method returns data, the method body must contain a return statement, which returns a value of the specified type

A method can have its local variables - declared inside the method

Note: Local variables are inside the method as opposed to the instance variables (attributes) which are outside the method


circle is a derived data type (as opposed to a primitive data type such as int, float double)

Objects are null until they are instantiated

A method to create objects is called a constructor

A constructor must have the same name as the class
A constructor cannot return values


Instantiate: To create an object of a class
Constructors are called using the keyword new

new: directs the JVM to allocate RAM and to initialise instance variables (attributes)

Primitive variables the memory is stored in the variable

In instance variables the variable is declared as a pointer to the memory, as such circle1=circle2 makes circle2's pointer the same as circle1's

This causes a memory leak as circle2 is still in memory however we have no way to reach it. However, Java has a "Java Automatic Garbage Collection"
	Java periodically runs it

How to use instance variables and methods

syntax:
	\<objectName>.\<variableName>;
	\<objectName>.\<methodName>(\<arguments>);

At end of all curly brackets you could write what it closes

An object shoudl never have access to thte attributes of another object:
declare all attributes as private.

Exception that you may come acress but very rare: for very closely collaborating classes, objects of one class are allowed to access attributes of another class object.

To allow access to attributes from other classes public (not recommended) and protected modifiers/methods are used

Access to methods

All communications between objects should happen via messages. Sending a message means invoking the relevant method (or a function call).

window.setTitle("Invoice"); / access to a private attribute title via a mutator method setTitle() */

Private methods

UML notation:
Denote private with minus -
Denote public with +

Each attribute has methods providing access to the attribute - getAttribute() and setAttribute()

Implementing setters and getters

A get method
	Takes no parameters
	Return data types in the method signature matches the data type of the attribute


Creating objects

Objects are created by calling their class constructor.

A default constructor has no parameters.

If you did not specifiy a constructor for your class, Java provides a default constructor for your class that initialises all object attributes to null values and all numbers to 0.

If you specify a constructor for your class, the default constructor is not provided

A constructor is always public.

A constructor can only be called with the new

You can have more than one constructor (they are differentiated by the arguments given)



Encapsulation and class interface


Class as seen by the programmer who wrote it (source code with all details)

public class Book {
	private string...
	private String...
	private String...
	Constructor
	Modifiers or setters
	Accessors or getters
}

Encapsulation - "packaging" attributes and methods together and hiding the implementation details from the user of the object.

Structure of an object or class as seen by others is called class interface (do not confuse with user interface)

Other objects/classes can see and access only public information, i.e. method headers

Class as seen by others

public class Book {
	public Book (string ...)
	public void setTitle(...)
	public String getTitle()
}

the this keyword refers to the object as a whole.

It can be used to explicitly refer to an object

public String setTitle(String title) {
	this.title = title;
}

public Book (string aISBN, short aYear) {
	isbn = aISBN;
	year = aYear;
}

public book() {
	this(null, 0);
}

public book

Method overloading

In our examples we saw multiple constructors for the same class - same name but different parameters

This is an example of method overloading, i.e. two or more methods may have the same name but differ by number of parameters 

Keyword static

A static attribute is shared between objects of the same class, i.e.e one RAM location used by all objects you create.

Static variables are class level variables.

Note we need to provide the access to the book id


Static methods

Static methods are methods that are associated with a class rather than an object.

Static methods cannot access a class's non-static members (variables or methods)

The "this" keyword cannot be used inside the static method.

Use to access static bariables:

public static int
getBookCount() {
	return bookCount;
}

in the BookTest program/class

LocalDate today = LocalDate.now();

DateTimeFormatter customDate = DateTimeFormatter.ofPattern("dd/MM/yyyy");

These are static methods

The main() method must be static because the JVM does not create an object of the class before invoking it


standard methods:

toString()
equals()

```java
int a=5; int b=5;
if (a==b) { //True 
	...
}

String str1 = "Java"; str2 = "Java";
if (str1 == str2) { //False 
	...
}

if str1.equals(str2) { //True 
	...
}
```

Need to provide our own equals for each class
```java

public boolean equals (book bk) {
	return isbn.equals(bk.isbn) &&
	       title.equals(bk.title) &&
	       author.equals(bk.author) &&
	       year == bk.year &&
	       publisher.equals(bk.publisher)
} // Equals will throw an exception if any string is NULL


```

toString() method is supposed to provide a textual, human readable representation of an object.

It is up to the developer what details will be displayed when claling this method on the object.

It can be called explicitly or iti is called automatically if you send an object to System.out.println() e.g. `System.out.println(circle1);`

```java
public String toString() {
	return "I am a circle with {" + "centreX=" + centreX + ", centreY=" + centreY + ", radius =" + radius + "}";
}
```

Case study

application = description

needs of companies = both descriptions

products = class

customers = class

catalogue = class

items = products

basket = class

system = descriptions = application

first name = customer attribute

last name = customer attribute

email = customer attribute

address = customer attribute


