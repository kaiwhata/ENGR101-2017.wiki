#Getting Camera Data from the RPi

RPI is equipped with the camera. Field of view of the camera is 55 degrees. Framerate can achieve 80 frames per second. Image from the cameras should be processed by your program to guide the robot through the testing ground. You should choose height and angle of the camera carefully so that robot is seeing where it is going. It is likely to take many attempts to find optimum camera position. You can design camera mount which allows easy camera adjustment.

Quick way to check that camera is functioning is to open Command Line Interface and type `raspivid -o`. If camera is working image will be displayed for short period of time. 

Library software uses camera with fixed resolution 320x240 pixels.

##take_picture()
`int take_picture()` - reads current image from the camera. Stores the image in memory.

##get_pixel()
`char get_pixel(int row,int col,int color )` - returns colour value for the pixel. If **colour** equals 0 then red component is returned; 1 - green component; 2 - blue component. Value of colour components are char type (0-255). If **colour** equals 3 then "whiteness" (proper term is luminosity) of the pixel is returned: $(red+green+blue)/3$. You can recall that when all three colour components equal 0 then pixel is perfect black. If all components equal 255 the pixel is perfect white.

    	**Note:** Lightning conditions are not perfect neither are colours you are working with. Some experimenting is needed to create robust algorithm which can distinguish colours.

##set_pixel()
`char set_pixel(int row, int col,char red,char green, char blue)` - sets pixel to the specified colour (red,green,blue) in the image. Once function is applied to same pixel subsequent calls to to **get_pixel()** will return values you set with **set\_pixel()** - not original pixel colours. 

##display_picture()
`int display_picture(int delay_sec,int delay_usec)` - displays still picture on the screen for specified time. Latest image obtained with **get_picture()** will be displayed.

##save_picture()
`int save\_picture(char filename[5])` - saves picture as bitmap (ppm format) into the file with name specified; **.ppm** is added to file name.

##open_screen\_stream()
`int open\_screen\_stream()` - opens area on the screen in which video output of the camera will be directed. 

##update_screen()
`int update_screen()` - updates video output area of the screen. Uses last picture taken. You still should use **int take\_picture()** to obtain the picture.

##close_screen_stream()
`int close\_screen\_stream()` - stops directing camera output to the area of the screen. Does not re-draw the screen area.

##Example Usage
```C
#include <stdio.h>
#include <time.h>

\\these load specific methods from the ENGR101 library
extern "C" int init(int d_lev);
extern "C" int take_picture();
extern "C" char get_pixel(int row,int col,int colour);
extern "C" int Sleep(int sec, int usec);

int main(){
    //This sets up the RPi hardware and ensures 
    //everything is working correctly
    init(0);
    char c;
    while(true){
       //Take picture with camera
       take_picture()
       //get pixel "whiteness" from centre of image (160x120)
       c = char get_pixel(160,120,3);
       //Prints read pixel value 
       printf("%d\n",c); 
       //Waits for 0.5 seconds (500000 microseconds)
       Sleep(0,500000);
       } 
return 0;}
```
