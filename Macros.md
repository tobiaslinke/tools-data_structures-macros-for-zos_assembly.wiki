## L2H
Copies the low half of R1 into the high half of R2. <br>
This is useful to store 32 bit values by making use of the full 64 bit registers instead of storing them to memory. <br>
This macros is an overlay to the very powerful RISBG instruction and makes it easier to use and read/understand in your source code. <br>
Don't forget to use a Format 4 save area or the Linkage Stack to save the full 64 bit registers of your calling program.

### Usage
L2H R1 <br>
or <br>
L2H R1,R2


## H2L
This is the counterpart to L2H. The high half of R2 is copied to the low half of R1.  

### Usage
H2L R1 <br>
or <br>
H2L R1,R2 <br>

## SWAP
This is another useful macro that uses the RISBG instruction to swap the low half with the high half of one register. Where the L2H and H2L <br> macros make a copy and overwrite the value of the target, the SWAP macro exchanges both halves of the register and no values are lost. <br>
You can use this to for example store two 4 byte addresses in one register and swap them whenever you execute an instruction that needs the address to be in the lower half. 

### Usage
SWAP R1


## LENGTH
With this macro you can dynamically calculate the actual length of a string. <br>
The string itself must be terminated by a special byte, by default a x'00' byte (c-strings). <br>
Optionally you can pass the end byte as an argument, for example a blank x'40' or any other. <br>
If it's not guaranteed that the end byte is present you can pass the maximum length via the STRLEN argument. <br>

### Usage
LENGTH   STR=R1,STRLEN=R2 <br>
or <br>
LENGTH   STR=R1,END=X'40'<br>


### Arguments
STR = address of the beginning of the string <br>
END = (optional) end byte, default is 0 <br>
STRLEN = (optional) max. length <br>


## COUNT
This macro works similar to the LENGTH macro but it counts all occurrences of a character or byte that you pass as an argument. <br>
You can only use this if the length of the string is known, for example by using LENGTH first. <br>
COUNT starts searching for the byte you passed via the CHAR Keyword by using the SRST instruction and stops after STRLEN bytes are checked.

### Usage
LENGTH   STR=R2,CHAR=c',',STRLEN=R3 <br>


### Arguments
STR = address of the beginning of the string <br>
CHAR = character or byte to count <br>
STRLEN = length of the string<br>


## WORDS
Another macro that uses the SRST instruction to count the number of words within a string. A word is defined as any number of characters that are separated by one or more blanks x'40'. <br>
If you don't pass the length of the string via STRLEN then the string must be terminated by x'00' because the WORDS macro then calculates the length by looking for the null terminator.

### Usage
WORDS   STR=R2 <br>
or <br>
WORDS   STR=R2,STRLEN=R3 <br>


### Arguments
STR = address of the beginning of the string <br>
STRLEN = length of the string<br>