## Domain 
1. Buy a domain name or even several domains in different domain zones ([https://www.namecheap.com](https://www.namecheap.com))
2. --- Now switch to the DNS parking --- 
3. Change the default DNS nameservers to the ones provided by the DNS Parking


## DNS Parking
1. Go to the DNS parking website [https://www.cloudflare.com](https://www.cloudflare.com)
2. Add all the new domains, your current settings will be exported, by the end of the process you will get the couple new nameservers
3. --- Now switch back to Domain to finish it ---
4. Set up the DNS Records


## DNS Set Up
The only record you should have from the start is CNAME where "www" points to "yourmaindomain.com"
And also a forwarding rule where "www.yourdomain.com" forwards to "yourdomain.com"