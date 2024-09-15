1. Class - Blueprint of Object
2. Object - Instance of class
3. Encapsulation - Protecting our data.
4. Polymorphism - Different behaviours in different instances
5. Abstraction - Hiding our irrelevant data
6. Inheritance - One property of the object acquiring another property of an object.
7. Method - a named function or procedure, with or without parameters, that implements some behavior for a class.
8. Field - a named property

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

**10. What is Copy Constructor?**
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
**11. Static Constructor**
* It is also possible to create a constructor as static and when we do so, it is called a Static Constructor. If a constructor is declared explicitly by using the static modifier, then it is called a static constructor in C#. All the constructors we defined till now are non-static or instance constructors.

**12. Points To Remember About Static Constructor:**
* There can be only one static constructor in a class.
* It can’t be called explicitly, it is always called implicitly.
* The static constructor should be without any parameters.
* It can only access the static members of the class.
* There should not be any access specifiers in the static constructor definition.
* If a class is static then we cannot create the object for the static class.
* It is called automatically to initialize the static members.
* Static constructor will be invoked only once i.e. at the time of class loading.

**13. Private Constructor**
* It is also possible to create a constructor as private. The constructor whose accessibility is private is known as a private constructor. When a class contains a private constructor then we cannot create an object for the class outside of the class. So, private constructors are used to create an object for the class within the same class. Generally, private constructors are used in the Remoting concept.
* when the constructor is created by using the Private Access Specifier, then it is called a Private Constructor. When a class contains a private constructor and if the class does not have any other Public Constructors, then you cannot create an object for the class outside of the class. But we can create objects for the class within the same class. 

**14. Points To Remember about Private Constructor:**
* Using Private Constructor in C# we can implement the singleton design pattern.
* We need to use the private constructor in C# when the class contains only static members.
* Using a private constructor is not possible to create an instance from outside the class.

**15. Why do we need constructors?**
* Whenever an instance of a class or a struct is created, its constructor is called. A class or struct may have multiple constructors that take different arguments. Constructors enable the programmer to set default values, limit instantiation, and write code that is flexible and easy to read.

**16. Static vs Non-Static Constructor**
* Static constructors are implicitly called whereas non-static constructors are explicitly called.

**17. What is Destructor?**
* Contrary to constructors, which initialize objects and specify space for them, Destructors are also special methods. But destructors free up the resources and memory occupied by an object. Destructors are automatically called when an object is being destroyed.
* Destructors which are also called Finalizers are used to perform any necessary final clean-up when a class instance is being collected by the garbage collector.
* The Destructor is also a special type of method present in a class, just like a constructor, having the same name as the class name but prefixed with ~ tilde. The Constructor is Explicitly called when the object of the class is created. On the other hand, the Destructor is Implicitly Called when the object of the class is destroyed.

```
//Destructor
~Example
{
    //Cleanup Statements
}
```

**18. What is Garbage Collection?**
* When an application runs, lots of objects are created. At a given point in time, it is possible that the application does not use some of those objects. The Garbage Collector is nothing but a Small Routine, or you can say it’s a Background Process Thread that runs periodically and tries to identify what objects are not being used currently by the application and de-allocates the memory of those objects.

* So, Garbage Collector is nothing but a feature provided by CLR that helps us clean or destroy unused managed objects. Cleaning or destroying those unused managed objects basically reclaims the memory.

**19. What are Access Specifiers?**
* Every keyword that we use such as private, public, protected, virtual, sealed, partial, abstract, static, base, etc. is called Modifiers. Access Specifiers are special kinds of modifiers using which we can define the scope of a type and its members.

*** 6 Types**
1. Private
2. Public
3. Protected
4. Internal
5. Protected Internal
6. Private Protected

**20. Encapsulation**
* Hides the Complexity.

* Encapsulation is defined as the wrapping up of data and information in a single unit.
* Encapsulation is defined as binding together the data and the functions that manipulate them.
* By Encapsulation, all the necessary data and methods are bind together and all the unnecessary details are hidden to the normal user. 
* Encapsulation is the process of binding data members and methods of a program together to do a specific job, without revealing unnecessary details.

* **Data hiding**: Encapsulation is the process of hiding unwanted information, such as restricting access to any member of an object.
* **Data binding**: Encapsulation is the process of binding the data members and the methods together as a whole, as a class. Data binding is a process of binding the application UI and business logic. Any change made in the business logic will reflect directly to the application UI.

* **Real World Example**
* **Capsule** - Capsule binds all its medicinal materials within it. In the same way, Encapsulation, i.e., units (class, interface, enums, structs, etc) encloses all its data member and member functions within it.

* **School/Office Bag** - The bag contains different stuff like a Pen, Pencil, Notebook, etc it. To get any stuff, you need to open that bag. Similarly, an encapsulation unit contains its data and behavior within it, and in order to access them, you need an object of that unit.

* Access Specifiers
* public: The public members can be accessed by any other code in the same assembly or another assembly that references it.
* private: The private members can be accessed only by code in the same class.
* protected: The protected Members in C# are available within the same class as well as to the classes that are derived from that class.
* internal: The internal members can be accessed by any code in the same assembly but not from another assembly.
* protected internal: The protected internal members can be accessed by any code in the assembly in which it’s declared or from within a derived class in another assembly.
* private protected: The private protected members can be accessed by types derived from the class that is declared within its containing assembly.
```
using System;
namespace EncapsulationDemo
{
    public class Bank
    {
        //Hiding class data by declaring the variable as private
        private double balance;

        //Creating public Setter and Getter methods

        //Public Getter Method
        //This method is used to return the data stored in the balance variable
        public double GetBalance()
        {
            //add validation logic if needed
            return balance;
        }

        //Public Setter Method
        //This method is used to stored the data  in the balance variable
        public void SetBalance(double balance)
        {
            // add validation logic to check whether data is correct or not
            this.balance = balance;
        }
    }
    class Program
    {
        public static void Main()
        {
            Bank bank = new Bank();
            //You cannot access the Private Variable
            //bank.balance; //Compile Time Error

            //You can access the private variable via public setter and getter methods
            bank.SetBalance(500);
            Console.WriteLine(bank.GetBalance());
            Console.ReadKey();
        }
    }
}
```
* **With Exception**

```
using System;
namespace EncapsulationDemo
{
    public class Bank
    {
        private int Amount;
        public int GetAmount()
        {
            return Amount;
        }
        public void SetAmount(int Amount)
        {
            if (Amount > 0)
            {
                this.Amount = Amount;
            }
            else
            {
                throw new Exception("Please Pass a Positive Value");
            }
        }
    }
    class Program
    {
        public static void Main()
        {
            try
            {
                Bank bank = new Bank();
                //We cannot access the Amount Variable directly
                //bank.Amount = 50; //Compile Time Error
                //Console.WriteLine(bank.Amount); //Compile Time Error

                //Setting Positive Value
                bank.SetAmount(10);
                Console.WriteLine(bank.GetAmount());

                //Setting Negative Value
                bank.SetAmount(-150);
                Console.WriteLine(bank.GetAmount());
            }
            catch(Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
           
            Console.ReadKey();
        }
    }
}
```
* The biggest advantage of Encapsulation is Data Hiding.

**21. Data Hiding**
* Hide the internal data from outside the class.
* Data hiding or Information Hiding is a Process in which we hide internal data from outside the world. The purpose of data hiding is to protect the data from misuse by the outside world. Data hiding is also known as Data Encapsulation. Without the Encapsulation Principle, we cannot achieve data hiding.

**22. How can we Implement Data Hiding or Data Encapsulation**?
* By declaring the variables as private (to restrict their direct access from outside the class)
* By defining one pair of public setter and getter methods or properties to access private variables from outside the class.

**23. Abstraction:**
* Show only the necessary things.
* This type only shows the required information about the data and hides the unnecessary data.
* Abstraction is the method of hiding unnecessary details from the necessary ones. It is one of the main features of OOPs. 
* The process of representing the essential features without including the background details is called Abstraction.
* **For example** -  Consider a car. You only need to know how to run a car, and not how the wires are connected inside it. This is obtained using Abstraction
* **Real Time Example**
1. To take a real-time example, when we log in to any social networking site like Facebook, Twitter, LinkedIn, etc., we enter our user ID and password, and then we get logged in. Here, we don’t know how they are processing the data or what logic or algorithm they are using for login. This information is abstracted/hidden from us since they are not essential to us. This is basically what abstraction is.

2. Another real-time example is an ATM machine. We all use ATM machines for cash withdrawals, money transfers, retrieving min-statements, etc. in our daily lives. But we don’t know internally what things are happening inside an ATM machine when we insert an ATM card for performing different kinds of operations. Information like where the server is, where the database server is, what programming language they use to write the logic, how they are validating the data, how they are implementing logic for various kinds of operations, and what SQL statements get executed on the database when we perform any operations, all these things are hidden from us. What they provide as part of the ATM machine is services (cash withdrawal, money transfer, retrieving min-statement, etc), but how these services are implemented is abstracted to us.

3. Another real-world example of abstraction could be your TV remote. The remote has different functions like on/off, changing the channel, increasing/decreasing volume, etc. You can use these functionalities by just pressing the button. However, the internal mechanism of these functionalities is abstracted from us as those are not essential for us to know.

4. Another example of abstraction is when you send an SMS from your mobile, you only type the text and send the message. But you don’t know the internal processing or mechanism of the message delivery system. This is nothing but abstraction.

**24. What is Interface?
* An interface refers to a special type of class, which contains methods, but not their definition. Only the declaration of methods is allowed inside an interface. To use an interface, you cannot create objects. Instead, you need to implement that interface and define the methods for their implementation.

**25. What is an abstract class?
* An abstract class is a special class containing abstract methods. The significance of abstract class is that the abstract methods inside it are not implemented and only declared. So as a result, when a subclass inherits the abstract class and needs to use its abstract methods, they need to define and implement them.

**26. Advantages of Data Abstraction**
* Helps the user to avoid writing the low-level code
* Avoids code duplication and increases reusability.
* Can change the internal implementation of the class independently without affecting the user.
* Helps to increase the security of an application or program as only important details are provided to the user.
* It reduces the complexity as well as the redundancy of the code, therefore increasing the readability.

**27. How the Encapsulation is different from Abstraction? I think both are used to hide the unnecessary details? Then how they are different?**
* Encapsulation - Encapsulation mainly encapsulates the object and so hides the details as well as it binds the data. So Encapsulation = Hiding + Binding the data
* Abstraction - Abstraction is to ignore the unnecessary details and get the required details. So it also hides  the unnecessary details.

* Yes, Both Encapsulation and Abstraction do the same thing but with few differences.
* Encapsulation mainly encapsulates the object and so hides the details as well as it binds the data. 
* So Encapsulation = Hiding + Binding the data
* **How it hides the data? Real-time Example?**
* Take the example of n-Tier application where we have an additional layer called Business Objects. This layer contains all the entities with their properties. Take an entity name: Employee. This Employee will have the class name "EmployeeBO.cs" and contains the public properties like EmpId, EmpName, Sal etc.
* **Abstraction** is to ignore the unnecessary details and get the required details. So it also hides  the unnecessary details. How?
* Abstract class is the special type of class which can contain the abstract and concrete members. If we define 
* The member (Method/Property) as abstract, it must be overrides to the child class. We are not bothering here About the non-abstract or concrete members. Which is an unnecessary detail? If we ad an additional concrete Member in the abstract class, we need not to do anything in the child class. But if we add the abstract members, we must have to override it. So abstract doesn't care about the concrete members which are unnecessary for it and so it hides those details.

**28. What is the difference between Abstraction and Encapsulation.**
* The Encapsulation Principle is all about data hiding (or information hiding). On the other hand, the Abstraction Principle is all about detailed hiding (implementation hiding).
* Using the Encapsulation principle, we can protect our data, i.e., from outside the class, nobody can access the data directly. We are exposing the data through publicly exposed methods and properties. The advantage is that we can validate the data before storing and returning it. On the other hand, using the Abstraction Principle, we are exposing only the services so that the user can consume the services, but how the services/methods are implemented is hidden from the user. The user will never know how the method is implemented.

* Encapsulation is the biding and hiding of the data while Abstraction is to get the essential information from the raw data.
* e.g. Encapsulation
```
class Test
{
 private string _name;
 public string Name
 {
  set _name= value;
  return _name;
 }
}
```
* Here the _name is the private which is not accessible so hiding the data. All the data will be binded to the private variable as per the statement
* set _name= value;
```
This property will be accessed by the public member called Name.
So Binding and hiding means encapsulation.
Abstraction is done by using the abstract class where we can have abstract and non abstract members.
When ever we are having the abstract members, we need to implement it/override them in the child class to use them.
```
```
class MyBaseClass
{
 public abstract void Displaye();
}
class MyChildClass: MyBaseClass
{
 public override void Display()
 {
  // do something
 }
}
```
* Here the essential things is the abstract method which must be overridden. If we add any number of non-abstract method, the child class wont care. So Getting the essential information is Abstraction.

**29. What are access specifiers and what is their significance?
* Access specifiers, as the name suggests, are a special type of keywords, which are used to control or specify the accessibility of entities like classes, methods, etc. Some of the access specifiers or access modifiers include “private”, “public”, etc. These access specifiers also play a very vital role in achieving Encapsulation - one of the major features of OOPs

**30. What is an exception?**
* An exception can be considered as a special event, which is raised during the execution of a program at runtime, that brings the execution to a halt. The reason for the exception is mainly due to a position in the program, where the user wants to do something for which the program is not specified, like undesirable input.

**31. What is meant by exception handling?**
*No one wants its software to fail or crash. Exceptions are the major reason for software failure. The exceptions can be handled in the program beforehand and prevent the execution from stopping. This is known as exception handling.
So exception handling is the mechanism for identifying the undesirable states that the program can reach and specifying the desirable outcomes of such states.
*Try-catch is the most common method used for handling exceptions in the program.

**32. What is meant by Garbage Collection in OOPs world?**
* Object-oriented programming revolves around entities like objects. Each object consumes memory and there can be multiple objects of a class. So if these objects and their memories are not handled properly, then it might lead to certain memory-related errors and the system might fail.

* Garbage collection refers to this mechanism of handling the memory in the program. Through garbage collection, the unwanted memory is freed up by removing the objects that are no longer needed.

**33. Inheritance**
* Inheritance: Parent and Child Class relationships.
* If we have 1 class with some methods and now we want to creat the another class with some #new features and also want to inheritant the features from existing class it's call inheritance. then the old class which inheritent in new class called super class and new class will be called as child/sub class
#of that super class.
* The members defined in one class can be consumed by another class by establishing a parent/child relationship between the classes.
* **Implementation of Inheritance**
![image](https://github.com/DhrupalCS/Database/assets/138115821/a9e2df5d-9ce1-41d5-a4dc-a5f1acca95f7)

* A => Parent/ Base/ Superclass (all meaning the same; you can use any term)
* B => Child/ Derived/ Subclass (all meaning the same; you can use any term)

* the child class will consume all the members of the Parent class except the private members.

```
using System;
namespace InheritanceDemo
{
    class A
    {
        public void Method1()
        {
            Console.WriteLine("Method 1");
        }
        public void Method2()
        {
            Console.WriteLine("Method 2");
        }
    }
    class B : A
    {
        static void Main()
        {
            B obj = new B();
            obj.Method1();
            obj.Method2();
            Console.ReadKey();
        }
    }
}
```

**34. Types of Inheritance**
1. Single Inheritance
2. Multi-Level Inheritance
3. Hierarchical Inheritance
4. Hybrid Inheritance
5. Multiple Inheritance

![image](https://github.com/DhrupalCS/Database/assets/138115821/7be58c14-aaa1-4151-a95e-155986e038a1)

**35. Single Inheritance**
* When a class is inherited from a single base class then the inheritance is called single inheritance.

**36. Multi-Level Inheritance**
* When a derived class is created from another derived class, then such a type of inheritance is called Multilevel Inheritance.

**37. Hierarchical Inheritance**
* When more than one derived class is created from a single base class then it is called Hierarchical inheritance.

**38. Hybrid Inheritance**
* Hybrid Inheritance is implemented by combining more than one type of inheritance.

**39. Multiple Inheritance**
* When a derived class is created from more than one base class then such type of inheritance is called multiple inheritances.

**40. Hierarchical real example**

![image](https://github.com/DhrupalCS/Database/assets/138115821/8e79eb88-4840-45d9-8326-57ba9a42ecdb)

**41. Why we used Inheritance. What is the benefit of this.**
* Inheritance is a way to inherit the base class members to the child class so that we can save lot of memory.
* let's say, if you are already having some properties defined in the base class and then if you are inheriting this base class to the child class, the extra memory need not to be wasted to declare the base class members again. While inheriting, automatically they will be inherited.
* e.g.
```
class Mybase
{
 int i, j;
 float z;
}
class MyChild: Mybase
{
 // no need to declare again the above variables
 // as they will be automatically inherited.
}
```
* As we need not to declare the variables again in the child class, so we have saved here 4 + 4 + 8 = 16 bytes of memory for the child class.
Main usage of inheritance is 'Re-usability'. No need to declare variables, methods again.. If u want, then use them from base class. It reduce your code from complexity.

**42. Polymorphism**
* More than one form: An object can behave differently at different levels.
* The word “polymorphism” means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. A real-life example of polymorphism is a person who at the same time can have different characteristics. A man at the same time is a father, a husband, and an employee. So the same person exhibits different behavior in different situations. This is called polymorphism.

* Real Time Eg
![image](https://github.com/DhrupalCS/Database/assets/138115821/e1b5d997-dff9-4081-ba48-af417b46118a)

![image](https://github.com/DhrupalCS/Database/assets/138115821/d1cc7962-765a-4516-9ff4-2cc686dc3fe8)

* **Types of Polymorphism:**
* There are two types of polymorphism in C#. They are as follows:

1. Static Polymorphism / Compile-Time Polymorphism / Early Binding
2. Dynamic Polymorphism / Run-Time Polymorphism / Late Binding

![image](https://github.com/DhrupalCS/Database/assets/138115821/c5ebf541-eac7-4433-9be7-824118abbb2e)

1. Complie - Compile time polymorphism, also known as Static Polymorphism, refers to the type of Polymorphism that happens at compile time. What it means is that the compiler decides what shape or value has to be taken by the entity in the picture.
* The Compile Time polymorphism also called as the Overloading where we have the same method name with different behaviors. By implementing the multiple prototype of the same method, we can achieve the behavior of the Overloading.
* Also this behavior is valid only for a single class. It means we should have all the overloaded methods in the same class.

![image](https://github.com/DhrupalCS/Database/assets/138115821/58f3b7c0-fe88-4da6-b682-191fbbb916a1)


![image](https://github.com/DhrupalCS/Database/assets/138115821/e2a0800d-0e33-4f60-b105-c87f8fe8db09)


* **Operator Overloading** - Operator overloading is a compile-time polymorphism. For example, we can overload an operator ‘+’ in a class like String so that we can concatenate two strings by just using +. 


```
// In this program, we will see how multiple functions are created with the same name, 
// but the compiler decides which function to call easily at the compile time itself.
class CompileTimePolymorphism{
   // 1st method with name add
   public int add(int x, int y){ 
   return x+y;
   }
   // 2nd method with name add
   public int add(int x, int y, int z){
   return x+y+z;
   }
   // 3rd method with name add
   public int add(double x, int y){ 
   return (int)x+y;
   }
   // 4th method with name add
   public int add(int x, double y){ 
   return x+(int)y;
   }
}
class Test{
   public static void main(String[] args){
   CompileTimePolymorphism demo=new CompileTimePolymorphism();
   // In the below statement, the Compiler looks at the argument types and decides to call method 1
   System.out.println(demo.add(2,3));
   // Similarly, in the below statement, the compiler calls method 2
   System.out.println(demo.add(2,3,4));
   // Similarly, in the below statement, the compiler calls method 4
   System.out.println(demo.add(2,3.4));
   // Similarly, in the below statement, the compiler calls method 3
   System.out.println(demo.add(2.5,3)); 
   }
}
```

2. Run - Runtime polymorphism, also known as Dynamic Polymorphism, refers to the type of Polymorphism that happens at the run time. What it means is it can't be decided by the compiler. Therefore what shape or value has to be taken depends upon the execution. Hence the name Runtime Polymorphism.
* The Run time polymorphism also named as the Overriding. This concept works in between classes or multiple classes or parent child classes where the child class has to get the behavior of the base class by inheriting the base class.
* In this concept we generally have an abstract or virtual method in the base class and we override that method in the child class by using the override method.

![image](https://github.com/DhrupalCS/Database/assets/138115821/70b6db91-a566-43dd-8bb7-918fd4500186)

```
class AnyVehicle{
   public void move(){
   System.out.println(“Any vehicle should move!!”);
   }
}
class Bike extends AnyVehicle{
   public void move(){
   System.out.println(“Bike can move too!!”);
   }
}
class Test{
   public static void main(String[] args){
   AnyVehicle vehicle = new Bike();
   // In the above statement, as you can see, the object vehicle is of type AnyVehicle
   // But the output of the below statement will be “Bike can move too!!”, 
   // because the actual implementation of object ‘vehicle’ is decided during runtime vehicle.move();
   vehicle = new AnyVehicle();
   // Now, the output of the below statement will be “Any vehicle should move!!”, 
   vehicle.move();
   }
}
```

* So now we know the Compile Time polymorphism and Run Time polymorphism. The compile time polymorphism uses the concept of early binding and Run time polymorphism uses it as the late binding.
* In early binding, the runtime (CLR) gets the behavior in the compilation of the program. It means that the method behavior will get compiled before in the early binding.
* In Late binding, like Overriding, the behavior of the class and methods gets by the CLR when creating the object means at runtime. So, in the late binding the behavior of the class members identified by the CLR at runtime.
* **Now come to the next part of the question-which is good?**
* One can’t say about the answer of this question, there are the scenarios where the early binding is good. When you have lot of objects and in that case, the early binding behavior performs well. While the late binding will be good when we have less objects. Let’s say you want the dropdown list to be loaded when you click on it and not while the loading of the page. So in some scenario, it will be good if we have while load and it will not be good when you click.
* So it’s all depends on how you have implemented and the form structure.

**43. Why we used virtual keyword.**
* If we want to override the members of the base class, we can make them as virtual. The virtual members have the capability to override them in the child class. If they are not overridden, the base class implementation will be executed.
* It is not the mandatory to override the virtual class members.
```
class MybaseClass
{
 public virtual void Show()
 {
  Console.WriteLine("hey..I am in base class");
 }
}

class MyChild: MyBaseClass
{
 public override void Show()
 {
  Console.WriteLine("hey..I am in child class");
 }
}

The preference will be given to child class always.

public static void Main(string[] args)
{
 MyChild objChild = new MyChild();
 objChild.Show(); // child class method will be called.
}
```
* If a base class method needs to be overridden, it is defined using the keyword virtual (otherwise the sealed keyword is used to prevent overriding).

**43. If my base class does not have virtual keyword but both class have same method , parameter and return type. then what will happen. base class method will be called or only child class method will called. **
* By default the preference will be given to child class. The child class method will be called always. If you want to call the base class method, then you need to use the base keyword likebase.MethodName()

**44. Why we use Method Overloading**
* To reduce the memory and the good readability, we use the Overloading. This is the concept where we can have the same method name for similar work with different behavior.
Let's say we want to get the Database connection based on the provider name to connect with different databases, we can use the overloaded methods like:
```
public string GetConnectionString()
{
 // return default connection string
}
public string GetConnectionString(string provider)
{
 // return connection string based on provider name
}
```

**45. Why we use Method Overriding**
* Method overriding is the concept where we can use the same method in parent as well as in child class to reduce the memory and use the similar behavior. If we don't want to change the behavior, we need not to override it. So to make the changes in the behavior, we use the overriding.

**46. What is the need for OOPs?**
* There are many reasons why OOPs is mostly preferred, but the most important among them are: 
1. OOPs helps users to understand the software easily, although they don’t know the actual implementation.
2. With OOPs, the readability, understandability, and maintainability of the code increase multifold.
3. Even very big software can be easily written and managed easily using OOPs.

**47 What is meant by Structured Programming?**
* Structured Programming refers to the method of programming which consists of a completely structured control flow. Here structure refers to a block, which contains a set of rules, and has a definitive control flow, such as (if/then/else), (while and for), block structures, and subroutines.
* Nearly all programming paradigms include Structured programming, including the OOPs model.

**48. What are some advantages of using OOPs?**
* OOPs is very helpful in solving very complex level of problems.
* Highly complex programs can be created, handled, and maintained easily using object-oriented programming.
* OOPs, promote code reuse, thereby reducing redundancy.
* OOPs also helps to hide the unnecessary details with the help of Data Abstraction.
* OOPs, are based on a bottom-up approach, unlike the Structural programming paradigm, which uses a top-down approach.
* Polymorphism offers a lot of flexibility in OOPs.

**49. Why is OOPs so popular?**
* OOPs programming paradigm is considered as a better style of programming. Not only it helps in writing a complex piece of code easily, but it also allows users to handle and maintain them easily as well. Not only that, the main pillar of OOPs - Data Abstraction, Encapsulation, Inheritance, and Polymorphism, makes it easy for programmers to solve complex scenarios. As a result of these, OOPs is so popular.

**50. How much memory does a class occupy?**
* Classes do not consume any memory. They are just a blueprint based on which objects are created. Now when objects are created, they actually initialize the class members and methods and therefore consume memory.

**51. Is it always necessary to create objects from class?**
* No. An object is necessary to be created if the base class has non-static methods. But if the class has static methods, then objects don’t need to be created. You can call the class method directly in this case, using the class name.

**52. Are there any limitations of Inheritance?
* Yes, with more powers comes more complications. Inheritance is a very powerful feature in OOPs, but it has some limitations too. Inheritance needs more time to process, as it needs to navigate through multiple classes for its implementation. Also, the classes involved in Inheritance - the base class and the child class, are very tightly coupled together. So if one needs to make some changes, they might need to do nested changes in both classes. Inheritance might be complex for implementation, as well. So if not correctly implemented, this might lead to unexpected errors or incorrect outputs.

**53. What is the difference between overloading and overriding?**
* Overloading is a compile-time polymorphism feature in which an entity has multiple implementations with the same name. For example, Method overloading and Operator overloading.

* Whereas Overriding is a runtime polymorphism feature in which an entity has the same name, but its implementation changes during execution. For example, Method overriding.
Image

**54. How is data abstraction accomplished?**
* Data abstraction is accomplished with the help of abstract methods or abstract classes

**55. How is an abstract class different from an interface?
* Interface and abstract classes both are special types of classes that contain only the methods declaration and not their implementation. But the interface is entirely different from an abstract class. The main difference between the two is that when an interface is implemented, the subclass must define all its methods and provide its implementation. Whereas in object-oriented programming, when a subclass inherits from an abstract class with abstract methods, the subclass is generally required to provide concrete implementations for all of those abstract methods in the abstract class unless the subclass itself is declared as abstract.

* Also, an abstract class can contain abstract methods as well as non-abstract methods

**56. 