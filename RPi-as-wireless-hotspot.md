# Turning your RPi into its own wireless hotspot

**WARNING** This process will render your RPi unable to connect to victoria wireless and thus the internet.
Whilst it is reversible - use it at your own risk and if you don't require internet access for the RPi to run its code!

One you have completed this you will need to bring your laptop to your RPi's wireless and then will be able to ssh into it as normal once you have found its new IP.
## Installing appropriate software
Firstly run:

`sudo apt-get install isc-dhcp-server`

## Configure DHCP server
Now we have to edit the DHCP (the algorithm that assigns IP addresses) configuration. Run:

`sudo nano /etc/dhcp/dhpcd.conf`

If this commands yields an empty window - it means you haven't installed the software above.
One you have successfully got into this file, scroll down until you find (should be on line 13):

`option domain-name "example.org";`

`option domain-name-servers ns1.example.org, ns2.example.org;`

and comment both lines out by placing a # at the beginning of the line.
Then remove the hash from the line (about line 21):

`#authoritative`

Finally add the following to the bottom of the file

`subnet 192.168.10.0 netmask 255.255.255.0 {`

 `range 192.168.10.10 192.168.10.20;`

 `option broadcast-address 192.168.10.255;`

 `option routers 192.168.10.1;`

 `default-lease-time 600;`

 `max-lease-time 7200;`

 `option domain-name "local-network";`

 `option domain-name-servers 8.8.8.8, 8.8.4.4;`

`}`

## Setting network interfaces for RPi to assign IPs to

Edit the following file

`sudo nano /etc/default/isc-dhcp-server`

And update the following line to read:

`INTERFACES="wlan0"`

## Turn off the RPi wireless

`sudo ifdown wlan0`

## Edit the RPi network interfaces

Open the RPi network interfaces config file:

`sudo nano /etc/network/interfaces`

Comment out the lines that read (they direct the RPi to accept an IP address assigned by the wireless network):

`iface wlan0 inet manual`

`wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf`

`iface default inet dhcp`

and ensure the rest of the file reads:

``auto lo``


``iface lo inet loopback``

``iface eth0 inet dhcp``


``allow-hotplug wlan0``


``iface wlan0 inet static``

``address 192.168.1.10.1``

``netmask 255.255.255.0``

## Editing wireless SSID and password
Set your wireless password and network SSID in the following file (just look through it until you see the appropriate line

`sudo nano /etc/hostapd/hostapd.conf`

## Running your wifi access point
Finally, run the following two commands and you should be able to connect to your RPi wirelessly using the SSID and password you set above.

`sudo service isc-dhcp-server start`

`sudo service hostapd start`

## References
Full detailed instructions can be found here: [RPi as wireless router](http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/)