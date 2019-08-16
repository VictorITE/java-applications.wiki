# Welcome to the java-applications wiki!
# Author: Viktor Dzhelepov
The documentation contains user guides and respective information for the uploaded files.


## **Contents:**
1. Calculator

2. IOApplications

   2.1. File reading/writing

   2.2. Array file processing

3. Computations

### 1. Calculator
_Calculator.java_

Implementation of a calculator, that performs following operations: adding, subtracting, multiplying and dividing for integer numbers and real numbers.
> The uploaded file has to be imported in a project and run as a Java Applet

User guide:
1.) After running the file, an applet window will be opened.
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

### 2. IOApplications

2.1. File reading/writing

***

_FileIOStream.java, Test.java, NumberReader.java, MiddleValue.java, test1.txt_

(The files located in folder IOApplications)

* Class FileIOStream can generate a new .txt file and write the text in it. After that, the the file is read and its respective content is printed on the console.

* The Class Test can read from a given file (test1.txt) and print its content. The methods print lines in two ways: 

  * the first method readlines() can print out all lines; 

  * the second method readlines50() prints out lines, that have a length no greater than 50 units;

* Class NumberReader reads all the integers in a given file and computes their respective sum.

* Class MiddleValue reads information from a file and computes the middle value of all the integer numbers contained. If there are different typees (float, double), respective message is printed out.

* Other files: test1.txt

***

2.2. Array file proccesing

_MatrixTest.java, MatrixNumberInput.java, valuesformatrix.txt_

(The files located in IOApplications, in matrixInput)

* Class MatrixNumberInput reads the double values from a given respective file (valuesformatrix.txt) and sets the elements of a two dimensional array with them. If the numbers are not enough for all elements, the rest of the array elements are assigned a default value 1.0. The method used is static.

* Class MatrixTest tests the use of class MatrixNumberInput

* Other files: valuesformatrix.txt

***

### 3. Computations

* Class ConvertDegrees: it converts input degrees in Celsius as a sequence of numbers in a single line to degrees in Fahrenheit and prints out the result values and after that prints out the original input values (respectively a single value per line)

* Class FuelConsumption: it converts input fuel consumption (miles per gallon) to consumption in litres per kilometer (Note: result is consumption in litres per 100 km)

* Class SumComputation: calculates the order of numbers from 1 to N, where N is an integer, the order is 

                                             n!/(x^n), where x is an integer

* Class SumDigits: it calculates the sum of all the digits in a 4-digit number

* Class SumPositive: it calculates thesum of an input amount n of numbers. The forumla used:

                                            S=n*(n+1)/2,  where n is an integer, S is the sum as double value
