**1. What is OOPS?**
* Object-oriented programming, commonly known as OOPs, is a technique, not a technology. It means it doesn’t provide any syntaxes or APIs; instead, it provides suggestions to design and develop objects in programming languages.

**2. What is Class?**
* The * class is the blueprint/plan/template that describes the details of an object. A class is a blueprint from which the individual objects are created. A Class is composed of three things i.e. a name, attributes, and operations.

**3. What is an Object?**
* It is an instance of a class. A class is brought live by creating objects. All the members of a class can be accessed through the object. 

**4. What is a Constructor?**
* It is a special method present inside a class responsible for initializing the variables of that class.
* Constructor is an operation that creates an object and/or initializes its state.
* Constructor is a method used to initialize the state of an object, and it gets invoked at the time of object creation.
* Constructors are special methods whose name is the same as the class name. The constructors serve the special purpose of initializing the objects.
* For example, suppose there is a class with the name “MyClass”, then when you instantiate this class, you pass the syntax:
`MyClass myClassObject = new MyClass();`
* Now here, the method called after “new” keyword - MyClass(), is the constructor of this class. This will help to instantiate the member data and methods and assign them to the object myClassObject.

* Rules for constructor are:

1 - Constructor Name should be same as class name.
2 - Constructor must have no return type.
3 - Automatically call when object of class is created
4 - Used to initialize the members of class

**5. Types of Constructor**
* Default or Parameter Less Constructor
* Parameterized Constructor
* Copy Constructor
* Static Constructor
* Private Constructor

**6. Default or Parameter Less Constructor**
* The default constructor is the constructor which doesn’t take any argument. It has no parameters.
* Two types : - 
    * System-Defined Default Constructor
    * User-Defined Default Constructor

```
class ABC
{
   int x;
      
   ABC()
   {
       x = 0;
   }
}
```
**7. What is a User-Defined Default Constructor?**
* The constructor which is defined by the user without any parameter is called the user-defined default constructor. This constructor does not accept any argument but as part of the constructor body, you can write your own logic.

**8. When should we define a parameterized constructor in a class?**
* If we want to initialize the object dynamically with the user-given values.
* With the help of a Parameterized constructor, we can initialize each instance of the class with a different set of values.

**9.How many Constructors can be Defined in a Class?**
* Within a class, we can define any number of constructors. But the most important point that you need to remember is that each and every constructor must have a different signature. A different signature means the number, type, and parameter order should be different. So, in a class, we can define one no-argument constructor plus ‘n’ number of parameterized constructors in C#.

10. What is Copy Constructor?
* A copy constructor is a member function that initializes an object using another object of the same class. The Copy constructor is called mainly when a new object is created from an existing object, as a copy of the existing object.
* Copy Constructor is a type of constructor, whose purpose is to copy an object to another. What it means is that a copy constructor will clone an object and its values, into another object, is provided that both the objects are of the same class

```
class ABC
{
   int x;
      
   ABC(int y)
   {
       x = y;
   }
   // Copy constructor
   ABC(ABC abc)
   {
       x = abc.x;
   }
}
```
