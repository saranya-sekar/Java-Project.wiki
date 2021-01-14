# Building Java Applications

Consider the following few codes as the first Java Application for you :

### `Illustration  2.1`	
		
`//      Hello Java Application      //``

`class helloworld{`

	`public static void main(String args[]){`

		`System.out.println("Hello, World!");`

		`System.out.println("Hi...."+" Debasis");`

	`}`

`}`

### Illustration 2.2 			 

`//   TestArray.java  `
             
`class TestArray{  `

   `public static void main(String args[]){`

       `int b[]= {10, 20, 30, 40, 50};      //Initialization`

      `//Traversing array  `

      `for (int i=0; i < a.length; i++){    //length is the property of array  `

         `System.out.print(a[i]+" ");  `

      `}`

	  `System.out.println();`

      `// Average calculation`

      `float sum = 0, avg;`

      `for(int i=0; i < a.length;i++)    //Calculating the sum of the numbers  `

         `sum += a[i];  `

      `avg = sum/a.length;`

      `System.out.println("Average = " + avg);  `

   `}`

`}  `
	
**OUTPUT:**

`10 20 30 40 50`

`Average = 30.0`

### Illustration 2.3			 

`//   a3DArray.java               `

`class a3DArray {`

      `public static void main(String args[]) {`
	
	`int my3DArray [ ][ ][ ] = new int [3][4][5];`
	
	`int i, j, k;`

	`for(i=0; i<3; i++)`

	      `for(j=0; j<4; j++)`

	              `for(k=0; k<5; k++)`

		               `my3DArray[i][j][k] = i * j * k;`		   
		   
	`for(i=0; i<3; i++) {`

	      `for(j=0; j<4; j++) {`

	             `for(k=0; k<5; k++)`

		      `System.out.print(my3DArray[i][j][k] + " ");`

		      `System.out.println();`

                 `}`

                  `System.out.println();`

          `}`

     `}`

`}`
	

**OUTPUT:**

`0 0 0 0 0 `

`0 0 0 0 0 `

`0 0 0 0 0 `

`0 0 0 0 0 `

`0 0 0 0 0 `

`0 1 2 3 4 `

`0 2 4 6 8 `

`0 3 6 9 12 `

`0 0 0 0 0 `

`0 2 4 6 8 `

`0 4 8 12 16 `

`0 6 12 18 24 `


**Illustration 2.4**			 

`// A Java program to demonstrate working of print() and println() together  `
`// Edit Demonstration_41.java`

`class Demonstration_41`

`{`

    `public static void main(String[] args) {`

    	`int x=555;`

    	`System.out.println("1. println ");`

    	`System.out.println("2. println ");`
 	
    	`System.out.print("1. print ");`

		`System.out.print("\n");`

    	`System.out.print("2. print "+ "3. Print "+ " " +x);`

    `}`

`}`

**OUTPUT:**

`1. println `

`2. println `

`1. print `

`2. print 3. Print  555`

**Illustration 2.5**			 

`// A Java program to demonstrate working of printf() in Java `
`// Edit Demonstration_42.java`


`class Demonstration_42`

`{ `

  `public static void main(String args[]) `

  `{ `

    `int x = 100; `

    `System.out.printf("Printing simple integer: x = %d\n", x); `
 
    `// this will print it upto 2 decimal places `

    `System.out.printf("Formatted with precison: PI = %.2f\n", Math.PI); `
  
    `float n = 5.2f; `
  
    `// automatically appends zero to the rightmost part of decimal `

    `System.out.printf("Formatted to specific width: n = %2.1f\n", n); `
  
    `n = 2324435.3f; `
  
    `// here number is formatted from right margin and occupies a `

    `// width of 20 characters `

    `System.out.printf("Formatted to right margin: n = %6.2f\n", n); `

  `} `

`}`

**OUTPUT:**

`Printing simple integer: x = 100`

`Formatted with precison: PI = 3.14`

`Formatted to specific width: n = 5.2`

`Formatted to right margin: n = 2324435.25 `

**Illustration 2.6**
			 
`/*  Command line input in Java */`
`// Edit Demonstration_43.java`
		
`public class Demonstration_43{`

       `public static void main(String args[]){`

		   `int i=0;`

		   `i=Integer.parseInt(args[0]);`

		   `System.out.println("The value of i in Integer is "+ i);`
	    
	`//}`

	`//System.out.print(args[i]+" ");`

	`//System.exit(0);`

       `}`

