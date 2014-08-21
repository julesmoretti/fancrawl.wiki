 - [Finding your DNS addresses](#finding-your-dns-addresses)
 - [Applying your DNS to your domain](#applying-your-dns-to-your-domain)

---
##Finding your DNS addresses
Log into **digitalocean.com** and click on your droplet. And then from the left menu **DNS**. At the top of the page click on **add domain**.

Fill in your domain name in this case **fancrawl.io** and paste the droplets server **IP** into it also.

Then click on the magnifying glass next to your listed domain and copy the **DNS** addresses listed, in our case.
```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```
##Applying your DNS to your domain
From your domain provider. In this case Gandi.net. Click on the domain name you desire to alter. And bellow **Name Servers** select **Modify servers**.

Once in there paster the DNS address, in my case:

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```
Now give it 3 hours for the domains to point to your servers and you should be live.

---