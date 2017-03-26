# Reading data from analog sensors

## read_analog()      
`int read_analog(int ch_adc)` - reads analog voltage supplied to channel **ch_adc**, between 0V and 5V. An output of 0 corresponds to 0V, an output of 1023 corresponds to 5V and an output of 512 corresponds to 2.5V. There are 8 analog channels/inputs labelled on the PCB with **A0, A1, ... A7**.

## Example Usage
```C
#include <stdio.h>
#include <time.h>
#include "E101.h" 

int main(){
	//This sets up the RPi hardware and ensures 
	//everything is working correctly
	InitHardware();
	//We declare an integer variable to store the ADC data
	int adc_reading;
	//Reads from Analog Pin 0 (A0) 
	adc_reading = read_analog(0);
	//Prints read analog value 
	printf("%d\n",adc_reading); 
	//Waits for 0.5 seconds (500000 microseconds)
	sleep1(0,500000); 
return 0;}
```