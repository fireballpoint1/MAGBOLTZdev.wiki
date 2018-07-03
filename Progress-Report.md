# Progress Report
## Accomplished directly via transpiler
* <a href="https://github.com/fireballpoint1/GasSimulator/blob/master/ui/degrad1.py">Current py module for degrad</a>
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
* manage implicit declarations
* read all precision format options
* map precision format
* change input format to spaces instead of commas
* convert labels to functions

## Accomplished manually
* Created UI for degrad input
* GOTO statements
* converted do loops till 22768 into for loops
* converted array 

## TO-DO (22-29 )

* complete pseudo code for degrad
* learn working with hd5 database system

#13.06.2018
## Structure : 
* degrad1.py + 
* csstfbN.py + 
* calcbN.py +
* csstfNe.py + 
* splitN.py +
* csstfN.py + 
* calcn.py + 
* cgasn.py + 
* gasn.py

## RECENT
* implementing modularity on gasN functions
* implementing modularity on calcN functions
* implementing modularity on cgasN functions
* implementing modularity on the rest of the above fucntions

## TO DO after damage control 
* declare global variables somewhere
* manage #yet to be statements and GO TO which might have been left 
* make separate functions for ENTRY in RM48
* remove all labels 
* reshape matrices in each function 
* DOUBLE PRECISION def DMAX0(IA,IB)<br>
  DOUBLE PRECISION def DMIN0(IA,IB)<br>
  DOUBLE PRECISION def DRAND48(DUMMY)<br>
* increment all range second argument by 1 unit 
# 20.06.2018
* Completed MIPCALC along with globals
# 26.06.2018 - 3.07.2018
* Setup slate
* work on MONTEFE