# PWM (Pulse Width Modulation) using the RPi

## set_PWM()
`set_PWM(int chan, int value)` - outputs a PWM signal on one of the digital pins with a duty cycle between 0 and 100%. Value can accept values 0(min)-255(max). Hence a 50% duty cycle on digital pin 5 would be `set_PWM (5 ,127)`   

## Example usage
```C
# include <stdio.h>
# include <time.h>
# include "E101.h"

int main (){
   // This sets up the RPi hardware and ensures
   // everything is working correctly
   init(0);
   // Writes PWM with a duty cycle of 0% to Output pin 7
   set_PWM(7 ,0);
   // Waits for 0.5 seconds (500000 microseconds )
   sleep1(0 ,500000);
   // Writes PWM with a duty cycle of 100% to Output pin 7
   set_PWM(7 ,255);
   sleep1(0 ,500000);
   // Writes PWM with a duty cycle of 50% to Output pin 7
   set_PWM(7 ,127);
   sleep1(0 ,500000);
return 0;}
```