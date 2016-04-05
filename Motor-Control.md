#Controlling Motors using the Roboshield's H-bridge

##set_motor()
`set_motor( int motor , int dir , int speed )` - Sets the motor connected to pin `motor` to rotate in one direction at MAX speed . `dir` changes the direction of motor movement (can take either 1 or 2). `speed` can takes values from 0-255 and controls the speed of rotation of the motor.

##Example Usage
```C
# include <stdio.h>
# include <time.h>
\\ these load specific methods from the ENGR101 library
extern "C" int init();
extern "C" int Sleep( int sec , int usec );
extern "C" int set_motor( int motor , int dir , int speed );
int main (){
   // This sets up the RPi hardware and ensures
   // everything is working correctly
   init();
   // Sets the motor connected to pin 1 to rotate
   // in one direction at MAX speed .
   set_motor (1, 1, 255);
   Sleep (0 ,500000);
   // Sets the motor connected to pin 1 to rotate
   // in the opposite direction at 50 % speed .
   set_motor(1, 2, 127);
   Sleep(0 ,500000);
return 0;}
```