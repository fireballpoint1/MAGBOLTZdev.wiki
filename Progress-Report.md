# Progress Report
## Accomplished directly via transpiler
* <a href="https://github.com/fireballpoint1/GasSimulator/blob/master/degrad.py">Current py module for degrad</a>
* map arithematical operators from FORTRAN to corresponding in python
* map logical operators from FORTRAN to corresponsing operators in python
* retain comments as comments
* map dabs,dsqrt,dlog,dexp,dacos,drand48 functions correctly
* replace FORTRAN do to Python for-loop
* replace irrelevant conditions like endif
* add : after function definition
* remove datatype declarations
* map EQ,GT,LT comparisons
* map double precision to float declaration


## Accomplished manually

* GOTO statements
  * 99
  * 999
* pseudo-code upto line 22,768 for degrad
* converted do loops till 22768 into for loops
* converted array 

## TO-DO (22-29 )

* manage implicit declarations
* read all precision format options
* map precision format
* complete pseudo code for degrad
* convert labels to functions
* change input format to spaces instead of commas
* learn working with hd5 database system