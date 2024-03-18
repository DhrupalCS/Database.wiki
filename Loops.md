**1. Variables**
* Variables are containers for storing data values, like numbers and characters.

**2. Datatype**
* The data type specifies the size and type of information the variable will store.

**3. Operators**
* Operators are used to perform operations on variables and values.
![image](https://github.com/DhrupalCS/Database/assets/138115821/b03d5499-4f0b-4aa6-82e7-e7bf76737d0d)

**4. Loops**
* Looping statements are used to repeat a task multiple times.
* Looping in programming languages is a feature that facilitates the execution of a set of instructions repeatedly while some condition evaluates to true.
* Loops can execute a block of code as long as a specified condition is reached.
* Loops are handy because they save time, reduce errors, and they make code more readable.

**5. Why do we need looping?**
* The basic purpose of the loop is code repetition. So, whenever the repetitions are required, then in place of writing the statements, again and again, we need to go for looping.

**6. Flowchart of Loop**
![image](https://github.com/DhrupalCS/Database/assets/138115821/f5b6a669-5f82-4dd9-959e-5305e0de8cf4)

**7. Types of Loops**
1. For loop
2. For Each Loop
3. While loop
4. Do while loop


**How to print 1 to 10 using loop**
* for(int i=1;i<=10;i++)
{
print i;
}

**6. Realtime Example:**

* This type of thing we do commonly in our daily life repeatedly. We perform some steps like you have a coffee and you have to add some sugar in that. So, you’ll put some sugar and check it. If it’s not sweet yet then we will put some more sugar and check again. If it is sufficiently sweet then you will stop adding the sugar. So, this is a repeating procedure.

* Let us take one more example. You are walking towards your home. If you have not reached home then take a step walk and then walk and check, have you reached home? No, then take one or more steps and check again. If yes, stop walking, and if no, you will be going on taking steps. 

**7. Loops are mainly divided into two categories:**

* **Entry Controlled Loops:** The loops in which the condition to be tested is present at beginning of the loop body are known as Entry Controlled Loops. Examples of Entry Controlled Loops are while loop and for loop.
* **Exit Controlled Loops:** The loops in which the testing condition is present at the end of the loop body are termed Exit Controlled Loops. An example of Exit Controlled Loop is the do-while loop. In Exit Controlled Loops, the loop body will be evaluated at least one time as the testing condition is present at the end of the loop body.

**8. While Loop**
* The while loop loops through a block of code as long as a specified condition is true:
* ![image](https://github.com/DhrupalCS/Database/assets/138115821/121d1146-14db-4844-938e-b65c36610fc6)

* ** 1 2 3 4 5 6 7 8 9 10**
```
using System;
namespace ControlFlowDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 1;
            while (x <= 10)
            {
                Console.WriteLine("Value of x:" + x);
                x++;
            }
            Console.ReadKey();
        }
    }
}
```

* **2 4 6 8 10**
```
using System;
namespace ControlFlowDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            int i, n;
            Console.Write("Enter a Number : ");
            n = Convert.ToInt32(Console.ReadLine());
            i = 2;
            while (i <= n)
            {
                Console.Write($"{i} ");
                i = i + 2;
            }

            Console.ReadKey();
        }
    }
}
```

* **Fibonacci** - 0 1 1 2 3 5 8 12 
```
int i=0,j=1,k;
			Console.WriteLine($"{i}");
			Console.WriteLine($"{j}");

			k=i+j;
			while(k<=200)
			{
			  			Console.WriteLine($"{k}");
			  			i=j;
			  			j=k;
			  			k=i+j;

			}
```

```
using System;
namespace ControlFlowDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            int i, n, j, k;
            Console.Write("Enter a Number : ");
            n = Convert.ToInt32(Console.ReadLine());
            i = 0;
            j = 1;
            Console.Write($"{i} {j}");
           
            k = i + j;
            while (k <= n)
            {
                Console.Write($" {k}");
                
                i = j;
                j = k;
                k = i + j;
            }

            Console.ReadKey();
        }
    }
}
```

* **For Loop**
* When you know exactly how many times you want to loop through a block of code, use the for loop instead of a while loop:




