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