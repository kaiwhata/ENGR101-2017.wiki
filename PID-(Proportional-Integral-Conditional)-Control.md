# Proportional, Integral, Derivative (PID) Control

##Getting an error signal
Before attempting this you will need your camera to be producing an error signal similar to the one described in the [Error signal from an image wiki page](https://github.com/kaiwhata/ENGR101-2016/wiki/Error-signal-from-an-image).

##PID Basics

Recall from our discussion of error signals that we talk about them generally like this:

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/generalclosedloop.png]]

PID describes a particular way of constructing your Controller (in the diagram above) so it responds to changes in the error signal in specific ways. Previously we have talked about the behaviour of the system being controlled using `conditional` statements based on the current error. Whilst this works, there is a better way - namely PID.

##PID Controller Diagram

You can see an example of a PID controller in the diagram below.

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/PID.png]]

In summary the PID controller takes the error signal and does three operations with it - proportionality, differentiation and integration. This gives the controller the ability to respond to not only the current error value, but the rate of change of the error signal (time derivative of the error) and the net error (time integral of the error) the system has experienced. The strength of each of these behaviours are controlled by three proportionality constants: *kp*, *kd* and *ki* respectively, which can be adjusted to alter the behaviour of the system (discussed in more detail below). The three signals are summed together ti give a total output which is used to control the response of the system. For your AVC you will likely only need to use the proportional and derivative responses (so you can assume your *ki* = 0).

An excellent summary video on PID can be found [here](https://www.youtube.com/watch?v=4Y7zG48uHRo)

##Implementing a Proportional response
**WARNING:** This is example code to illustrate the concept of PID. It will not work by copy pasting. You will need to integrate it into your own AVC code.

Implementing the proportional part of your PID is very simple - you simple need to include your proportionality constant *kp* in a similar way to as shown below. Now the `sum` output will depend on not only your error signal but your value of kp.

`int sum = 0;`

`int kp = 0.5;`

`int proportional_error;`

`for (i=0, i<320, i++){`

`error = (i-160)*get_pixel(i, 120, 3); `

`proportional_error = error*kp;`

`sum = sum + proportional_error` 

`}`

`printf("Signal is: %d", sum )`

`set_motor(1, sum/1000*255);`

##Implementing a Derivative response

##Implementing an Integral response (probably not necessary for the AVC)