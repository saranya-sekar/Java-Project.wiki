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