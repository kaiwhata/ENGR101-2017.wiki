# Controlling Motors using the Roboshield's H-bridge

## set_motor()
`set_motor( int motor , int speed )` - Sets the motor connected to pin `motor` to rotate in one direction at MAX speed . `speed` can takes values from -255 - 255 and controls the direction and speed of rotation of the motor.

## Motor Control Pins
The motors are bound to GPIO pins 12, 16, 20 and 21.
You can view the current state of any of the GPIO pins using the command `gpio readall`
You can also set any of the GPIO pins to specific values (i.e. if your motors wont stop running) using:

`gpio write 20 0` - turns pin 20 off

or

`gpio write 21 1` - turns pin 21 on

## Example Usage
```C
# include <stdio.h>
# include <time.h>
# include "E101.h"

int main (){
   // This sets up the RPi hardware and ensures
   // everything is working correctly
   init(0);
   // Sets the motor connected to pin 1 to rotate
   // in one direction at MAX speed (using 255 can 
   //cause the h-bridge to get stuck in an on state).
   set_motor(1, 254);
   sleep1(0 ,500000);
   //Sets the motor connected to pin 2 to rotate 
   //in the opposite direction at 50 % speed.
   set_motor(2, -127);
   sleep1(0,500000);
   //stops motors
   set_motor(1, 0);
   set_motor(2, 0);
  sleep1(0,500000);
return 0;}
```