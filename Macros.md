## L2H
Copies the low half of R1 into the high half of R2. 
This is useful to store 32 bit values by making use of the full 64 bit registers instead of storing them to memory. 

### Usage
L2H R1 <br>
or <br>
L2H R1,R2


## H2L
This is the counterpart to L2H. The high half of R2 is copied to the low half of R1.  

### Usage
H2L R1 <br>
or <br>
H2L R1,R2