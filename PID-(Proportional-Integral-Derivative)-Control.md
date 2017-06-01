# Proportional, Integral, Derivative (PID) Control

## Getting an error signal
Before attempting this you will need your camera to be producing an error signal similar to the one described in the [Error signal from an image wiki page](https://github.com/kaiwhata/ENGR101-2016/wiki/Error-signal-from-an-image).

## PID Basics

Recall from our discussion of error signals that we talk about them generally like this:

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/generalclosedloop.png]]

PID describes a particular way of constructing your Controller (in the diagram above) so it responds to changes in the error signal in specific ways. Previously we have talked about the behaviour of the system being controlled using `conditional` statements based on the current error. Whilst this works, there is a better way - namely PID.

## PID Controller Diagram

You can see an example of a PID controller in the diagram below.

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/PID.png]]

In summary the PID controller takes the error signal and does three operations with it - proportionality, differentiation and integration. This gives the controller the ability to respond to not only the current error value, but the rate of change of the error signal (time derivative of the error) and the net error (time integral of the error) the system has experienced. The strength of each of these behaviours are controlled by three proportionality constants: *kp*, *kd* and *ki* respectively, which can be adjusted to alter the behaviour of the system (discussed in more detail below). The three signals are summed together ti give a total output which is used to control the response of the system. For your AVC you will likely only need to use the proportional and derivative responses (so you can assume your *ki* = 0).

An excellent summary video on PID can be found [here](https://www.youtube.com/watch?v=4Y7zG48uHRo)

## Implementing a Proportional response
**WARNING:** This is example code to illustrate the concept of PID. It will not work by copy pasting. You will need to integrate it into your own AVC code.

Implementing the proportional part of your PID is very simple - you simple need to include your proportionality constant *kp* in a similar way to as shown below. Now the `proportional_signal` output will depend on not only your error signal but your value of kp.

`int current_error = 0;`

`int kp = 0.5;`

`int proportional_signal;`

`int i, error;`

`for (i=0, i<320, i++){`

`error = (i-160)*get_pixel(i, 120, 3);`

`current_error = current_error + error;`

`}`

`proportional_signal = error*kp;`

`printf("Proportional signal is: %d", proportional_signal );`

`set_motor(1, (proportional_signal/(160*1*kp))*255);`

Before using the code above make sure you understand what the *kp* does and why the `/(160*1*kp))*255` conversion is necessary in the `set_motor();` command. **Hint:** What is the maximum value our `proportional_signal` can be?

## Implementing a Derivative response

The derivative response provides a signal that indicated how rapidly the current error is changing and in what direction.

To calculate the derivative, or rate of change of the error signal, all we do is look at the difference between the current and previous errors and divide by the time interval between the two. In the example below I have set the time interval between the two to be approximately 0.1 seconds, however you may wish to measure how long your current error computation takes to be more accurate.

`int previous_error = 0;`

`int current_error = 0;`

`int kd = 0.2;`

`int derivative_signal;`

`int i, error;`

`for (i=0, i<320, i++){`

`error = (i-160)*get_pixel(i, 120, 3); `

`current_error = current_error + error;` 

`}`

`sleep1(0,100000)`

`derivative_signal = (current_error-previous_error)*kd;`

`previous_error = current_error;`

`printf("Derivative signal is: %d", derivative_signal );`

`set_motor(1, derivative_signal);`

## Implementing an Integral response (probably not necessary for the AVC)

The integral response is simply calculated by multiplying to total error experienced so far by a constant *ki* as shown below.

`int total_error = 0;`

`int current_error = 0;`

`int ki = 0.001;`

`int integral_signal;`

`int i, error;`

`for (i=0, i<320, i++){`

`error = (i-160)*get_pixel(i, 120, 3); `

`current_error = current_error + error;` 

`}`

`sleep1(0,100000)`

`total_error = total_error+current_error;`

`integral_signal = total_error*ki;`

`printf("Integral signal is: %d", integral_signal );`

`set_motor(1, integral_signal);`

**Hint:** Why have I left the sleep1() command in here from the derivative calculation? How I might better calculate the integral value.

## Putting everything together

As shown in the diagram earlier your final output signal should be the sum of the proportional, derivative and integral signals. This can simply be implemented as:

`final_signal = proportional_signal + derivative_signal + integral_signal;`

You can build if statements based on how this signal changes over time. You will need to investigate which signals correspond to which observations with the camera to make your way through the challenge.

Remember that all the examples given above use an error signal from a single, horizontal line of pixels taken across the image. It is entirely possible to take multiple horizontal lines (or vertical lines) and compare error signals from different parts of the image to inform different behaviour.