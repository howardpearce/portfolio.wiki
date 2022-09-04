# Introduction

I have howardpearce.ca registered on Google Domains, and am able to point it to my Deployment Environment via the following Resource Records:

 - www.howardpearce.ca CNAME howardpearce.ca

This resource record just redirects a `www.` request to my website. The actual resource record that's needed is managed by Google's Dynamic DNS feature. 

## DDNS Setup
After following [this guide](https://support.google.com/domains/answer/6147083?authuser=1&hl=en), I was able to redirect `howardpearce.ca` to my local hosting machine, Alfred.

The DDNS setup works using `ddclient`. Alfred pings google domains every once in a while to let them know my IP address.

## DDCLIENT setup
I was able to install ddclient using the command `sudo apt-get install ddclient`. After installing, it will walk you through the setup. You will need to configure it to use google domains, and you will have to provide the username and password under `dns->Advanced Settings->Dynamic DNS->View Credentials`