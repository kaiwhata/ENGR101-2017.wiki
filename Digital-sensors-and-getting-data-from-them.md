# Reading data from digital sensors

## Input or Output select
`int select_IO(int chan, int direct)` - selects if digital pin is used as input or output. There are 8 input/output digital channels on PCB labelled **D0, D1, ... D7**. 

**direct=0** sets channel as an output (0 looks like O which is short for output). 

**direct=1** sets channel as an input (1 looks like i which is short for input). 

## read_digital()
`int read_digital(int chan)` - if digital channel is in input mode returns voltage level applied to the channel: 0 if 0 V is applied; 1 if 5 V is applied.

## Example usage
```C
#include <stdio.h>
#include <time.h>

\\these load specific methods from the ENGR101 library
extern "C" int init(int d_lev);
extern "C" int read_digital(int chan, int direct);
extern "C" int select_IO(int chan, int direct);
extern "C" int Sleep(int sec, int usec);

int main(){
	//This sets up the RPi hardware and ensures 
	//everything is working correctly
	init(0);
	//sets digital pin 0 as an input pin
	int select_IO(0, 1);
	//We declare an integer variable to store the digital sensor data
	int digital_sensor_reading;
	//Reads from digital pin 0 (D0)
	digital_sensor_reading = read_digital(0);
	//Prints read digital value 
	printf("%d\n",digital_sensor_reading); 
	//Waits for 0.5 seconds (500000 microseconds)
	Sleep(0,500000); 
return 0;}
```