I have howardpearce.ca registered on Google Domains, and am able to point it to my Deployment Environment via the following Resource Records:

 - www.howardpearce.ca CNAME howardpearce.ca

This resource record just redirects a `www.` request to my website. The actual resource record that's needed is managed by Google's Dynamic DNS feature. After following [this guide](https://support.google.com/domains/answer/6147083?authuser=1&hl=en), I was able to redirect `howardpearce.ca` to my local hosting machine, Alfred.