**Casting, specifically for Division**
If two ints divide each other, result will be rounded to int
If double is involved in division, result will be double
Code:
```
int a = 5;
int b = 2;
a / b = 2
```
Vs
```
double a = 5;
double b = 2;
a / b = 2.5
```

**Casting, specifically for Truncating or Rounding**
If a double is changed to an integer it takes away the decimal places
Code:
```
double e = 15.3;
int value = (int)e;
System.out.println(value); → 15
```

**Wrapper Classes, why wrap int, double**
Class for data types so you can use methods on them (eg. Integer, Double)
- has methods
- treat it like an object
 
**Concatenation, rules on mixed type Concatenation**
Putting strings together
Can add ints into strings 
used in strings
Code
```
int choice = 1;
String selection = “You have selected choice “ + choice;
System.out.println(selection); → “You have selected choice 1”
```

**Math class, specifically Random usage**
Can import math class and use very useful functions
Can import random to generate random numbers 
```
Import java.util.Random
Random rand = new Random()
```

**Compound Boolean Expression**
Logic operators ||, &&, output should be true or false
```
int x = 5
x > 3 || x > 7 → true 
x > 3 && x > 7 → false
```

**Truth Tables**
Or vs and truth tables
You are basically creating a column/table and giving a possible combination for each piece in the table. You are essentially testing out the combinations for each combinations
!https://www.google.com/url?sa=i&url=http%3A%2F%2Fbcs.whfreeman.com%2Fwebpub%2Fmathematics%2Fgersting7e%2Fchapter%25201%2Fsection1-1%2FTruth_Tables.htm&psig=AOvVaw2Mkp-oJ1oKyhM4a_bKiN0Z&ust=1643124019520000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCMj5zZT2yvUCFQAAAAAdAAAAABAD(Truth Table)!

**De Morgan's Law**
If not (a and b) → We know that it is either not a OR not b
If not (a or b) → We know that is either not a AND b

**Comparing Numbers**
Using >, <, >=, <=, ==, != : if expression is true or false
```
int a = 5
a > 5 is false
a != 5 is false
a == 5 is true
```

**Comparing Strings**
.equals() method
```
“yes”.equals(“yes”);
```

**Comparing Objects**
To compare objects, you need to use == or != which compares two objects
true == true → true
false != true → true
6 == “6” → false

**for loop, enhanced for loop**
For condition, will run a certain thing until the condition is false
Enhanced for loop (iterating through array) : for (int i : array) {}
Link FRQ 6 (localhost because of github)

**while loop versus do while loop**
While loop checks condition as soon as it starts loop
Do while loop does it one time then checks condition
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/FRQ4.java#L58

**nested loops**
Loops inside loops
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/FRQ3.java#L11

**Big O notation (Hash map, Binary Search, Single loop, Nested Loop)**
“describes the set of all algorithms that run no worse than a certain speed”
"FRQ3":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/FRQ3.java#L11

**Creating a Class, describe Naming Conventions**
You can either use public class main { or private class main { to create a class
You can also just simply create a new class and say class ___ { and continue like that
Essentially, you have to include the word “class” and include the class name after that
"Link":https://github.com/shekark642/slackbots-p2/blob/master/src/main/java/com/nighthawk/csa/kianfrqs/FRQ4.java

**Constructor, describe why there is no return**
decides what values to pass through, what variables to initially create when creating a new object of a class
No return because it’s purpose is to construct the instance of the object
Literally any java class we’ve ever written
Accessor methods, relationship to getter
Not hard lol
```
public class lol {
		private int number;
		public int getNumber() {
			return this.number;
		}
}
```

**Mutator methods, relationship to setter, describe void return type**
Mutator methods reset the value of a private variable and gives other classes the ability to modify the value stored in that variable without having direct access.
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/FRQ4.java#L9
```
public class lol {
		private int number;
		public void setNumber(int num) {
			this.number = num;
		}
}
```

**Static variables, Class variables**
Static variables belong to a class and not an instance. They refer to the common property of objects and it only gets a value once and continues with that value throughout. Static variables are the same thing as class variables yummy
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java#L10

**Static methods, Class methods**
This is a method that belongs to a class rather than an instance as well – These are referenced by the class name and can be brought up without creating an object for the class
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java#L52

**this Keyword**
In constructor, input of the constructor is same as instance variables and need to use this keyword
```
this.variable = variable
```
main method, tester methods
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/Data.java#L19

**Inheritance, extends**
Abstract class with abstract methods
Can override them in individual subclasses, do different things
Extends another class, inherits certain properties from the previous class like variables
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java#L7

**Subclass constructor, super Keyword**
Super to reference something in abstract class
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java#L31
Overloading a method, same name different parameters
	Example:
When we have two different constructors that take different input
 
		Class Sumation with:
			Method addNumbers that takes input int1, int2 and returns usm
			Method addNumbers that takes input int1, int2, int3 and returns sum

**Overriding a method, same signature of a method**
Overriding is a feature that allows a subclass or child class to provide a specific implementation of a method that is already provided by one of its superclasses or parent classes.
		Example:
			Class Rectangle with area method that returns length * width
			Class Square extends Rectangle with area method that returns side ^ 2

**Abstract Class, Abstract Method**
Abstract Class: a restricted class that can’t create objects – Uses inheritance instead. 
Abstract Method: can only be used inside of abstract classes and they don’t have bodies – they are provided by the subclass instead
The use for abstract classes and methods are for security because they hide some details and only show important detail
"Link":https://github.com/shekark642/slackbots-p2/blob/master/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java

**Object superclass methods: toString(), compare(), clone()**
These things are at the top of the list and are most important. These super class methods are at the top of the chain and control basically everything. 
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/Data.java#L65

**Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();**
An object is late bound when it is assigned to a variable declared to be of type Object. 
Objects of this type can hold references to any object, but lack many of the advantages of early-bound objects.
"Link":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/Hackathon1.java#L45

**Polymorphism: any of overloading, overriding, late binding**
"One way":https://github.com/shekark642/slackbots-p2/blob/master/src/main/java/com/nighthawk/csa/data/DataOps/genericDataModel/Password.java
"Another way":https://github.com/shekark642/slackbots-p2/blob/master/src/main/java/com/nighthawk/csa/kianfrqs/Password.java

**Web API, REST, FETCH, Async, Request, Response**
"Request and Response":https://github.com/shekark642/slackbots-p2/blob/5d6bd816eb2bf782bbcf4cc05e37cb2a230d8fb3/src/main/java/com/nighthawk/csa/kianfrqs/FRQController.java#L17
"Web API":https://github.com/shekark642/M222-Slackbotss/blob/main/src/main/java/com/example/sping_portfolio/controllers/WEBAPI/APIcontroller.java

**CRUD**
 CREATE, READ, UPDATE and DELETE
This is related to the database because CRUD is a way to create a basic, consistent storage 
CRUD can be used for creating forms or an interface view to collect the data and transport it into the database
"POJO":https://github.com/shekark642/slackbots-p2/blob/master/src/main/java/com/nighthawk/csa/data/SQL/Games.java
