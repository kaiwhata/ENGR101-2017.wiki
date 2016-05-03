#Automatically running programs at boot

There are multiple ways to cause programs to run at boot.
## `/etc/rc.local`

The first is to place the name and location of you executable file in the file `/etc/rc.local`.
To open this file on your RPi type `sudo nano /etc/rc.local`. This will open the file in the text editor nano and allow you to edit it. All you need to do now is add a line to the bottom of it telling it where your executable file is. Say your file is called `rpidrive` in the ENGR101 folder of your home directory. Then the line you need to add to the `/etc/rc.local` file is `./home/pi/ENGR101/rpidrive`.

Then the next time you turn your RPi on this script will run (as root) automatically.