# Android Basics in Kotlin
https://developer.android.com/courses/android-basics-kotlin/course
# Unit 1: Kotlin basics for Android
> Take your first steps programming in Kotlin, add images and text to your Android apps, and learn how to use classes, objects, and conditionals to create an interactive app for your users.
##Android Basics: Introduction to Kotlin
## Android Basics: Create your first Android app
## Android Basics: Build a basic layout
## Android Basics: Add a button to an app
### Classes and object instances in Kotlin
* Call the random() function on an IntRange to generate a random number: (1..6).random()
* Classes are like a blueprint of an object. They can have properties and behaviors, implemented as variables and functions.
* An instance of a class represents an object, often a physical object, such as a dice. You can call the actions on the object and change its attributes.
* You can supply values to a class when you create an instance. For example: class Dice(val numSides: Int) and then create an instance with Dice(6).
* Functions can return something. Specify the data type to be returned in the function definition, and use a return statement in the function body to return something. For example: fun example(): Int { return 5 }

***
# Unit 2: Layouts
> Improve the user interface of your app by learning about layouts, Material Design guidelines, and best practices for UI development.
## Get user input in an app: Part 1
> Create a tip calculator app by building the layout first, then implement the logic to calculate the tip from the user input.

### Classes and inheritance in Kotlin
Here is a summary of words used in this codelab and what they mean in the context of Kotlin classes.

* Class hierarchy. An arrangement where classes are organized in a hierarchy of parents and children. Hierarchy diagrams are usually drawn with the parents shown above children.
* Child or subclass. Any class that is below another class in the hierarchy.
* Parent or superclass or base class. Any class with one or more child classes.
* Root or top-level class. The class at the top (or root) of the class hierarchy.
* Inheritance. When a child class includes (or inherits) all the properties and methods of its parent class. This allows you to share and reuse code, which makes programs easier to understand and maintain.

[Android Documentation Page (Important!!)](https://developer.android.com/reference/kotlin/android/widget/Button)
https://kotlinlang.org/docs/classes.html#inheritance

Any class can be the base class of a class hierarchy or a parent of other classes.
An "abstract" class is a class that cannot be instantiated because it is not fully implemented. You can think of it as a sketch. A sketch incorporates the ideas and plans for something, but not usually enough information to build it. You use a sketch (abstract class) to create a blueprint (class) from which you build the actual object instance.


Double is a data type, like String and Int; it is used for floating point numbers, that is, numbers that have a decimal point followed by a fractional part, such as 5.8793.)

Note: For the area values, it would be a nicer user experience to only show a couple of decimal places. This is out of scope for this codelab, but you could print the floor area using this: println("Floor area: %.2f".format(floorArea()))
**Summary**
In this codelab you learned how to:

* Create a class hierarchy, which is a tree of classes where children inherit functionality from parent classes. Properties and functions are inherited by subclasses.
* Create an **abstract class** where some functionality is left to be implemented by its subclasses. An abstract class can therefore not be instantiated.
* Create **subclasses** of an abstract class.
* Use **override** keyword to override properties and functions in subclasses.
* Use the **super** keyword to reference functions and properties in the parent class.
* Make a class **open** so that it can be subclassed.
* Make a property **private**, so it can only be used inside the class.
* Use the **with** construct to make multiple calls on the same object instance.
* Import functionality from the **kotlin.math** library
