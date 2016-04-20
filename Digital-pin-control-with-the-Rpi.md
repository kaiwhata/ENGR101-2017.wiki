#Controlling the Digital Pins of the RPi

##write_digital()
`write_digital( int chan , char level )` - if digital channel is used in output mode sets voltage of corresponding pin. **level=1** sets output voltage to 5V. **level=0** set voltage to 0V.

##select_IO()
`int select_IO(int chan, int direct)` - selects if digital pin is used as input or output. There are 8 input/output digital channels on PCB labelled **D0, D1, ... D7**. 

**direct=0** sets channel as an output (0 looks like O which is short for output). 

**direct=1** sets channel as an input (1 looks like i which is short for input). 

##Example Usage
```C
# include <stdio.h>
# include <time.h>
\\ these load specific methods from the ENGR101 library
extern "C" int init(int d_lev);
extern "C" int write_digital( int chan , char level );
extern "C" int Sleep( int sec , int usec );

int main (){
   // This sets up the RPi hardware and ensures
   // everything is working correctly
   init(1);
   // Writes HIGH (1) to Digital Output pin 7
   write_digital (7 ,1);
   // Waits for 1.1 seconds (1100000 microseconds )
   Sleep(1 ,100000);
   // Writes LOW (0) to Digital Output pin 7
   write_digital (7 ,0);
   // Waits for 1.1 seconds (1100000 microseconds )
   Sleep(1 ,100000)
return 0;}
```