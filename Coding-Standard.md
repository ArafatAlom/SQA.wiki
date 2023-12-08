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