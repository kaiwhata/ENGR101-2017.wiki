# Error signal from an image

## General Error Signals
We spoke about error signals in lecture but generally they can be thought of as *a measurement of how far away a system is from a set point*. This requires a *target*, a *sensor*, and an element for calculating the error (the difference between the current sensor value and the target value). Diagramatically this can be shown as:

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/generalclosedloop.png]]

## Converting an Image to an Error signal

The camera on our AVC bot should return an image something like the one below, a white vertical line on a black background that we can get using the `take_picture()` method described in the wiki.

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/line.jpg]]

### Getting black and white colours from pixels

Say I wanted to know every pixel's 'whiteness' across a horizontal line at the centre of the image. Given that our camera produces images that are 320 pixels wide by 240 pixels high this would appear at a height of 120 pixels.

Starting from the left-most pixel (p1) I can get a value for each pixel across the entire image by:

`char p0 = get_pixel(0, 120, 3)`

`char p1 = get_pixel(1, 120, 3)`

`char p2 = get_pixel(2, 120, 3)`

`...`

`char p159 = get_pixel(159, 120, 3)`

`char p160 = get_pixel(160, 120, 3)`  

However this is obviously not a very efficient way of using your core (as it requires declaring 160 different variables. A `for` loop could be a good way of summarising this.

### Removing noise
Unfortunately your signals from the pixels will be very noisy (as the black isn't perfectly black and the white isn't perfectly white. To remove the noise we need to use a `conditional` statement and a threshold to decide if a pixel is white or black. If we only allow our pixel to be either white (255) or black (0) this will remove much of the noise from our signal. I suggest using the values of 1 for white and 0 for black (rather than 255) simply to make calculations easier. 

### Summing across the image
If you add the values of all these pixels together their sum will give you and indicator of whether the white line appears in the image or not. However we also want positional information about the line. If, instead of just computing the sum, we instead compute the sum of the pixels 'whiteness' multiplied by its position across the image, this will not only indicate the presence of the line but also show how far across the image it is. For example:

`int sum = 0;`

`int value;`

`for (i=0, i<320, i++){`

`value = i*get_pixel(i, 120, 3);`

`sum = sum + value` 

`}`


`printf("Signal is: %d", sum )`

This will produce a low number when the line is on the left or not present and the higher the value the more right the line is in the image.

### Computing out error

However for an error signal we must set a target value. This is the corresponding value from the above image when the line is directly in the centre of the image. An example of how to achieve this is given below. Can you explain why it works?

`int sum = 0;`

`int value;`

`for (i=0, i<320, i++){`

`value = (i-160)*get_pixel(i, 120, 3);`

`sum = sum + value` 

`}`


`printf("Signal is: %d", sum )`

The output will be an error signal with a negative number indicating the white line is to one side and a positive number indicating the opposite.

**Elf to include programatic image explanation here.**

## Extending your algorithm

The next steps to improve you algorithms might be to either implement PID control or to calculate error signals from multiple points in the image and compare them.