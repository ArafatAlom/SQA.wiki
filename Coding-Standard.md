# Coding Standard for Tuition Media System 
## Coding Standard Includes:
- Naming conventions for local variables, global variables, constants and functions
- Standard headers for different modules
- Single Responsibility Principle
- Small Methods
- Duplication
- Variables/Methods Declaration
- Provide global exception handling 
- Keep this simple and Stupid

## 1. Naming conventions for local variables, global variables, constants, and functions

Some of the naming conventions are given below:

* Meaningful and understandable variable names help anyone to understand the reason for using it.
* Local variables should be named using camel case lettering starting with a small letter(**e.g.localData**) 
whereas Global variable names should start with a capital letter(**e.g. GlobalData**).
Constant names should be formed using capital letters only(**e.g. CONSDATA**)
* It is better to avoid the use of digits in variable names.
* The names of the functions should be written in camel case starting with small letters.
* The names of the function must describe the reason of using the function clearly and briefly.<br>
**Example:**<br>
>string StudentInformation;<br>
static final double SALARY=4500;<br>
public class Main {<br>
public static void main(String[] args) {<br>
string teacherName;<br>
int teacherAge;},<br>
} 

## 2. Standard headers for different modules:
  
For better understanding and maintenance of the code, the header of different modules should follow some standard format and information. The header format must contain below things that is being used in various companies:

* Name of the module
* Date of module creation
* Author of the module
* Modification history
* Synopsis of the module about what the module does
* Different functions supported in the module along with their input output parameters
* Global variables accessed or modified by the module

## 3.Single Responsibility Principle:

 One method should be responsible only for one action, it should do it well and do it only. Reduce coupling, if our method does two or three different things at a time then we should consider splitting the functionality.

## 4.Small Methods:

There is not a standard pattern for method length among the developers. Someone can say 5, in some cases even 20 lines of code is okay. Just try to make methods as small as possible.

## 5.Duplication:

Avoid code duplication. If we cannot reuse a method in other places then probably this method is bad and we should consider a better way to write this method. Use Abstraction to abstract common things in one place.

## 6.Variables/Methods Declaration:

+ Encapsulate the code you feel might changed in future.
+ Make variable and methods private by default and increasing access step by step like from a private to protected and not public.
+ Classes, methods or functions should be Open for extension and Closed for modification(Open Closed Design Principle).

## 7. Provide global exception handling:

We need a consistent way of dealing with exceptions.

## 8. Keep it simple and Stupid:

+ Don’t write complex code.
+ Don’t write code when you are tired or in a bad mood.
+ Optimization vs Readability, always write code that simple to read and which will be understandable for developers. Because time and resources that will be spent on hard readable code will be much higher than what you get from optimization.
+ Commit messages should describe both what the commit changes and how it does it.
+ ARCHITECTURE FIRST, writing code without thinking of its architecture is useless in the same way as dreaming about your desires without a plan of achieving them.

## 9.For Database Handling

* Database name will be start with Capital letter & will be as like as our project.
* All the table name will be lowercase & in plural form.

## 10. For Laravel Handling:

+ Model name will be same as like as table name(but in singular & starts with Uppercase).
+ There should be controller for every model.
+ Routes should be meaningful.
