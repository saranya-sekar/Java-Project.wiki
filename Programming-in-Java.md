# Building Java Applications

Consider the following few codes as the first Java Application for you :

'''

### Illustration  2.1			//      Hello Java Application      //

class helloworld {

	public static void main(String args[]){

	System.out.println("Hello, World!");

	System.out.println("Hi...."+" Debasis");

	}

}

'''

### Illustration 2.2 			 

//   TestArray.java               

class TestArray{  

   public static void main(String args[]){

       int b[]= {10, 20, 30, 40, 50};      //Initialization

      //Traversing array  

      for (int i=0; i < a.length; i++){    //length is the property of array  

         System.out.print(a[i]+" ");  

      }

	  System.out.println();

      // Average calculation

      float sum = 0, avg;

      for(int i=0; i < a.length;i++)    //Calculating the sum of the numbers  

         sum += a[i];  

      avg = sum/a.length;

      System.out.println("Average = " + avg);  

   }

}  

**OUTPUT:**

10 20 30 40 50

Average = 30.0	

### Illustration 2.3			 

```
//   a3DArray.java               
class a3DArray {
      public static void main(String args[]) {
	
	int my3DArray [ ][ ][ ] = new int [3][4][5];
	
	int i, j, k;
	for(i=0; i<3; i++)
	      for(j=0; j<4; j++)
	              for(k=0; k<5; k++)
		               my3DArray[i][j][k] = i * j * k;
		   
		   
	for(i=0; i<3; i++) {
	      for(j=0; j<4; j++) {
	             for(k=0; k<5; k++)
		      System.out.print(my3DArray[i][j][k] + " ");
		      System.out.println();
                 }
                  System.out.println();
          }
     }
}
```	

**OUTPUT:**

```
0 0 0 0 0 
0 0 0 0 0 
0 0 0 0 0 
0 0 0 0 0 

0 0 0 0 0 
0 1 2 3 4 
0 2 4 6 8 
0 3 6 9 12 

0 0 0 0 0 
0 2 4 6 8 
0 4 8 12 16 
0 6 12 18 24
```

### Illustration 2.4			 

```
// A Java program to demonstrate working of print() and println() together  
// Edit Demonstration_41.java

class Demonstration_41
{
    public static void main(String[] args) {
    	int x=555;
    	System.out.println("1. println ");
    	System.out.println("2. println ");
    	
    	System.out.print("1. print ");
		System.out.print("\n");
    	System.out.print("2. print "+ "3. Print "+ " " +x);
    }
}
```

**OUTPUT:**

```
1. println 
2. println 
1. print 
2. print 3. Print  555
```

### Illustration 2.5			 

```
// A Java program to demonstrate working of printf() in Java 
// Edit Demonstration_42.java


class Demonstration_42

{ 
  public static void main(String args[]) 
  { 
    int x = 100; 
    System.out.printf("Printing simple integer: x = %d\n", x); 
  
    // this will print it upto 2 decimal places 
    System.out.printf("Formatted with precison: PI = %.2f\n", Math.PI); 
  
    float n = 5.2f; 
  
    // automatically appends zero to the rightmost part of decimal 
    System.out.printf("Formatted to specific width: n = %2.1f\n", n); 
  
    n = 2324435.3f; 
  
    // here number is formatted from right margin and occupies a 
    // width of 20 characters 
    System.out.printf("Formatted to right margin: n = %6.2f\n", n); 
  } 
}
```

**OUTPUT:**

```
Printing simple integer: x = 100
Formatted with precison: PI = 3.14
Formatted to specific width: n = 5.2
Formatted to right margin: n = 2324435.25 
```

### Illustration 2.6			 

```
/*  Command line input in Java */
// Edit Demonstration_43.java
		
public class Demonstration_43{
       public static void main(String args[]){
		   int i=0;
		   i=Integer.parseInt(args[0]);
		   System.out.println("The value of i in Integer is "+ i);
	
	    
	//}
	//System.out.print(args[i]+" ");
	//System.exit(0);
       }
   }
```
 
### Illustration 2.7			 

```
// Program to check for command line arguments 
class Demonstration_44
 { 
    public static void main(String[] args) 
    { 
        // check if length of args array is 
        // greater than 0 
        if (args.length > 0) 
        { 
            System.out.println("The command line"+ 
                               " arguments are:"); 
  
            // iterating the args array and printing 
            // the command line arguments 
            for (String val:args) 
                System.out.println(val); 
        } 
        else
            System.out.println("No command line "+ 
                               "arguments found."); 
    } 
}
```

**OUTPUT:**
No command line arguments found.

### Illustration 2.8			 

```
/*The program demonstrates how to take Input using scanner class*/
//Edit Demonstration_45.java                
    import java.util.Scanner;
 
    public class Demonstration_45 {
        public static void main(String args[]) { 
			Scanner scnr = new Scanner(System.in); 
			// Calculating the maximum two numbers in Java 
			System.out.println("Please enter two numbers to find maximum of two"); 
			int a = scnr.nextInt(); 
			int b = scnr.nextInt(); 
			if (a > b) {
				System.out.printf("Between %d and %d, maximum is %d \n", a, b, a);
			} 
			else { 
				System.out.printf("Between %d and %d, maximum number is %d \n", a, b, b);
			}
		}
    }
```

### Illustration 2.9			 

```
/*The following program snippet shows how to read and write to the console.*/
//Edit Demonstration_46.java                

import java.util.*;

public class Demonstration_46
{
  public static void main ( String args[] ) 
  {
    System.out.print ( "Enter the radius: " );

    Scanner sc = new Scanner (System.in);

    double radius = sc.nextDouble();

    double area = 3.14159 * radius * radius;

    System.out.println ( "Area is: " + area );
  }
}
```

### Illustration 2.10			 

```
/*Input with DataInputStream InterestCalculator Program */
//Edit Demonstration_47.java                

import java.io.*;
class Demonstration_47{
   public static void main(String args[ ] ) throws Exception { // throws Exception
       Float principalAmount = new Float(0);
       Float rateOfInterest = new Float(0);
       int numberOfYears = 0;
	   //try{
       DataInputStream in = new DataInputStream(System.in);
	   
       String tempString;
       System.out.print("Enter Principal Amount: ");
       System.out.flush();
       tempString = in.readLine();
	   
       principalAmount = Float.valueOf(tempString);
       System.out.print("Enter Rate of Interest: ");
       System.out.flush();
       tempString = in.readLine();
       rateOfInterest = Float.valueOf(tempString);
       System.out.print("Enter Number of Years: ");
       System.out.flush();
       tempString = in.readLine();
       numberOfYears = Integer.parseInt(tempString);
       // Input is over: calculate the interest
		float interestTotal =     
		principalAmount*rateOfInterest*numberOfYears;
       System.out.println("Total Interest = " + interestTotal);
	//   }
	 //  catch (Exception ex)
	 //  {}
    }
}
```

## Practice questions

### Practice 2.1

```
/* 
One more simple Java Application. This application computes square root */
//Edit SquareRoot.java

	import java.lang.Math;
	class SquareRoot{
	public static void main (String args[ ]) {
	double x = 45; // Variable declaration and initialization
	double y;	 // Declaration of another variable
	y = Math.sqrt(x);
	System.out.println("Square root of "+ x +"=" + y);
	}
	}
Is the compilation successful? What is the output?
```

### Practice 2.2

```
/* 
Example java program without any class
*/
// Edit HelloNoClass.java
		
	public static void main (String args[ ] ) {
		System.out.println( "Hello Classless Java!]);
		}


	Type following two commands to run the HelloNoClass.java Application:

			javac HelloNoClass.java		// To compile
			java   HelloNoClass		// To run the program

Is the compilation successful? What is about the execution?
```

### Practice 2.3

```
/* 
Application with more than one classes within same java file   
*/
//Edit PeopleApp.java                
	class FirstClass { 
	int idNo;
	idNo = 555;
		public static void print(  ) { 
			System.out.println ( " First Class citizen"  + idNo );  
		}
	}

	class SecondClass { 
	int idNo;
		idNo = 111;
		public static void print(  ) {
			System.out.println ( " Second Class citizen " + idNo) ;
		}
	}
	public class PeopleApp {
	FirstClass female;
	SecondClass male;
		public static void main( String args[ ] ) {
			System.out.print("People from Java World");
			female.print( );
			male.print( );
		}
	}
(This problem has a minor mistake. Identify the mistake and then write the correct code.)
```

### Practice 2.4

```
/* 
Application with more than one class in separate java file   
*/
//Edit AnotherFirstClass.java                
	class AnotherFirstClass { 
	static int idNo = 777;
		public static void print(  ) { 
			System.out.println ( " First Class citizen"  + idNo );  
		}
	}
	//Edit AnotherSecondClass.java
	class AnotherSecondClass { 
	static int idNo = 888;
		public static void print(  ) {
			System.out.println ( " Second Class citizen " + idNo) ;
		}
	}

	//Edit AnotherPeopleApp.java

	public class AnotherPeopleApp {
		public static void main( String args[ ] ) {
			AnotherFirstClass female = new AnotherFirstClass();
			AnotherSecondClass male = new AnotherSecondClass();
			System.out.print("People from Java World");
			female.print( );
			male.print( );
		}
}
What is the output?
```

### Practice 2.5

```
/*
This program passes inputs to the Application through command line arguments
*/
// CommnadLineInputTest.java

class CommnadLineInputTest{ 
public static void main(String args[ ] ) {
	int count;
	String aString;
	count = args.length;
		
	System.out.println( "Number of arguments ="+ count);
	
	for(int i = 0; i < count; i++) {
		aString = args[0];
		System.out.println( "args["+i+"]"+"="+ aString);
		}
	    }
	} 
Type following two commands to run the CommandLineInputTest.java Application :
	javac CommandLineInputTest.java				
	java  CommandLineInputTest Kolkata Chennai Mumbai Delhi Goa

What is the output?
```

### Practice 2.6

```
/* 
This is a Java Application to read a number from the standard input * and display the number.
*/
// ReadNumber.java

	import java.io.*;

	class ReadNumber{
		public static void main(String args[ ] ) {
		Float number1 = new Float(0);
		Float number2 = new Float(0);
		
	DataInputStream in = new DataInputStream(System.in);
		String tempString;

		System.out.print("Enter a number: ");
		System.out.flush();
	tempString = in.readLine();
		number1  = Float.valueOf(tempString);

		System.out.print("Enter another number: ");
		System.out.flush();
		tempString = in.readLine();
		number2 = Float.valueOf(tempString);

		System.out.println("Number 1: "+number1);
	System.out.println("Number 2: "+number2);
			
	 }
What is the output?
```

### Practice 2.7

```
/* while loop example */
	class WhileDemo {
	public static void main(String[] args){
	int count = 1;
	while (count < 11) {
	System.out.println("Count is: " + count);
	count++;
}
}
}

What is the output?
```

### Practice 2.8

```
/* DoWhile loop example */
	class DoWhileDemo {
	public static void main(String[] args){
	int count = 1;
	do {
	System.out.println("Count is: " + count);
	count++;
	} while (count <= 11);
	}
	}


What is the output?
```

### Practice 2.9

```
/* while loop example */
	class WhileDemo {
	public static void main(String[] args){
	int count = 1;
	while (count < 11) {
	System.out.println("Count is: " + count);
	count++;
}
}
}

What is the output?
```

### Practice 2.10

```
/* For loop example */
	class ForDemo {
	public static void main(String[] args){
	for(int i=1; i<11; i++){
	System.out.println("Count is: " + i);
	}
	}
	}

What is the output?
```

### Practice 2.9

```
/* Loop  example with continue */
	class Continue {
	public static void main(String args[]) {
	for(int i=0; i<10; i++) {
	System.out.print(i + " ");
	if (i%2 == 0) continue;
	System.out.println("");
	}
	}
	}


What is the output?
```

### Practice 2.11

```
/* Loop example with break*/
	class BreakLoop {
	public static void main(String args[]) {
	for(int i=0; i<100; i++) {
	if(i == 10) break; // terminate loop if i is 10
	System.out.println("i: " + i);
	}
	System.out.println("Loop complete.");
	}
	}

what is the output?
```

### Practice 2.12

```
/* Test for primes */
	class FindPrime {
	public static void main(String args[]) {
	int num;
	boolean isPrime = true;
	num = 14;
	for(int i=2; i <= num/2; i++) {
	if((num % i) == 0) {
	isPrime = false;
	break;
	}
	}
	if(isPrime) System.out.println("Prime");
	else System.out.println("Not Prime");
	}
	}
what is the output?
```

### Practice 2.13

```
/* Menu selection using do-while and switch-case */
	class Menu {
	public static void main(String args[]) throws java.io.IOException {
	char choice;
	do {
	System.out.println("Help on:");
	System.out.println(" 1. if");
	System.out.println(" 2. switch");
	System.out.println(" 3. while");
	System.out.println(" 4. do-while");
	System.out.println(" 5. for\n");
	System.out.println("Choose one:");
	choice = (char) System.in.read();
	} while( choice < '1' || choice > '5');

	System.out.println("\n");
	switch(choice) {
	case '1':
	System.out.println("The if:\n");
	System.out.println("if(condition) statement;");
	System.out.println("else statement;");
	break;
	case '2':
	System.out.println("The switch:\n");
	System.out.println("switch(expression) {");
	System.out.println(" case constant:");
	System.out.println(" statement sequence");
	System.out.println(" break;");
	System.out.println(" // ...");
	System.out.println("}");
	break;
	case '3':
	System.out.println("The while:\n");
	System.out.println("while(condition) statement;");
	break;
	case '4':
	System.out.println("The do-while:\n");
	System.out.println("do {");
	System.out.println(" statement;");
	System.out.println("} while (condition);");
	break;
	case '5':
	System.out.println("The for:\n");
	System.out.print("for(init; condition; iteration)");
	System.out.println(" statement;");
	break;
	}
	}
	}

what is the output?
```

### Practice 2.14

```
/* Example of recursion */
	class Recursion {
	public static void main(String args[]) {
	myMethod(10); // pass positive integer
	}

	void myMethod( int counter)
	{
	if(counter == 0)
	return;
	else
	{
	System.out.println("hello" + counter);
	myMethod(--counter);
	System.out.println(""+counter);
	return;
	}
	}
	}


what is the output?
```
### Assignment

```

Q:Write java program to calculate the Square of a number.

Q:Write java program to add two numbers, take input as command line argument.

Q:Write java program to multiply two numbers, numbers should be taken from standard input.

Q:Write Java program to read the three integers a, b and c from the keyboard and then print the largest value read.

Q:Write a Java Application to read the name of a student (studentName), roll Number (rollNo) and marks (totalMarks) obtained. rollNo may be an alphanumeric string. Display the data as read..

Q:Write Java program to calculate the perimeter and the area of the circle. The radius of the circle is taken as user input. Use to different functions to calculate the perimeter and area. Define the value of PI as class constant.

Q:Write a program to check the number is even or odd. Input is taken from keyboard.

Q:Write a program to find out the number of days in a month using switch-case. Month number and year is taken as input through keyboard.

Q:Write java program to calculate the Sum of the square of first 10 integers.

Q:Write java program to calculate the Factorial of a 10 (iteratively and recursively).

Q:Write a program to calculate the grade of a student. There are five subjects. Marks in each subject are entered from keyboard. Assign grade based on the following rule:
Total Marks >= 90 	Grade: Ex
90 > Total Marks >= 80 	Grade: A
80 > Total Marks >= 70 	Grade: B
70 > Total Marks >= 60 	Grade: C
60 > Total Marks  	Grade: F
```

# Q&A

```
Q:

**Why are there no global variables in java?**

A:
Global variables are considered bad form for a variety of reasons: adding state variables breaks referential transparency, state variables lessen the cohesion of a program.

Q:

**What is Dynamic Method Dispatch?**

A:
Dynamic method dispatch is the mechanism by which a call to an overridden function is resolved at run time, rather than at compile time.

Q:

**What is the use of bin and lib in JDK?**

A:
Bin contains all tools such as javac, appletviewer, awt tool etc. whereas lib contains API and all packages.

Q:

**What are the different types of casting?**

A:
There are two types of casting
Casting between primitive numeric types
Casting between object references
Casting between numeric types is used to convert larger values into smaller values. For e.g. double values to byte values.
Casting between object references helps you refer to an object by a compatible class, interface, or array type reference.

Q:

**What is heap in Java?**

A:
Java is fully Object oriented language. It has two phases first one is Compilation phase and second one is interpretation phase.
The Compilation phase convert the java file to class file (byte code is only readable format of JVM) than interpretation phase interoperate the class file line by line and give the proper result.

Q:

**What type of parameter passing does Java support?**

A:
In Java the arguments are always passed by value.

Q:

**What is garbage collection?**

A:
If no reference to an object, that object is assumed to be no longer needed, and the memory occupied by the object can be reclaimed.This is known as garbage collection

Q:

**Describe the Garbage Collection process in Java?**

A:
The JVM spec mandates automatic garbage collection outside of the programmer�s control.
The System.gc() or Runtime.gc() is merely a suggestion to the JVM to run the GC process but is NOT guaranteed.

Q:

**How do you traverse through a collection using its Iterator?**

A:
To use an iterator to traverse through the contents of a collection, follow these steps:
Obtain an iterator to the start of the collection by calling the collection’s iterator() method.
Set up a loop that makes a call to hasNext(). Have the loop iterate as long as hasNext() returns true.
Within the loop, obtain each element by calling next().

Q:

**What are the main implementations of the List interface ?**

A:
The main implementations of the List interface are as follows :
ArrayList : Resizable-array implementation of the List interface. The best all-around implementation of the List interface.
Vector : Synchronized resizable-array implementation of the List interface with additional "legacy methods."
LinkedList : Doubly-linked list implementation of the List interface. May provide better performance than the ArrayList implementation if elements are frequently inserted or deleted within the list. Useful for queues and double-ended queues (deques).

Q:

**What are the advantages of ArrayList over arrays ?**

A:
Some of the advantages ArrayList has over arrays are:
It can grow dynamically
It provides more powerful insertion and search mechanisms than arrays.

Q:

**Why insertion and deletion in ArrayList is slow compared to LinkedList ?**

A:
ArrayList internally uses and array to store the elements, when that array gets filled by inserting elements a new array of roughly 1.5 times the size of the original array is created and all the data of old array is copied to new array.
During deletion, all elements present in the array after the deleted elements have to be moved one step back to fill the space created by deletion. In linked list data is stored in nodes that have reference to the previous node and the next node so adding element is simple as creating the node an updating the next pointer on the last node and the previous pointer on the new node. Deletion in linked list is fast because it involves only updating the next pointer in the node before the deleted node and updating the previous pointer in the node after the deleted node.

Q:

**How do you decide when to use ArrayList and When to use LinkedList?**

A:
If you need to support random access, without inserting or removing elements from any place other than the end, then ArrayList offers the optimal collection. If, however, you need to frequently add and remove elements from the middle of the list and only access the list elements sequentially, then LinkedList offers the better implementation.

Q:

**What are the main Implementations of the Set interface ?**

A:
The main implementations of the List interface are as follows:
HashSet
TreeSet
LinkedHashSet
EnumSet

Q:

**What Are the different Collection Views That Maps Provide?**

A:
Maps Provide Three Collection Views.
Key Set - allow a map's contents to be viewed as a set of keys.
Values Collection - allow a map's contents to be viewed as a set of values.
Entry Set - allow a map's contents to be viewed as a set of key-value mappings.

Q:

**What is String subsequence method?**

A:
Java 1.4 introduced Char Sequence interface and String implements this interface, this is the only reason for the implementation of sub Sequence method in String class.
Internally it invokes the String substring method.

Q:

**What are different ways to create String Object?**

A:
We can create String Object using new operators like any normal java class or we can use double quotes to create a String object.
There are several constructors available in String class to get String from char array, byte array, StringBuffer and StringBuilder.

Q:

**Can we use String in switch case?**

A:
Java 7 extended the capability of switch case to use Strings also, earlier versions doesn't support this.

Q:

**How to convert String to byte array and vice versa?**

A:
We can use String getBytes() method to convert String to byte array and we can use String constructor new String(byte[] arr) to convert byte array to String.

Q:

**How do you check if two Strings are equal in Java?**

A:
There are two ways to check if two Strings are equal or not � using "==" operator or using equals method.
When we use "==" operator, it checks for value of Strings as well as reference but in our programming, most of the time we are checking equality of String for value only.
So we should use equal method to check if two Strings are equal or not.

Q:

**Difference between String, StringBuffer and StringBuilder?**

A:
When the intern method is invoked, if the pool already contains a string equal to this string object as determined by the equal (Object) method, then the string from the pool is returned.
Otherwise, this String object is added to the pool and a reference to this String object is returned.
These method always return a String that has the same contents as this string, but is guaranteed to be from a pool of unique strings.

```
