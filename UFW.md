UFW (Uncomplicated Firewall) is being used to protect all ports except the ones required. Those are the following:
 - 22 : SSH Access
 - 80 : HTTP Access
 - 443 : SHTTP Access

I was able to add these rules by doing the following commands:
 - `sudo ufw allow 22`
 - `sudo ufw allow 80`
 - `sudo ufw allow 443`

You can confirm these rules using the command `sudo ufw show added`

You can then turn on ufw using the command `sudo ufw enable` be careful to not lock yourself out of HTTP access