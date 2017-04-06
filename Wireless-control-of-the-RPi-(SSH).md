# How to wirelessly control the RPi using SSH

## What is SSH?
Whatever can be done with Raspberry Pi using Command Line Interface can also be done remotely via the network and a tool called SSH (Secure SHell). SSH remotely logs you into a computer and gives you access to that computer's command line. A full desktop of a remote computer can also be broadcast wirelessly in a similar way known as `vnc`. However with 30 students doing this, the router in our lab would crash so we are limited to using SSH for the AVC.

## To connect to the Raspberry Pi over the network: 
* **Obtain IP address of RPi:** on RPi start the command line. Type `sudo ifconfig` - command reports network parameters of all networks RPi is currently connected to. Locate entry for **wlan0** network. Write the IP address down. It can looks like **10.140.45.67**.
* **Connecting using SSH:** On a lab PC start the command line and type `ssh pi@10.140.45.67` (you should use the IP address with one you obtained for your RPi in the previous step. `pi` is user name for the RPi - it is fixed. If prompted for confirmation type `yes`. Password for the RPi is `raspberry` - enter it.
* **Terminating the connection:** You can terminate the connection by pressing **Control+C**.
You are now connected over the SSH link to the RPi and any commands you enter on lab PC will in fact be executed on the RPi.

## By the way...
You can also access your student ECS account from home using SSH! That means you can get 24/7 access to your files on the lab computers. The full details of how to do this are [here](https://ecs.victoria.ac.nz/Support/TechNoteWorkingFromHome).
