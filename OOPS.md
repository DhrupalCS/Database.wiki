# OOPS

*  Object-oriented programming, commonly known as OOPs, is a technique, not a technology. It means it doesn’t provide any syntaxes or APIs; instead, it provides suggestions to design and develop objects in programming languages.

1. What are the Problems of Functional Programming?
2. How can we Overcome the Functional Programming Problem?
3. What Is Object-Oriented Programming in C#?
4. What are the OOP principles?
5. Why do we need Object Oriented Programming in C#?
6. Why do we need real-world objects in a Project?
7. What types of programming languages come under the OOP system?
8. Advantages and Disadvantages of Object-Oriented Programming in C#


*******
### How do we Develop Applications?
* Object-Oriented Programming is a strategy that provides some principles for developing applications or software. It is a methodology. Like OOPs, other methodologies exist, such as Structured Programming, Procedural Programming, or Modular Programming. But nowadays, one of the well-known and famous styles is Object Orientation, i.e., Object-Oriented Programming.

* Nowadays, almost all the latest programming languages support object orientation. This object orientation is more related to the designing of software, and this deals with the internal design of the software, not the external design. So, it is nowhere related to the users of the software. It is related to the programmers who are working on developing software.

* With the help of Object Orientation, application development or programming becomes more and more systematic, and we can follow engineering procedures to develop software. Like in other engineering, how a product is developed, in the same way, a software product is developed by adopting object orientation.

* If we talk a little bit about other engineering, like a civil engineer constructing a building, then first of all, he/she will make a plan or design. While making a design or plan, they may have many options, but they will select and finalize one of the designs. Then, they will start constructing once it is finalized as a blueprint on paper. In the same way, an electronic engineer, when manufacturing any device, will come up with some design that is the circuit design of that device on paper. And once that design or blueprint is finalized, he will start manufacturing the device.

* So, the Object Orientation all depends on how we see the internal system or understand the internal system. So, if you understand the system ideally and if your perspective is very clear, you can develop a better system.

### Object-Oriented vs Modular Programming

* Now, I will explain to you Object Orientation by comparing it with Modular Programming. The reason is that people who came to learn C# already know the C language. The C programming language supports Modular or Procedural Programming. Based on that, I can give you an idea of how object orientation differs from modular programming. Let us compare Object-Oriented vs Modular Programming through some examples.

* So first, we are taking an example of a bank. If you’re developing an application for a bank using modular programming, how do you see the system, how do you see the workings of a bank, and what will be your design? That depends on how you understand it and how you see the system. So, let us see how we look at the bank system using modular programming.

* In a bank, you can open an account, you can deposit an amount, you can withdraw an amount, you can check your account balance, or you can also apply for a loan, and so on. So, these are the things that you can do at the bank.

* So, Opening an Account, Depositing Money, Withdrawing Money, Checking Your Balance, and Applying For a Loan are functions. All these are nothing but functions. And you can do the specific operations by calling that specific function. So, if you’re developing software for a bank, it is nothing but a collection of functions. So, the bank application will be based on these functions, and the user of the bank application will be utilizing these functions to perform his required task. So, you will develop software as a set of functions in Modular Programming.

* Now, for Object Orientation, we would take some different examples. The government provides many services like electric, water supply, education, and transport, and even the government can have banks. So, these are the different departments of a government. Now, what can you do in the electric department as a user? You can apply for a new connection, you can close your connection if you have extra connections, or you can make a bill payment. What are these? These are functions belonging to the Electric Department.

* Now, in the same way, the bank is also there. The same functions like account opening, deposit, withdraw, check balance, apply for a loan, etc., are also there. These are functions belonging to the Bank.

* What do we call these? We call them objects. So, the complete system for the government or a complete software for a government is a collection of objects. Now, each object has its relevant functions. So, complete software is a collection of objects containing functions and data related to those functions.

* In Modular Programming, the system was a collection of functions. So, if you compare them now, in modular programming, we are looking at the very close level, and in object-oriented programming, we are looking at a little far away level.

### Why Object Orientation?

* Let us talk about a manufacturing firm which manufactures cars or vehicles. If you look at that manufacturing farm, then it may be working in the form of departments like one is an inventory department that maintains the stock of raw materials and one is manufacturing, which is the production work that they do, and one department will be looking at sales and one department is looking at marketing. One is about payroll, and one is for accounts, and so on. So, there may be many departments.

* Suppose you are developing software only for payroll or inventory purposes. In that case, you may look at the system just like a modular approach, and in that, you can find functions like placing an order and checking the item in stock. These types of things can have a set of functions so that you can develop the software only for the inventory system as a collection of functions. Still, when developing software for the entire organization, you must see things in objects.

* So, the inventory item is an object, an employee is an object, an account is an object, and a product manufacturer is an object. The machines used for production are an object. So, all these things are objects. Here, you need to see things in the form of objects and define their data and the functions that they’re performing. We are looking at the system at a higher level. So, we can adopt object orientation.

### What are the Problems of Modular Programming?

* Modular programming has the following problems.

1. Reusability
2. Extensibility
3. Simplicity
4. Maintainability

![Screenshot 2024-03-04 173035](https://github.com/DhrupalCS/Database/assets/138115821/edff174f-821d-4bdf-b11d-6ffd6cc22c42)

**Reusability**:  In Modular Programming, we must write the same code or logic at multiple places, increasing code duplication. Later, if we want to change the logic, we must change it everywhere.

**Extensibility**: It is not possible in modular programming to extend the features of a function. Suppose you have a function and you want to extend it with some additional features; then it is not possible. You have to create an entirely new function and then change the function as per your requirement.

**Simplicity**: As extensibility and reusability are impossible in Modular Programming, we usually end up with many functions and scattered code.

**Maintainability**: As we don’t have Reusability, Extensibility, and Simplicity in modular Programming, it is very difficult to manage and maintain the application code.

### How Can We Overcome Modular Programming Problems?

* We can overcome the modular programming problems (Reusability, Extensibility, Simplicity, and Maintainability) using Object-Oriented Programming. OOPs provide some principles, and using those principles, we can overcome Modular Programming Problems.

### What Is Object-Oriented Programming?

* Let us understand Object-Oriented Programming, i.e., OOP concepts using C#. Object-oriented programming (OOPs) in C# is a design approach where we think in terms of real-world objects rather than functions or methods. Unlike procedural programming language, in OOPs, programs are organized around objects and data rather than action and logic. Please have a look at the following diagram to understand this better.

![Screenshot 2024-03-04 173805](https://github.com/DhrupalCS/Database/assets/138115821/9905fa3d-9b28-49f6-bfbb-a6dee6073c59)

**Reusability**:
* To address reusability, object-oriented programming provides something called Classes and Objects. So, rather than copy-pasting the same code repeatedly in different places, you can create a class and make an instance of the class, which is called an object, and reuse it whenever you want.

**Extensibility**:
* Suppose you have a function and want to extend it with some new features that were impossible with functional programming. You have to create an entirely new function and then change the whole function to whatever you want. OOPs, this problem is addressed using concepts called Inheritance, Aggregation, and Composition. In our upcoming article, we will discuss all these concepts in detail.

**Simplicity**:
* Because we don’t have extensibility and reusability in modular programming, we end up with lots of functions and scattered code, and from anywhere we can access the functions, security is less. In OOPs, this problem is addressed using Abstraction, Encapsulation, and Polymorphism concepts.

**Maintainability**:
* As OOPs address Reusability, Extensibility, and Simplicity, we have good, maintainable, and clean code, increasing the application’s maintainability.

### What are the OOPs Principles or OOPs Concepts in C#?

* OOPs provide 4 principles. They are

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

* **Note**: Don’t consider Class and Objects as OOPs principle. We use classes and objects to implement OOP Principles.

### Why do we need Object-Oriented Programming (OOPs) in C#?

* We need real-world objects in a project because real-world objects are part of our business. As we are developing applications (software) for automating the business, we must create business-related real-world objects in the project.

* For example, to automate the Bank business, we must create real-world objects like Customers, Managers, Clerks, Office Assistants, Marketing Executives, Computers, Printers, Chairs, tables, etc. So, along with the Bank object, we must also create all the above objects because, without all the above objects, we cannot run a Bank business. Technically, we call the above objects business objects.

### What types of programming languages come under the OOP system?

* The programming languages that implement all the four principles provided by OOPs are called object-oriented programming languages, for example, Java, C#, C++, etc.

### Advantages of OOP in C#:

* Here’s a summary of the key advantages and disadvantages of using OOP concepts in C#:

**Modularity**: OOP promotes modular code by encapsulating data and behavior within classes. This makes managing and maintaining large codebases easier since you can work on individual classes independently.

**Code Reusability**: Inheritance allows you to create new classes by reusing existing ones (base classes). This reduces code duplication and promotes a “write once, use many times” approach.

**Abstraction**: OOP allows you to create abstract classes and interfaces that define a contract without providing implementation details. Abstraction simplifies complex systems by hiding unnecessary details.

**Polymorphism**: Polymorphism enables you to write code that can work with objects of different classes through a common interface or base class. This 
flexibility simplifies code and allows for extensibility.

**Encapsulation**: Encapsulation restricts access to the internal state of objects, promoting data integrity and security. You can control access to fields and methods using access modifiers like public, private, protected, and internal.

**Maintenance and Debugging**: OOP’s modular and organized structure makes debugging and maintaining code easier. Changes in one class typically have limited impact on other parts of the code.

**Scalability**: OOP principles can help create scalable and extensible software systems. New features can often be added by creating new classes and extending existing ones without modifying the existing code.

**Readability**: OOP promotes code that is more human-readable and self-explanatory. Classes and objects map closely to real-world entities and interactions, making it easier for developers to understand the code’s purpose.

### Points to Remember:

* Object-oriented programming Principles or OOP Concepts in C# are design principles that suggest how we should develop a program so that we can reuse it from other layers of the project effectively and with high scalability.

* Scalability means we have to develop the project in such a way that it should accept future changes without making major changes to the project. Small changes also should be accepted from external files like properties files, XML files, etc. Scalability is achieved by developing classes by integrating them in a loosely coupled way.

* We should develop the project with scalability as there will be business growth. Due to the business growth, we must add required changes to the project with minimal modifications.

* As a developer, we must remember that in the initial stage of business, the customer never makes a significant investment. As the business grows, customers increase investment according to the growing requirements added to the projects. To add those new requirements, we should not design the project entirely.

* So, we must strictly design the project by following OOP principles, even though they are not needed at the initial stage, but for accepting future changes.

###  Class and Objects in C#

1. Class and Objects from Layman’s Point of View.
2. Class and Objects from Programming Language Point of View.
3. How can we create a Class and Object in C#?
4. Difference between Class and Objects in C#
5. Types of classes in C#

### Class and Objects from Layman’s Point of View

* Most people will say that everything that you can see and touch in the world is an object and there is a class for it. So let us understand what it means. Classes come from classification. If you take anything in the world you can say that this belongs to so-and-so class. If you take a group of students at a college then you can say that these students belong to computer science, and this is a class of computer science and these students belong to electronics and this is the class of electronics.

* So, here, we are classifying based on the subject or the course they are going through. It means that classification is based on the criteria that we are adopting.

* So, classification is done based on some criteria or the common things that you can find in them. We define classes in our daily life. Any 4-wheeler vehicle in which there is a driver and some people are sitting at the back or beside the driver, then we say it’s a car. So, this is the classification depending on the property we are defining. So, based on the properties we can define whether it is a truck or it is a car and both are vehicles again, so the vehicle is again a class.

* If we take examples of human beings, it is a class. There’s a class human and you are an object of human being class. The BMW is a car and Toyota is also a car. These are the objects of class cars. So, class is a definition and objects are instances.

* Some companies provide housing facilities for their employees. They will have some cargo or apartments or independent houses. All the apartments will be similar because they follow the same design. So, design is one and there are the houses or the apartments or the flats that are based on the design. This design is nothing but class and the houses created with the help of that design are objects.

* Design is nothing but the blueprint of the house object. So, the house will be having all those things that are defined in the design plan or in the blueprint.

* So, every engineer does some paperwork or designing work, and based on that design the manufacturing is done. When you make a product, that product will be having all those things that are there in the design and you can then make many products based on that design.

* A car company will design a new car. Then they will manufacture many cars based on that design. So, all those cars are objects and the design that the company is holding with them is a class. In the same way, we also want to write a class and create objects in our program.

### Class and Objects from Programming Language Point of View

* Here we are going to understand the class and objects from the C# programming language point of view. But this is also applicable to any object-oriented programming language like java and C++.

**Class:**
* A class is simply a user-defined data type that represents both state and behavior. The state represents the properties and behavior is the action that objects can perform. In other words, we can say that a class is the blueprint/plan/template that describes the details of an object. A class is a blueprint from which the individual objects are created. In C#, a Class is composed of three things i.e. a name, attributes, and operations.

**Objects:**
* It is an instance of a class. A class is brought live by creating objects. An object can be considered as a thing that can perform activities. The set of activities that the object performs defines the object’s behavior. All the members of a class can be accessed through the object. To access the class members, we need to use the dot (.) operator. The dot operator links the name of an object with the name of a member of a class.

### How can we create a Class and Object in C#?

* Let us understand how to create class and object in C#. In order to understand this, please have a look at the following image. As you can see in the below image, a class definition starts with the keyword class followed by the class name (here the class name is Calculator), and the class body is enclosed by a pair of curly braces. As part of the class body, you define class members (properties, methods, variables, etc.). Here as part of the body, we define one method called CalculateSum. The class Calculator is just a template. In order to use this class or template, you need an object. As you can see in the second part of the image, we create an object of the class Calculator using the new keyword. And then store the object reference on the variable calObject which is of type Calculator. Now, using this calObject object we can access the class members using a dot.


![Screenshot 2024-03-06 202624](https://github.com/DhrupalCS/Database/assets/138115821/1dfe32a3-ba88-4c20-9b3e-e62a6f1a40be)

* So, the point that you need to remember is, to create a class you need to use the class keyword while if you want to create an object of a class then you need to use the new keyword. Once you create the object then you can access the class members using the object.

**The complete example code is given below**

![Screenshot 2024-03-07 121015](https://github.com/DhrupalCS/Database/assets/138115821/a6cedc49-3a51-4ba9-a50f-db246b182548)

### Difference between Class and Objects in C#

* Many programmers or developers still get confused by the difference between class and object. As we already discussed, in object-oriented programming, a Class is a template or blueprint for creating Objects, and every Object in C# must belong to a Class. Please have a look at the following diagram to understand the difference between them.

![Screenshot 2024-03-07 121146](https://github.com/DhrupalCS/Database/assets/138115821/9eb64500-dd8b-46ff-a84f-e4d7b9ea6095)

* As you can see in the above image, here we have one class called “Employee”. All the Employees have some properties such as employee id, name, salary, gender, department, etc. These properties are nothing but the attributes (properties or fields) of the Employee class.

* If required you can also add some methods (functions) that are common to all Employees such as InsertData and DisplayData to insert and display the Employee Data.

* So, the idea is that the template or blueprint of the Employee is not going to change. Each and every Object is going to build from the same template (Class) and therefore contains the same set of methods and properties. Here, all Objects share the same template but maintain a separate copy of the member data (Properties or fields).

* For example: If we create two employees, let’s say Emp1 and Emp2, then both Emp1 and Emp2 are Employees, so they can be classified as belonging to the Employee class. Both have the same methods (InsertData and DisplayData) but are different in models (properties or fields).

### Types of Classes in C#:

* Please have a look at the following image.

![Screenshot 2024-03-07 121343](https://github.com/DhrupalCS/Database/assets/138115821/aa89d765-5ce7-4e4a-aa19-be9551a83e24)

* In C# we have the below types of classes

1. Abstract Class
2. Concrete class
3. Sealed Class
4. Partial Class
5. Static Class

### Constructors

* Object-oriented programming is all about writing code inside a class. A class is a collection of members like fields, methods, constructors, etc. Inside a class one of the most important members present is called Constructor.

### What is a Constructor in C#?
* It is a special method present inside a class responsible for initializing the variables of that class.

* Constructor is an operation that creates an object and/or initializes its state. 

* Constructor is a method used to initialize the state of an object, and it gets invoked at the time of object creation. 

* Rules for constructor are:
1. Constructor Name should be same as class name.
2. Constructor must have no return type.
3. Automatically call when object of class is created 
4. Used to initialize the members of class 

* The name of the constructor method is exactly the same name as the class in which it was present. You cannot change the name. If your class name is Employee, then the name of the constructor method is going to be Employee, and if your class name is Student, then the constrictor name is also going to be Student.

* The constructor method does not return any value. That means it is a non-value returning method. Generally, methods are of two types i.e. value returning and non-value returning and constructors are purely non-value returning. That is, they never return any value.

### Example to Understand Constructor in C#
* Each and every class requires this constructor if we want to create the instance of the class. If we don’t have a constructor, then we cannot create an instance of the class. At this point, you have one doubt, earlier we defined many classes but we never used a constructor, but still, we are able to create the instance of the class, how? Let us clarify this doubt. Suppose, we have a class as follows:

![Screenshot 2024-03-07 192312](https://github.com/DhrupalCS/Database/assets/138115821/ad934be7-7f3a-4390-88d3-3d0597503dba)

* Then, we create an instance of the above Test class somewhere in our application as follows:

**Test obj = new Test();**

* Is the above statement valid? Yes, it is valid. The reason is that it is the responsibility of a programmer to define a constructor under his class and if he/she fails to do, on behalf of the programmer an implicit constructor gets defined in that class by the compiler. For a better understanding, please have a look at the below diagram which shows the code before and after compilation.

![Screenshot 2024-03-07 192429](https://github.com/DhrupalCS/Database/assets/138115821/d41362e3-2f5e-46a4-94a3-ce30d036ecbe)

* You can see here that after compilation, the compiler adds the public constructor to the class and initializes the variable and this is the responsibility of a constructor i.e. initializing the variables of that class. Here, it is initializing the variable with 0. If a class variable is initialized implicitly means that is done by a constructor.

* Every variable we declared inside a class and every field we declared inside a class has a default value. All numeric types are initialized with 0, Boolean types initialized with false, and string and object types initialized with null. For a better understanding, please have a look at the below image.

![Screenshot 2024-03-07 192609](https://github.com/DhrupalCS/Database/assets/138115821/4a34a56e-2310-49d2-94c4-9f73c06b57b2)

* Like this, the initialization is performed for each and all variables present in the class and this is the responsibility of the constructor. That is why a constructor is very important for us inside a class.

* We are not assigning a value, but a value is coming there means someone has assigned the value to these variables. So, who is going to do that? The constructor is going to do that. And this constructor is not defined by us. Then who defined this constructor? The compiler defined this constructor for us. And we call this an Implicit Constructor. And if we defined the same thing, then it is called an explicit constructor.

### Points to Remember while working with Constructors in C#:

* Implicitly Defined Constructors are parameter less and these constructors are also known as Default Constructors. This is because they are used to initialize the variables with default values.
* Implicitly Defined Constructors are public. If you see in our example, we define the class Test with a default access specifier but the constructor is public which is generated by the compiler.
* We can also define a constructor under the class and if we define it, we can call it an Explicit Constructor and an Explicit Constructor can be parameter less and parameterized also.

### Example to Understand Implicitly Constructor in C#:

* In the below example, we are creating a class with three variables and in the class, we have not defined any constructor explicitly. So, here compiler will provide the implicit constructor and will initialize the variables with the default value. Then from the Main method, we create an instance of the class and print the values of the variables and it should print the default values based on the variable type. For example, for int, the default value is 0, for bool the default value is false, and for string or object the default is null. And this default initialization is done by the implicit constructor which is given by the compiler.

![image](https://github.com/DhrupalCS/Database/assets/138115821/4175f85c-3df7-42bb-8c93-a4e55fecd69d)

![image](https://github.com/DhrupalCS/Database/assets/138115821/86d07409-5903-43b6-89c3-dd9ea26c1c68)

### How to Define the Constructor Explicitly in C#?
* We can also define the constructor explicitly in C#. The following is the explicit constructor syntax.

![image](https://github.com/DhrupalCS/Database/assets/138115821/924d816e-ad7f-4356-a238-38f0a8a16cec)

* Whenever we are creating an instance, there will be a call to the class constructor. For a better understanding, please have a look at the below example. Here, we defined one parameter less constructor explicitly, and then from the Main method, we create an instance. When we create the instance, it will make a call to the constructor, and the statements written inside the constructor will be executed. In this case, it will execute the print statement in the console.

![image](https://github.com/DhrupalCS/Database/assets/138115821/3b1f55ac-bdc7-484a-a452-4e3a09c98a31)

* One more important point that you need to remember is, how many instances you created, and that many times the constructor is called for us. Let us prove this. Please modify the example code as follows. Here, I am creating the instance four times and it should and must call the constructor 4 times and we should see the print statement four times in the console window.

![image](https://github.com/DhrupalCS/Database/assets/138115821/99040a22-2d12-4391-a85e-d9e5f8516ca5)

### We should not use the word Implicitly while calling the constructor in C#, why?
* See, if we are not defining any constructor explicitly, then the compiler will provide the constructor which is called Implicitly Constructor. See, the following example. If you move the mouse pointer over the Test class, then you will see the following. Here, Test is a class present under the ConsructorDemo namespace.

![image](https://github.com/DhrupalCS/Database/assets/138115821/ad46c5c1-d8ff-4b75-b06e-348b2df75012)

* Now, move the mouse pointer to Test() as shown in the below image. Here, the first Test is the class name and the second Test() is the constructor. That means we are calling the constructor explicitly.

![image](https://github.com/DhrupalCS/Database/assets/138115821/cd8ffb29-8952-47cd-8600-5a3ec89d76f9)

* Here, we are explicitly making a call to the constructor and when we call the constructor, the implicit constructor which is provided by the compiler is called and will initialize the variables.

* Now coming to the ExplicitConstructor example, we are also doing the same thing. Please have a look at the below example. If you move the mouse pointer over the ExplicitConstructor class, then you will see the following. Here, ExplicitConstructor is a class present under the ConsructorDemo namespace.

![image](https://github.com/DhrupalCS/Database/assets/138115821/3ea6b004-0ece-433a-8014-c266106eaf05)

* Now, move the mouse pointer to ExplicitConstructor() as shown in the below image. Here, the first ExplicitConstructor is the class name and the second ExplicitConstructor() is the constructor. That means we are calling the constructor explicitly.

![image](https://github.com/DhrupalCS/Database/assets/138115821/dae62638-61fb-469d-a054-34eeac35d56d)

* Here, we are explicitly making a call to the constructor and when we call the constructor, the explicit constructor which is provided by us is called and will initialize the variables. So, here you might be confused with terms. Defining and calling.

### Defining and Calling Constructor in C#:

* **Defining**: Defining a constructor means implementing a constructor in your class. Defining can be two types i.e. Implicit and Explicit. Implicit means the compiler will define the constructor. Explicit means we as a programmer define the constructor. The following code shows defining a constructor explicitly.

![image](https://github.com/DhrupalCS/Database/assets/138115821/ac3ccb47-4449-4908-835a-42f276d897e9)

* **Calling**: Whenever we are creating the instance, we are calling the constructor. Calling is Explicit. We should only call. There is no implicit call to the constructor. For a better understanding, please have a look at the below code.

![image](https://github.com/DhrupalCS/Database/assets/138115821/b0656a62-b83e-46b0-83df-d64807d51aa6)

* The calling should be done explicitly by us. That may be an implicit or explicit constructor but calling the constructor should be explicit.

### Types of Constructors

