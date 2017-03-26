# Automatically running programs at boot

There are multiple ways to cause programs to run at boot.
## `/etc/rc.local`

The first is to place the name and location of you executable file in the file `/etc/rc.local`.
To open this file on your RPi type: 

`sudo nano /etc/rc.local`. 

This will open the file in the text editor nano and allow you to edit it. All you need to do now is add a line to the bottom of it telling it where your executable file is. Say your file is called `rpidrive` in the ENGR101 folder of your home directory. Then the line you need to add to the `/etc/rc.local` file is:

`./home/pi/ENGR101/rpidrive &`

Then the next time you turn your RPi on this script will run (as root) automatically.
If you are curious the `&` (ampersand) character creates an additional process for the script to run in. Otherwise the pi will only complete booting if the program DOESN'T contain an infinite loop (which your AVC code will probably do!)

## `crontab`

On linux systems there is also a program called `cron` which allows you to schedule scripts. One of the schedule-able times is on reboot, so we can also use this to run a script on boot.

To do this simply type `sudo crontab -e` (this allows you to edit the cron table), navigate to the bottom and add a line like this one (assuming your file has the same name and location as the example above).
`@reboot /home/pi/ENGR101/rpidrive`.

You will need to ensure your file has executable permissions for this one so, from the same directory as your executable file type `sudo chmod +x rpidrive`. 