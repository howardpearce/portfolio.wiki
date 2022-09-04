Welcome to the portfolio wiki!

# Design

# Setup
I had to make lots of little one-time tasks in order to set up the network infrastructure for this portfolio. Those tasks are described here in case they need to be done again.
### [Hardware Configuration](https://github.com/strigiforme/portfolio/wiki/Hardware-Configuration)
All of the setup that was done on the raspberry pi to host hardware.
### [Router Configuration](https://github.com/strigiforme/portfolio/wiki/Router-Configuration) 
I had to configure several settings on my router for my raspberry pi to host the portfolio securely.
### [DNS Configuration](https://github.com/strigiforme/portfolio/wiki/DNS)
After buying my domain name (howardpearce.ca), I had to configure Resource Records to direct requests to my local hardware.
### [Nginx Configuration](https://github.com/strigiforme/portfolio/wiki/Nginx)


### SSL Setup
SSL certificate is managed using Certbot. Certbot CLI tool automatically adds the required files to Nginx. See https://certbot.eff.org/instructions?ws=nginx&os=ubuntufocal
## Security
### UFW Setup
[UFW (Uncomplicated Firewall)](https://github.com/strigiforme/portfolio/wiki/UFW) is used as a security measure for my deployment environment.
### DMZ Setup
I am also using a DMZ for added security. This is a built-in feature on my router (Bell Home Hub 3000)
ws=nginx&os=ubuntufocal for more setup instructions. 
## DDNS & DNS Setup
[DNS Setup](https://github.com/strigiforme/portfolio/wiki/DNS) is managed using Google Domains.
## Port Forwarding Setup


