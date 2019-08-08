# Welcome to the java-applications wiki!
# Author: Viktor Dzhelepov
The documentation contains user guides and respective information for the uploaded files.


## **Contents:**
1. Calculator



### 1. Calculator
_Calculator.java_

Implementation of a calculator, that performs following operations: adding, subtracting, multiplying and dividing for integer numbers and real numbers.
> The uploaded file has to be imported in a project and run as a Java Applet

User guide:
1. After running the file, an applet window will be opened.
2. Order of workflow:
   
   2.1. Input a desired number (for inputting real numbers, press the decimal point button "." and proceed with the input 
        of digits).
   
   2.1. Input the desired arithmetic operation, using buttons "+", "-","*", "/".
   
   2.2. Input the further desired number for the respective operation.
   
   2.3. Press  the button "=".
   
   2.4. Output is the respective result.
   
   2.5. A new number can then be input for new computations.

3. For application exit, close the applet window or terminate the application in the IDE.

Notes: 

-The result of the computation is not able to be used for further operations. If after result output, the user inputs new operation, a java.lang.NumberFormatException is thrown, but the running applet will not terminate. The number, that is first input after the last result is read as first operand of a new arithmetic operation.

-If division by zero is made, java.lang.ArithmeticException will be thrown with a message on console output: "Divisor cannot be zero". It is recommended to restart the application after that.