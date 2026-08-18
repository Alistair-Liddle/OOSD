
Software engineering tools: Git for version control

Using arrays with primitive data types

Using arrays of objects

Using lists to store objects

Wrapper

classes for primitive data types


Arrays:

In programming an array is a data structure that has  aisngle variable name and stores a fixed-size, ordered collection of elements of the same data type.

Declaring arrays of primite elemnts:

int[] intNum; double[] doubleNum;

String[] fruits;

Arrays in java

String[] fruit = new String[4];

fruit[0] = "apple";

Array length is public

.length == .getLength()

```java
import java.util.Arrays;
int[] array1 = {1,2,3};
int[] array2 = {1,2,3};
int[] newInt = array1; // newInt points to the same address array 1 does now
System.out.println("Array 1 has length " + array1.length + "and is the same as array 2" + Arrays.equal(array1,array2));
```

arrays of arrays

int[][] building = new int\[10\]\[30\]

$\text{HI}$

An aggregate is a collection of objects. It's a whole where parts are easily detachable and will exist independently

The most basic way of implementing an aggregation in Java is an array.


```java
class BookList {
	private final int MaxBooks = 100;
	
	private String bookListName;
	private int currBookNumber;
	
	private Book[ ] books; \\Aggregation
	
	public BookList( String Name) {
		bookListName = name;
		books = new Book[MaxBooks];
		books[0] = new Book(1, "Airport", "Arthur Hailey", "Penguin");
	}
}
```

Polymorphism

Polymorphism is the ability to treat objects nelong to different subclasses in the same way as instances of their common superclass

and at the same time

Polymorphism is the ability to process objects different depending on their data types or class. More specifically, it is the ability to redefine methods for derived classes.

Halfway through the recording :3 $\star \star$
Took a tenth of the time of Aaron's


for Each item loop

```java
for (<type> varName : <iterable object>) {
	<block of code to execute>
}
```


String

Strings are not an array

String.length()

word.toUpperCase() word.toLowerCase()

name.split(" ")
 i.e.
"Your Mother".split(" ") results in ["Your", "Mother"]

"Your Mother".substring(6) $\to$ "Mother" .substring(6,8) $\to$ "Mo"

.equals()
.equalsIgnoreCase()

Lists

Sequence of objects which can be resized to accommodate more and more objects

Unless restriction is specified, a list can contain objects of different types

Java library contains several types of lists:

ArrayList, LinkedList etc.

Such lists are objects with predefined methods allowing to add/remove objects, determine list zie, clear the list or obtain an object from the list knowing its position

To get from the list casting is required
