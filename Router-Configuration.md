# Introduction
I am currently using Bell internet, and have a Bell Home Hub 3000 router. I had to make a few router configuration changes in order to redirect traffic and to create additional security.

## Configuration changes
### Static IP
I configured my local hardware to have a static IP via my router's administration tools. I did the following steps:
 - Log in to router management interface
 - Go to 'My Devices'
 - Press 'Ethernet'
 - Go through the list and find the desired device
 - Press Edit Button
 - Change IP Type to 'Reserved'

### Port Forwarding
I had to add port forwarding rules for ports 80 and 443 to redirect TCP and UDP traffic to my local hardware. I did the following steps:
 - Log in to router management interface
 - Go to 'Port Forwarding'
 - Press 'Create New Rule'
 - Create rules for ports 80 and 443 to go to the desired device.

### DMZ
I was able to create a DMZ and put my hosting hardware inside of it in case it become compromised and tries to spread across the network. I did the following steps:
 - Log in to router management interface
 - Go to 'Advanced tools and settings'
 - Go to 'DMZ'
 - Move desired hardware to 'Active Device' area.