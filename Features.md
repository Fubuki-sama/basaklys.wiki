# Features
This page demonstrates the features of this program.

## Language Selection
Currently it has two different language options which is asked when the program starts.  
You can choose Turkish by typing T (lowercase or uppercase).  
You can choose English by typing E (lowercase or uppercase).  
If anything other than T and E is typed, the program will give the following error.  
* ERROR:Invalid Choice
* HATA:Geçersiz Seçim  

The program will set it's locale as Turkish in C code regardless of your choice to properly render Turkish characters.

## Error Preventation
This program currently has a code to prevent the program from running into error by checking if the number given is positive.  
If the number given by user is not positive, the program will give the following errors according to your language.  

English : "ERROR:You must write a positive number"  
Turkish : "HATA:Girdiğiniz sayı pozitif olmalı"