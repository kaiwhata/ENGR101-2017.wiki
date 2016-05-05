# Proportional, Integral, Derivative (PID) Control

##Getting an error signal
Before attempting this you will need your camera to be producing an error signal similar to the one described in the [Error signal from an image wiki page](https://github.com/kaiwhata/ENGR101-2016/wiki/Error-signal-from-an-image).

##PID Basics

Recall from our discussion of error signals that we talk about them generally like this:

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/generalclosedloop.png]]

PID describes a particular way of constructing your Controller (in the diagram above) so it responds to changes in the error signal in specific ways. Previously we have talked about the behaviour of the system being controlled using `conditional` statements based on the current error. Whilst this works, there is a better way - namely PID.

##PID Controller Diagram

You can see an example of a PID controller

[[https://github.com/kaiwhata/ENGR101-2016/blob/master/wiki-images/PID.png]]



An excellent summary video on PID can be found [here](https://www.youtube.com/watch?v=4Y7zG48uHRo)

##Implementing a Proportional response

##Implementing a Derivative response

##Implementing an Integral response (probably not necessary for the AVC)
