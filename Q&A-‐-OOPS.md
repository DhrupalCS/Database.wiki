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

**16. Static vs Non-Static Conatructor**
* Static constructors are implicitly called whereas non-static constructors are explicitly called.

17. What is Destructor?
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
* **Data binding**: Encapsulation is the process of binding the data members and the methods together as a whole, as a class.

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

**23. Abstraction: **
* Show only the necessary things.
* This type only shows the required information about the data and hides the unnecessary data.
* Abstraction is the method of hiding unnecessary details from the necessary ones. It is one of the main features of OOPs. 
* **For example** -  Consider a car. You only need to know how to run a car, and not how the wires are connected inside it. This is obtained using Abstraction

**24. Advantages of Data Abstraction**
* Helps the user to avoid writing the low-level code
* Avoids code duplication and increases reusability.
* Can change the internal implementation of the class independently without affecting the user.
* Helps to increase the security of an application or program as only important details are provided to the user.
* It reduces the complexity as well as the redundancy of the code, therefore increasing the readability.

**25. How the Encapsulation is different from Abstraction? I think both are used to hide the unnecessary details? Then how they are different?**
* Encapsulation - Encapsulation mainly encapsulates the object and so hides the details as well as it binds the data. So Encapsulation = Hiding + Binding the data
* Abstraction - Abstraction is to ignore the unnecessary details and get the required details. So it also hides  the unnecessary details.

* Yes, Both Encapsulation and Abstraction do the same thing but with few differences.
* Encapsulation mainly encapsulates the object and so hides the details as well as it binds the data. 
* So Encapsulation = Hiding + Binding the data
* **How it hides the data? Real-time Example?**
* Take the example of n-Tier application where we have an additional layer called Business Objects. This layer contains all the entities with their properties. Take an entity name: Employee. This Employee will have the class name "EmployeeBO.cs" and contains the public properties like EmpId, EmpName, Sal etc.
* **EmployeeBO.cs**

![image](https://github.com/DhrupalCS/Database/assets/138115821/72e901c1-9a8c-46e1-ba98-2512d51ce6a7)

* So this is the presentation of one property in the Business object class. Now wherever we want this attribute, We just need to create the object of this class and set/get the value of EmpId as:
```
// set the EmpId
EmployeeBo objEmployeeBO = new EmployeeBO();
objEmployeeBO.EmpId = 101;
    
// get the EmpId
int empId = objEmployeeBO.EmpID;
```
* **Now the question is where its setting or getting the value?**
* EmpId is the public property in the EmployeeBO class and contain no value. Only _empId contains the value which is private and so it is not accessible. So binding of the data happens to the EmpId through _empID and hiding happends through _empId which is private. The Data is accessed through the Public property while the actual data is in private variable. So binding + hiding using Encapsulation.
     
* **Abstraction** is to ignore the unnecessary details and get the required details. So it also hides  the unnecessary details. How?
* Abstract class is the special type of class which can contain the abstract and concrete members. If we define 
* The member (Method/Property) as abstract, it must be overrides to the child class. We are not bothering here About the non-abstract or concrete members. Which is an unnecessary detail? If we ad an additional concrete Member in the abstract class, we need not to do anything in the child class. But if we add the abstract members, we must have to override it. So abstract doesn't care about the concrete members which are unnecessary for it and so it hides those details.

**26. What is the difference between Abstraction and Encapsulation.**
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

27. 