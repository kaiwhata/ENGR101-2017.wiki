#Getting Camera Data from the RPi

RPI is equipped with the camera. Field of view of the camera is 55 degrees. Framerate can achieve 80 frames per second. Image from the cameras should be processed by your program to guide the robot through the testing ground. You should choose height and angle of the camera carefully so that robot is seeing where it is going. It is likely to take many attempts to find optimum camera position. You can design camera mount which allows easy camera adjustment.

Quick way to check that camera is functioning is to open Command Line Interface and type `raspivid -o`. If camera is working image will be displayed for short period of time. 

Library software uses camera with fixed resolution 320x240 pixels.

##get_pixel()

    	\item \textbf{int take\_picture()} - reads current image from the camera. Stores the image in memory.
    	\item \textbf{char get\_pixel(int row,int col,int color )} - returns color value for the pixel. If \textbf{color} equals 0 then red component is returned; 1 - green component; 2 - blue component. Value of color components are char type (0-255). If \textbf{color} equals 3 then "whiteness" (proper term is luminosity) of the pixel is returned: $(red+green+blue)/3$. You can recall that when all three color components equal 0 then pixel is perfect black. If all components equal 255 the pixel is perfect white.\\
    	Note: Lightning cconditions are not perfect neither are colors you are working with. Some experimenting is needed to create robust algorithm which can distinguish colors.
    	\item \textbf{char set\_pixel(int row, int col,char red,char green, char blue)} - sets pixel to the specified color (red,green,blue) in the image. Once function is applied to same pixel subsequent calls to to \textbf{get\_pixel()} will return values you set with \textbf{set\_pixel()} - not original pixel colors. 
    	\item \textbf{int display\_picture(int delay\_sec,int delay\_usec)} - displays still picture on the screen for specified time. Latest image obtained with \textbf{get\_picture()} will be displayed.
    	\item \textbf{int save\_picture(char filename[5])} - saves wicture as bitmat (ppm format) into the file with name specified; \textbf{.ppm} is added to file name.
    	\item \textbf{int open\_screen\_stream()} - opens area on the screen in which video output of the camera will be directed. 
    	\item \textbf{int update\_screen()} - updates video output area of the screen. Uses last picture taken. You still should use \textbf{int take\_picture()} to obtain the picture.
    	\item \textbf{int close\_screen\_stream()} - stops directing camera output to the area of the screen. Does not re-draw the screen area.