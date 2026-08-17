
Inheritance in OO Design and Java

Understanding inheritance

Library example,

How to avoid copy and pase


Create a super class

Gathering all common information and behaviour, that will be inherited by all sub classes

In java super classes are called base classes

We derive new classes from the base class

We establish an "is-a" relationship between a derived class and its base class



UML

Arrows pointing to superclass

synonyms
	superclass, parent class, base class
	subclass, child class, derived class
Subclasses inherit all attributes and methods from their base classes
	Constructors are NOT inherited
Do not redeclare inherited attributes and methods in subclasses

```java
public class ItemForLoan {
	private int itemNo;
	private String title;
	private short year, loanDuration;
	private static int count = 0;
	
	public ItemForLoan {
		itemNo = ++count;
		title = null; 
		year = 0;
	}
	
}

public class Book extends ItemForLoan {
	private String isbn;
	private String author;
	private String publisher;
	
	public Book () {
		isbn = null;
		author = null;
		title = null; // Exception thrown, title is not accessible
	}
}
```
the Super keyword fixes this exception in book
```java
public class Book extends ItemForLoan {
	private String isbn;
	private String author;
	private String publisher;
	
	public Book () {
		super();
		isbn = null;
		author = null;
	}
}
```

Method overriding

A child class can have its own method with the same signature as in the parent class but with different implementation

This is called overriding

In other words to override a method is to replace an inherited method with a  method specific to the subclass

Lets say you can borrow every item in the library for 28 days EXCEPT for DVD's

```java
// In ItemForLoan
public void setLoadDur() {
	loanDuration = 28;
}
// In DVD
public void setLoadDur() {
	loadDuration = 7;
}
```

Inherited method can call the same method from the superclass as part of its implementation with the super prefix

```java
// In ItemForLoan
public void setLoadDur() {
	loanDuration = 28;
}

// In Dvd

private char status;

public void setLoadDur() {
	if (status == 'n') 
		loadDuration = 7;
	else
		super.setLoadDur();
}
```

Abstract classes

A class that cannot have instances is called abstract..

syntax

abstract class ItemForLoan {...}
An abstract class usually has at least one abstract method.
The keyword abstract indivates that a method cannot ye tbe specified

The actual implementations happens in non-abstract descendant classes

In our example it makes sense to have ItemForLoan as an abstract class because there is not item for loans as such. If loan duration


```java
public abstract class ItemForLoan(){
	public abstract void setLoanDuration();
}
```

polymorphism is the ability to treat objects belonging to different subclasses in the same way as instances of their common superclass

Any object instantiated from the subclass can be assigned to the rvariable of a higher class

You can still use the lower class however you cannot use the superclass to construct the subclass
```java
ItemForLoan item1 = new Book();
ItemForLoan item2 = new DVD();
Book item1 = new Book();
DVD item2 = new ItemForLoan(); // Error
```

JavaFX is a modern javagui framework for creating rich dekstop applications with multimedia support

Previous UI swing is not getting any support or updates
Separation of application logic and presentation
javafx separates application logic in java from appearance managed by CSS, enhancing design flexibility and clarity
JavaFX supports CSS styling, animation, multimedia, and simplifies application structure for better development

Cross-Platform Compatibility
JavaFX applications run on Windows, macOS and Linux, supporting versatile deployment of desktop software

JavaFX provides a multi-touch support for touch-enabled devices

For all of my numerous and immeasurable future AI use always ask for javafx or else the intelligence will give me swing

JavaFX does not come as part of JDK

Either needs a separate download, unzipping, configuration
Or you can configure your IDE on how to access it

Modern approach - use Maven or Gradle (this is what we will do in this subject)
	Lab handout in week 3 specifies how to configure IntelliJ for this subject
Gradle is an open-source build automation tool used to maange, compile, test, package and deploy software projects.

It automatically downloads external code libraries from remote repositories

You do not need to compile your classes; when you click on Run next to main(), all classes that you provided will be compiled or recompiled before attempting to run the program.

Stage as Main Window

The stage is the top level container representing the main application window.

Its appearance depends on the host system and varies among Mac OS X, Windows, and Linux platforms.

Normally, the window is decorated with controls that resize, minimize and quit your application

It is possible to contruct an undecorated window (removing some standard controls).

The scene consists of JavaFX elements such as the root, which is the scene element and contains what is called the scene graph.

Scene graph is a heirarchal 

nodes are the basic building blocks of JavaDX UI, representing visible and some non-visible elements.

Nodes have properties and respond to user interactions with the interface.

A Node has exactly one parent (except the root node).

A node may contain other nodes or can be a leaf node with no children

Parent nodes in general manage their children by arranging them within the scene according to layout rules and any constraints you configure.

Layout containers


Layout containers automatically arrange nodes, managing position and resizing for adaptable UI design

There are several ways to add nodes to layout containers:
	

https://dev.java/learn/javafk/core/layout/

Basic structure

A javaFX program defines a c alss extending javafx.application.Application

To create the program you must
	Import relevant classes
	extend the class
		public class ... extends Application
	override its start() method
		@Override
		public void start(Stage st)
	add main() to launch the application
		public static void main(String[] args) {
			launch(args)
		}


```java
import javafx.application.Application;
import javafx.stage.Stage;
import javafx.scene.Scene;
import javafx.scene.layout.*;
import javafx.scene.shape.Circle;
import javafx.scene.paint.Color;

public class ShapeTest extends Application {
	@Override
	public void start(Stage st) {
		st.setTitle("First shape - circle");
		BorderPane borderPane = new BorderPane();
		
		Circle circle1 = new Circle(100, 100, 100, Color.BLUE);
		
		borderPane.setCenter(circle1);
			Scene scene new Scene(borderPane, 600, 550,
			Color.LIGHTGOLDENRODYELLOW)
	}
	
	public static void main(String[] args) {
		launch(args);
	}
}
```

Event handling

An evenet occurs whenever a user interacts with the application (nodes).

pressing a button, moving the mouse, pressing a key on the keyboard

Types of events
	Foreground Events - events which require the direct interaction by the user
	Background events - events that don't require the interaction of end-user (e.g. OS interuptions)

Class Event of the package javafx.event is the base class for an event.

Class WindowEvent - actions showing/hiding a windows

Class MouseEvent - actions related to the mouse

Class KeyEvent - actions related to the keyboard

Event handling is the mechanism that controls the event and executes the relevant code, if an event occurs.

Every evenet has
	Target - The node on which an event occured
	Source - The source from which the event is generated will be the source of the event
	Type - The the type of event (mouse, key, press)

When the user interacts with a target
	an event object is constructed
	the event object is sent to all registered event handler objects for that control
	the handler object responds as defined

Event handler as inner classes

```java
btn.Grow.setOnAction(new EventHandler <ActionEvent>) {
	@Override
	public void handle(ActionEvent ae) {
		circle1.setRadius(circle1.getRadius()*2);
	}
}
```


Inner classes are classes that are defined within another class.
The purpose of nested classes is to group classes that belong togetherm which makes your code more readable and maintable.

inner classes can access the members (including private members) of the outer class

To add own methods:

Create your own class (e.g. CustomCircle) that extends Circle
	- CustomCircle will inherixt all current attributes and methods from Circle
	- Add attributes and methods as needed



Pane layout

The pane class is a foundtaional base class for layout containers

It acts as the superclass for specialized layout pens like VBoc, Hbox, StackPane, GridPane, BorderPane


It can be used as a layout however it is a basic class so it requires you to set exact coordinates and sizes for every child node by hand.

Not if a window is resized, positions and sizes of objects on the Pane layout will not automatically change

Ideal for custom shapes or drawing canvases

We will use it for moving out custom circle

```java
FileInputStream inputstream - new
FileInputStream("C:\\...\\img.jpg");
Image image = new Image(inputstream);
ImageView imageView = new ImageView(image);
```

