# Introduction

## The Stats

### * 97% of Enterprise Desktops run Java.
### * 89% of Desktops (or Computers) in the U.S. run Java.
### * 9 Million Java Developers worldwide.
### * Java is the number 1 choice for developers.
### * Java continues to be the most used development platform.
### * 3 billion mobile phones run Java.
### * 100% of Blu-ray Disc Players ship with Java.
### * There are currently over 5 billion Java Cards in use.
### * 125 million TV devices run Java.
### * 5 of the Top 5 Original Equipment Manufacturers Ship Java ME.

A list of most important features of Java language is given below.

## Java Features
Simple
Object-Oriented
Portable
Platform independent
Secured
Robust
Architecture neutral
Interpreted
High Performance
Multithreaded
Distributed
Dynamic

### Simple
Java is very easy to learn, and its syntax is simple, clean and easy to understand. According to Sun, Java language is a simple programming language because:

Java syntax is based on C++ (so easier for programmers to learn it after C++).
Java has removed many complicated and rarely-used features, for example, explicit pointers, operator overloading, etc.
There is no need to remove unreferenced objects because there is an Automatic Garbage Collection in Java.

### Object-oriented
Java is an object-oriented programming language. Everything in Java is an object. Object-oriented means we organize our software as a combination of different types of objects that incorporates both data and behavior.

Object-oriented programming (OOPs) is a methodology that simplifies software development and maintenance by providing some rules.

Basic concepts of OOPs are:

Object
Class
Inheritance
Polymorphism
Abstraction
Encapsulation

### Platform Independent
Java is platform independent because it is different from other languages like C, C++, etc. which are compiled into platform specific machines while Java is a write once, run anywhere language. A platform is the hardware or software environment in which a program runs.
Java code can be run on multiple platforms, for example, Windows, Linux, Sun Solaris, Mac/OS, etc. Java code is compiled by the compiler and converted into bytecode. This bytecode is a platform-independent code because it can be run on multiple platforms, i.e., Write Once and Run Anywhere(WORA).

Platform Independent Programming Environment
The microprocessor that is inside every computer can understand and execute only the machine codes i.e. in terms of 0�s and 1�s. But using high level programming, programmers use source code (English like) and using a translator, code is converted into the machine code relevant to the microprocessor. As the machine codes varies from microprocessor to microprocessor so what we need is that for same source code but for different microprocessor type different translator. Hence, a program (source code) when converted into the machine code for an Intel chip will vary from the version for a Motorola chip, which again will be different from the version for Sun workstation. The same problem exists in case of computers having same microprocessors but different operating systems.

Java has overcome this problem of architecture and environment dependency. Java solves this problem using the concept what is called Java Virtual Machine (JVM). This JVM specifies wonderfully detailed with a dummy CPU and dummy instruction set that looks like standard assembly code. The Java compiler transforms the source programs into the instructions of JVM. The compiled Java code in known as byte code instruction (which are assembly code according to JVM). Next, Java interpreter is there which is specific to each environment (processor and OS) and converts the byte code instructions into the native processor instructions before executing it. Thus, converting a program source into an object code is compile half way and interpret half way. Figure 1.1 illustrates this mechanism.

![Compilation of Java source code into object code](C:\Users\Ultimate\Desktop\Compilation of Java source code into object code.png)

As the Java byte codes are architecture and operating system independent they are highly portable and can be executed on any system without change. This platform independence is illustrated in Figure 1.2

![Platform independent Java programming](C:\Users\Ultimate\Desktop\Platform independent Java programming.png)

Using the conventional programming languages like C or Pascal, if we need a slice of memory we have to allocate it and then to returns it to the system we are finished with it, Thus, here memory management is solely decided by the programmer. This overhead is eliminated in Java. Here, a program does not need to be malicious to suck up memory and not release it. Java controls all of the memory, Java�s run time system supports automatic garbage collectors based memory management system. Every once in a while, it will scan through all of the objects in a process to see if any of them are not used. The obsolete objects are reclaimed from the memory. As there no explicit memory manipulation is required by the programmer, so Java programs are highly robust

### Secured
Java is best known for its security. With Java, we can develop virus-free systems. Java is secured because:

No explicit pointer
Java Programs run inside a virtual machine sandbox
Classloader: Classloader in Java is a part of the Java Runtime Environment(JRE) which is used to load Java classes into the Java Virtual Machine dynamically. It adds security by separating the package for the classes of the local file system from those that are imported from network sources.
Bytecode Verifier: It checks the code fragments for illegal code that can violate access right to objects.
Security Manager: It determines what resources a class can access such as reading and writing to the local disk.

### Robust
Robust simply means strong. Java is robust because:

It uses strong memory management.
There is a lack of pointers that avoids security problems.
There is automatic garbage collection in java which runs on the Java Virtual Machine to get rid of objects which are not being used by a Java application anymore.
There are exception handling and the type checking mechanism in Java. All these points make Java robust.

### Architecture-neutral
Java is architecture neutral because there are no implementation dependent features, for example, the size of primitive types is fixed.

In C programming, int data type occupies 2 bytes of memory for 32-bit architecture and 4 bytes of memory for 64-bit architecture. However, it occupies 4 bytes of memory for both 32 and 64-bit architectures in Java.


### Portable
Java is portable because it facilitates you to carry the Java bytecode to any platform. It doesn't require any implementation.

### High-performance
Java is faster than other traditional interpreted programming languages because Java bytecode is "close" to native code. It is still a little bit slower than a compiled language (e.g., C++). Java is an interpreted language that is why it is slower than compiled languages, e.g., C, C++, etc.

### Distributed
Java is distributed because it facilitates users to create distributed applications in Java. RMI and EJB are used for creating distributed applications. This feature of Java makes us able to access files by calling the methods from any machine on the internet.

### Multi-threaded
A thread is like a separate program, executing concurrently. We can write Java programs that deal with many tasks at once by defining multiple threads. The main advantage of multi-threading is that it doesn't occupy memory for each thread. It shares a common memory area. Threads are important for multi-media, Web applications, etc.

### Dynamic
Java is a dynamic language. It supports dynamic loading of classes. It means classes are loaded on demand. It also supports functions from its native languages, i.e., C and C++.

Java supports dynamic compilation and automatic memory management (garbage collection).


## What is the latest Java version?

Java 15 is the latest released Java version

## "JDK" or "JRE"?

JRE (Java Runtime) is needed for running Java programs. JDK (Java Development Kit), which includes JRE plus the development tools (such as compiler and debugger), is need for writing as well as running Java programs. In other words, JRE is a subset of JDK. Since you are supposed to write Java Programs, you should install JDK, which includes JRE.

## How To Install JDK on Windows

### Step 0: Un-Install Older Version(s) of JDK/JRE
I recommend that you install only the latest JDK. Although you can install multiple versions of JDK/JRE concurrently, it is messy.

If you have previously installed older version(s) of JDK/JRE, un-install ALL of them. Goto "Control Panel" ⇒ (optional) "Programs" ⇒ "Programs and Features" ⇒ Un-install ALL programs begin with "Java", such as "Java SE Development Kit ...", "Java SE Runtime ...", "Java X Update ...", and etc.

### Step 1: Download JDK
Goto Java SE download site @ http://www.oracle.com/technetwork/java/javase/downloads/index.html.
Under "Java SE Downloads, Java Platform, Standard Edition" ⇒ "Java SE 15" ⇒ Click the "Oracle JDK Download" link.
Choose the JDK for your operating system, i.e., "Windows". Download the "Windows x64 Installer" (e.g., "jdk-15.0.{x}_windows-x64_bin.exe" - about 159MB), where {x} is a fast changing update number.

### Step 2: Install JDK
Run the downloaded installer (e.g., "jdk-15.0.{x}_windows-x64_bin.exe").

By default, JDK is installed in directory "C:\Program Files\Java\jdk-15.0.{x}", where {x} denotes the update number. Accept the defaults and follow the screen instructions to install JDK.

Use your "File Explorer", navigate to "C:\Program Files\Java" to inspect the sub-directories. Take note of your JDK installed directory jdk-15.0.{x}, in particular, the update number {x}, which you will need in the next step.

I shall refer to the JDK installed directory as <JAVA_HOME>, hereafter, in this article.

How to Set JAVA_HOME in Windows
First, check if JAVA_HOME is already set by start a CMD and issue:

set JAVA_HOME
If JAVA_HOME is not set, you will receive "Environment variable JAVA_HOME not defined". Otherwise, the current setting will be shown.

To set/change JAVA_HOME in Windows:

Launch "Control Panel"
"System"
"Advanced system settings"
Switch to "Advanced" tab
"Environment variables"
Choose "System Variables" (for all users)
To add a new environment variable "JAVA_HOME":
Choose "New"
In "Variable Name", enter "JAVA_HOME".
In "Variable Value", click "Browse Directory..." and navigate to the JDK installed directory (e.g., "C:\Program Files\Java\jdk-13.0.1").
OK ⇒ OK ⇒ OK.
To change the existing "JAVA_HOME" setting:
Select "JAVA_HOME" ⇒ "Edit"
In "Variable Value", click "Browse Directory..." and navigate to the JDK installed directory (e.g., "C:\Program Files\Java\jdk-13.0.1").
OK ⇒ OK ⇒ OK.
You need to RE-START CMD for the new setting to take effect!

### Step 3: 

**To edit the PATH environment variable in Windows 10:**

Launch "Control Panel" ⇒ (Optional) "System and Security" ⇒ "System" ⇒ Click "Advanced system settings" on the left pane.

Switch to "Advanced" tab ⇒ Click "Environment Variables" button.

Under "System Variables" (the bottom pane), scroll down to select variable "Path" ⇒ Click "Edit...".

For Newer Windows 10:

You shall see a TABLE listing all the existing PATH entries (if not, goto next step). Click "New" ⇒ Click "Browse" and navigate to your JDK's "bin" directory, i.e., "c:\Program Files\Java\jdk-15.0.{x}\bin", where {x} is your installation update number ⇒ Select "Move Up" to move this entry all the way to the TOP.

For Older Windows 10 (Time to change your computer!):
(CAUTION: Read this paragraph 3 times before doing this step! Don't push "Apply" or "OK" until you are 101% sure. There is no UNDO!!!)
(To be SAFE, copy the content of the "Variable value" to Notepad before changing it!!!)

In "Variable value" field, APPEND "c:\Program Files\Java\jdk-15.0.{x}\bin" (where {x} is your installation update number) IN FRONT of all the existing directories, followed by a semi-colon (;) to separate the JDK's bin directory from the rest of the existing directories. DO NOT DELETE any existing entries; otherwise, some existing applications may not run.

Variable name  : PATH
Variable value : c:\Program Files\Java\jdk-15.0.{x}\bin;[do not delete exiting entries...]

Note: If you have started CMD, you need to re-start for the new environment settings to take effect.

### Step 4: Verify the JDK Installation

Launch a CMD via one of the following means:

Click "Search" button ⇒ Type "cmd" ⇒ Choose "Command Prompt", or

Right-click "Start" button ⇒ run... ⇒ enter "cmd", or

Click "Start" button ⇒ Windows System ⇒ Command Prompt

Issue the following commands to verify your JDK installation:


Issue the following commands to verify that JDK/JRE are properly installed and display their version:

// Display the JDK version

**javac -version**
**javac 15.0.1**

// Display the JRE version

**java -version**

java version "15.0.1" 2020-10-20
Java(TM) SE Runtime Environment (build 15.0.1+9-18)
Java HotSpot(TM) 64-Bit Server VM (build 15.0.1+9, mixed mode, sharing)

### Step 5: Write a Hello-World Java Program

Create a directory to keep your works, e.g., "d:\myProject" or "c:\myProject". Do NOT save your works in "Desktop" or "Documents" as they are hard to locate. The directory name shall not contain blank or special characters. Use meaningful but short name as it is easier to type.

Launch a programming text editor (such as TextPad, NotePad++, Sublime Text, Atom). Begin with a new file and enter the following source code. Save the file as "Hello.java", under your work directory (e.g., d:\myProject).

`/*`
 `* First Java program to say Hello`
 `*/`

`public class Hello {   // Save as "Hello.java" under "d:\myProject"`
   `public static void main(String[] args) {`
      `System.out.println("Hello, world!");`
   `}`
`}`


### Step 6: Compile and Run the Hello-World Java Program

![JavaBasics_GettingStarted](C:\Users\Ultimate\Desktop\JavaBasics_GettingStarted.png)

To compile the source code "Hello.java":

Start a CMD Shell (Search ⇒ enter "cmd" ⇒ select "Command Prompt").

Set the Current Drive to the drive where you saved your source file "Hello.java".

If you use drive "c", skip this step.

Else if you use drive "d", enter "d:" as follow:

**d:**
D:\xxx>

Set the Current Working Directory to the directory that you saved your source file via the cd (Change Directory) command. For example, suppose that your source file is saved in directory "myProject".

**cd \myProject**
**D:\myProject>**

Issue a dir (List Directory) command to confirm that your source file is present in the current directory.
dir

......
xx-xxx-xx  xx:xx PM               277 Hello.java
......

Invoke the JDK compiler "javac" to compile the source code "Hello.java".

**javac Hello.java**

// If error message appears, correct your source code and re-compile

The compilation is successful if the command prompt returns. Otherwise, error messages would be shown. Correct the errors in your source file and re-compile. Check "Common JDK Installation Errors", if you encounter problem compiling your program.

The output of the compilation is a Java class called "Hello.class". Issue a dir (List Directory) command again to check for the output.

dir
......
xx-xxx-xx  xx:xx PM               416 Hello.class
xx-xxx-xx  xx:xx PM               277 Hello.java
......

To run the program, invoke the Java Runtime "java":

**java Hello**
Hello, world!

Everything that can possibly go wrong will go wrong: Read "JDK Installation Common Errors".

### Step 7: (For Advanced Users Only) JDK's Source Code

Source code for JDK is provided and kept in "<JAVA_HOME>\lib\src.zip" (or "<JAVA_HOME>\src.zip" prior to JDK 9). I strongly recommend that you to go through some of the source files such as "String.java", "Math.java", and "Integer.java", under "java\lang", to learn how experts program.

## Source-Code Editors & IDEs for Java Programming

### 1  Eclipse IDE

You need to first install Eclipse. Read "How to Install Eclipse".

You can then proceed to write your first Java program. Read "Writing your first Java Program with Eclipse".

Eclipse allow you to debug program graphically. Read "Debugging program in Eclipse".

### 2  NetBeans IDE

You need to first install NetBeans. Read "How to Install NetBeans".

You can then proceed to write your first Java program. Read "Writing your first Java program with NetBeans".

NetBeans allow you to debug program graphically. Read "Debugging program in NetBeans".

### 3  Visual Studio (VS) Code IDE

### 4  Sublime Text (for Windows, macOS, Linux)

### 5  Atom (for Windows, macOS, Linux)

### 6  TextPad (for Windows only)

### 7  NotePad++ (for Windows only)

### 8 IntelliJ Idea (for Windows, macOS, Linux)

## **1.1  How to Install Eclipse on Windows**

**Step 0:** **Install JDK**

To use Eclipse for Java programming, you need to first install Java Development Kit (JDK). Read "How to Install JDK for Windows".

**Step 1: Download**

Download Eclipse from https://www.eclipse.org/downloads. Under "Get Eclipse IDE 2019-12" ⇒ Click "Download Packages". For beginners, choose the "Eclipse 

IDE for Java Developers" and "Windows 64-bit" (e.g., "eclipse-java-2019-12-R-win32-x86_64.zip" - about 201MB) ⇒ Download.

**Step 2: Unzip**

To install Eclipse, simply unzip the downloaded file into a directory of your choice (e.g., "c:\myProject").

I prefer the zip version, because there is no need to run any installer. Moreover, you can simply delete the entire Eclipse directory when it is no 
longer needed (without running any un-installer). You are free to move or rename the directory. You can install (unzip) multiple copies of Eclipse in the same machine.

### How to Download & Install IntelliJ

**Step 1:** To download IntelliJ visit the jetbrains site. Here we have selected "Community" Version. You can select "ultimate" version for mobile, web and enterprise development.

## Writing your First Java Program in Eclipse

**Step 0: Launch Eclipse**

Launch Eclipse by running "eclipse.exe" from the Eclipse installed directory.

Choose an appropriate directory for your workspace, i.e., where you would like to save your files (e.g., c:\myProject\eclipse for Windows) ⇒ Launch.

If the "Welcome" screen shows up, close it by clicking the "close" button next to the "Welcome" title.

**Step 1: Create a new Java Project**

For each Java application, you need to create a project to keep all the source files, classes and relevant resources.

To create a new Java project:

Choose "File" menu ⇒ "New" ⇒ "Java project" (or "File" ⇒ "New" ⇒ "Project" ⇒ "Java project").

The "New Java Project" dialog pops up.

In "Project name", enter "FirstProject".

Check "Use default location".

In "JRE", select "Use default JRE (currently 'JDK15.0.x')". But make sure that your JDK is 1.8 and above.

In "Project Layout", check "Use project folder as root for sources and class files".

Push "Finish" button.

In "Create module-info.java" dialog, Click "Don't Create". (Note: For easier version of Eclipse, you need to use the "Next" Button in the previous step, and uncheck "Create module-info.java file").

**Step 2: Write a Hello-world Java Program**

In the "Package Explorer" (left pane) ⇒ Right-click on "FirstProject" (or use the "File" menu) ⇒ New ⇒ Class.

The "New Java Class" dialog pops up.

In "Source folder", keep the "FirstProject".

In "Package", delete the content if it is not empty.

In "Name", enter "Hello".

Check "public static void main(String[] args)".

Don't change the rest.

Push "Finish" button.

The source file "Hello.java" opens on the editor panel (the center pane). Enter the following codes:

`public class Hello {`
   `public static void main(String[] args) {`
      `System.out.println("Hello, world!");`
   `}`
`}`

**Step 3: Compile & Execute the Java Program**

There is no need to compile the Java source file in Eclipse explicitly. It is because Eclipse performs the so-called incremental compilation, i.e., the Java statement is compiled as and when it is entered.

To run the program, right-click anywhere on the source file "Hello.java" (or choose "Run" menu) ⇒ Run As ⇒ Java Application.

The output "Hello, world!" appears on the Console panel (the bottom pane).

**NOTES:**

You should create a NEW Java project for EACH of your Java application.
Nonetheless, Eclipse allows you to keep more than one programs in a project, which is handy for writing toy programs (such as your tutorial exercises). 

To run a particular program, open and right-click on the source file ⇒ Run As ⇒ Java Application.

Clicking the "Run" button (with a "Play" icon) runs the recently-run program (based on the previous configuration). Try clicking on the "down-arrow" besides the "Run" button.

###  Correcting Syntax Errors

Eclipse performs incremented compilation, as and when a source "line" is entered. It marked a source line having syntax error with a RED CROSS. Place your cursor at the RED CROSS to view the error message.

![EclipseJavaSyntaxError](C:\Users\Ultimate\Desktop\EclipseJavaSyntaxError.png)

You CANNOT RUN the program if there is any syntax error (marked by a RED CROSS before the filename). Correct all the syntax errors; and RUN the program.

**HINTS:** In some cases, Eclipse shows a ORANGE LIGHT-BULB (for HINTS) next to the ERROR RED-CROSS (Line 5 in the above diagram). You can click on the LIGHT-BULB to get a list of HINTS to resolve this particular error, which may or may not work!

**SYNTAX WARNING:** marked by a orange triangular exclaimation sign. Unlike errors, warnings may or may not cause problems. Try to fix these warnings as well. But you can RUN your program with warnings.

### Debugging Programs in Eclipse

Able to use a graphics debugger to debug program is crucial in programming. It could save you countless hours guessing on what went wrong.

**Step 0: Write a Java Program**

The following program computes and prints the factorial of n (=1*2*3*...*n). The program, however, has a logical error and produce a wrong answer for n=20 ("The Factorial of 20 is -2102132736" - a negative number?!).

`/** Compute the Factorial of n, where n=20.`
  `*    n! = 1*2*3*...*n`
  `*/`

`public class Factorial {`
   `public static void main(String[] args) {`
      `int n = 20;          // To compute factorial of n`
      `int factorial = 1;   // Init the product to 1`
 
      `int i = 1;`
      `while (i <= n) {`
         `factorial = factorial * i;`
         `i++;`
      `}`
      `System.out.println("The Factorial of " + n + " is " + factorial);`
   `}`
`}`

Let's use the graphic debugger to debug the program.

**Step 1: Set an Initial Breakpoint**

![EclipseJavaDebugSetBreakpoint](C:\Users\Ultimate\Desktop\EclipseJavaDebugSetBreakpoint.png)

A breakpoint suspends program execution for you to examine the internal states (e.g., value of variables) of the program. Before starting the debugger, you need to set at least one breakpoint to suspend the execution inside the program. Set a breakpoint at main() method by double-clicking on the left-margin of the line containing main(). A blue circle appears in the left-margin indicating a breakpoint is set at that line.

**Step 2: Start Debugger**

![EclipseJavaDebugStart](C:\Users\Ultimate\Desktop\EclipseJavaDebugStart.png)

Right click anywhere on the source code (or from the "Run" menu) ⇒ "Debug As" ⇒ "Java Application" ⇒ choose "Yes" to switch into "Debug" perspective (A perspective is a particular arrangement of panels to suits a certain development task such as editing or debugging). The program begins execution but suspends its operation at the breakpoint, i.e., the main() method.

As illustrated in the following diagram, the highlighted line (also pointed to by a blue arrow) indicates the statement to be executed in the next step.

**Step 3: Step-Over and Watch the Variables and Outputs**

![EclipseJavaDebugVariables](C:\Users\Ultimate\Desktop\EclipseJavaDebugVariables.png)

![EclipseJavaDebugToolbar](C:\Users\Ultimate\Desktop\EclipseJavaDebugToolbar.png)

Click the "Step Over" button (or select "Step Over" from "Run" menu) to single-step thru your program. At each of the step, examine the value of the variables (in the "Variable" panel) and the outputs produced by your program (in the "Console" Panel), if any. You can also place your cursor at any variable to inspect the content of the variable.

Single-stepping thru the program and watching the values of internal variables and the outputs produced is the ultimate mean in debugging programs - because it is exactly how the computer runs your program!

**Step 4: Breakpoint, Run-To-Line, Resume and Terminate**

As mentioned, a breakpoint suspends program execution and let you examine the internal states of the program. To set a breakpoint on a particular statement, double-click the left-margin of that line (or select "Toggle Breakpoint" from "Run" menu).

"Resume" continues the program execution, up to the next breakpoint, or till the end of the program.

"Single-step" thru a loop with a large count is time-consuming. You could set a breakpoint at the statement immediately outside the loop (e.g., Line 11 of the above program), and issue "Resume" to complete the loop.

Alternatively, you can place the cursor on a particular statement, and issue "Run-To-Line" from the "Run" menu to continue execution up to the line.

"Terminate" ends the debugging session. Always terminate your current debugging session using "Terminate" or "Resume" till the end of the program.

**Step 5: Switching Back to Java perspective**

Click the "Java" perspective icon on the upper-right corner to switch back to the "Java" perspective for further programming (or "Window" menu ⇒ Open Perspective ⇒ Java).

**Important:** I can's stress more that mastering the use of debugger is crucial in programming. Explore the features provided by the debuggers.

### Other Debugger's Features

**Step-Into and Step-Return:**

 To debug a method, you need to use "Step-Into" to step into the first statement of the method. ("Step-Over" runs the function in a single step without stepping through the statements within the function.) You could use "Step-Return" to return back to the caller, anywhere within the method. 
Alternatively, you could set a breakpoint inside a method.

Modify the Value of a Variable: You can modify the value of a variable by entering a new value in the "Variable" panel. This is handy for temporarily modifying the behavior of a program, without changing the source code.

## Tips & Tricks

**1. General Usages (for all Programming Tasks)**
These are the features that I find to be most useful in Eclipse:

Maximizing Window (Double-Clicking): You can double-click on the "header" of any panel to maximize that particular panel, and double-click again to restore it back. This feature is particularly useful for writing source code in full panel.

Shorthand Templates (sysout, for,...): You can type "sysout" followed by a ctrl+space (or alt-/) as a shorthand for typing "System.out.println()".

The default shortcut key (ctrl-space or alt-/) depends on the system. Check your system's shortcut key setting in "Edit" ⇒ "Content Assist" ⇒ "Default". 
Take note that many of you use ctrl+space to switch between input languages. You need to reconfigure either your language switching hot-key or Eclipse.

Similarly, you can type "for" followed by ctrl-space (or alt-/) to get a for-loop.

You can create your own shorthand in "Window" menu ⇒ "Preferences" ⇒ "Java" ⇒ "Editor" ⇒ "Templates". (Alternatively, in "Window" ⇒ "Preferences" ⇒ type "template" as filter text and choose "Java" ⇒ "Editor" ⇒ "Templates".)

You can change your key settings in "Window" menu ⇒ "Preferences" ⇒ "General" ⇒ "Key" ⇒ choose "Command", "Content Assist". (Alternatively, in "Window" ⇒ "Preferences" ⇒ type "key" as filter text and choose "General" ⇒ "Key".)

Intelli-Sense (ctrl-space): You can use ctrl-space to activate the "intelli-sense" (or content assist). That is, Eclipse will offer you the choices, while you are typing.

Source Formatting (ctrl-shift-f): Right-click on the source. Choose "Source" ⇒ "Format" to let Eclipse to layout your source codes with the proper indentation.

Source Toggle Comment (ctrl-/): To comment/uncomment a block of codes, choose "Source" ⇒ "Toggle Comment".

Hints for Correcting Syntax Error: If there is a syntax error on a statement, a red mark will show up on the left-margin on that statement. You could click on the "light bulb" to display the error message, and also select from the available hints for correcting that syntax error.

Refactor (or Rename) (alt-shift-r): You can rename a variable, method, class, package or even the project easily in Eclipse. Select and right-click on the entity to be renamed ⇒ "Refactor" ⇒ "Rename". Eclipse can rename all the occurrences of the entity.

Line Numbers: To show the line numbers, choose "Window" menu ⇒ "Preferences" ⇒ "General" ⇒ "Editors" ⇒ "Text Editors" ⇒ Check the "Show Line Numbers" Box. You can also configure many editor options, such as the number of spaces for tab. Alternatively, you can right-click on the left-margin, and check "Show Line Numbers".

Error Message Hyperlink: Click on an error message will hyperlink to the corresponding source statement.

Changing Font Type and Size: From "Window" menu ⇒ "Preferences" ⇒ "General" ⇒ "Appearance" ⇒ "Colors and Fonts" ⇒ expand "Java" ⇒ "Java Editor Text Font" ⇒ "Edit". (Alternatively, in "Window" ⇒ "Preferences" ⇒ type "font" as filter text and choose the appropriate entry.)

Unicode Support: To enable Unicode support, select "Window" menu ⇒ Preferences ⇒ General ⇒ Workspace ⇒ Text file encoding ⇒ UTF-8. This sets the default character set used for file encoding, similar to VM's command-line option -Dfile.encoding=UTF-8. Commonly used charsets for Unicode are UTF-8, UTF-16 (with BOM), UTF-16BE, UTF-16LE. Other charsets are US-ASCII, ISO-8859-1.

Mouse Hover-over: In debug mode, you could configure to show the variable's value when the mouse hovers over the variable. Select "Window" menu ⇒ "Preferences" ⇒ "Java" ⇒ "Editor" ⇒ "Hover".

**Comparing Two Files:** In "Package Explorer", select two files (hold the control key) ⇒ Right-click ⇒ Compare with.

**Useful Eclipse Shortcut Keys:**

F3: Goto the declaration of the highlighted variable/method.

Ctrl-Shift-G: Search for ALL references of the highlighted variable/method in workspace.

Ctrl-G: Search for the Declaration of a variable/method in workspace.

Don't use Find (Ctrl-F), but use the above context-sensitive search.

Ctrl-Shift-F: Format the source code.

Ctrl-Shift-O: Organize imports.

Alt-Shift-R: Rename. (Don't use Find/Replace.)

Ctrl-Space: auto-complete.

Package Explorer vs. Navigator: We usually use "Package Explorer" in programming, but it will not show you all the folders and files under the project. 

On the other hand, "Navigator" is a file manager that shows the exact file structure of the project (similar to Windows Explorer). You can enable the Navigator by "Window" ⇒ Show view ⇒ Navigator.

Spell Check: To enable spell check, select Window ⇒ Preferences ⇒ type "spell" in the filter ⇒ General ⇒ Editors ⇒ Text Editors ⇒ Spelling ⇒ Check "Enable spell checking". Also provide a "User defined dictionary" (with an initially empty text file).

To correct mis-spell words, right-click and press ctrl-1 (or Edit menu ⇒ Quick Fix).

Eclipse's Log File: Goto Help ⇒ about Eclipse ⇒ Installation details ⇒ Configuration ⇒ View Error Log.

Viewing two files in split screen: Simply click and hold on the title of one file and drag it to the lower side of the screen. [To view the same file on split screen, create a new editor window by selecting Window ⇒ New Editor; and drag one window to the lower side of the screen.]

Block Select (Column Select): Push Alt-Shift-A to toggle between block-select mode and normal mode.

Show the Right Margin: Window ⇒ Preferences ⇒ General ⇒ Editors ⇒ Text Editors ⇒ Show Print Margin and set the column number.
Let me know if you have more tips to be included here.

**2. Update Eclipse and Install new Software**

**Install New Software:** Select "Help" menu ⇒ Install New Software ⇒ In "Work With", pull down the select menu and choose a software site.
Update: Select "Help" menu ⇒ Check for Updates ⇒.

### Assignment

Q:Explain JDK, JRE and JVM.

Q:Why Java is platform independent?

Q:Why java is not 100% Object-oriented?

Q:List any five features of Java?

Q:Which component is used to compile, debug and execute java program?

Q:Which component is responsible to run java program?

Q:What is use of interpreter?








