If your RPi attached to the home router or any other device behind NAT, then you won't be able to access it from the internet. To solve this, you need to configure dynamic DNS (DDNS) either on router or in r2cloud.

Prerequisites:

  * understand what [DDNS](https://en.wikipedia.org/wiki/Dynamic_DNS) is
  * [port forwarding](https://github.com/dernasherbrezon/r2cloud/wiki/Port-forwarding) configured

Here is the links on how to configure DDNS on various routers:
- [Linksys](https://www.linksys.com/fi/support-article?articleNum=142585)
- [TP-Link](http://www.tp-link.com/us/faq-297.html)
- [Asus](http://www.noip.com/support/knowledgebase/asus-ddns/)
- [OpenWRT](https://wiki.openwrt.org/doc/howto/ddns.client)

If you have Apple or any other device, which doesn't support DDNS, then you could configure it directly in r2cloud.
1. Login and open "Configuration" menu
2. Select tab "DDNS"
![DDNS tab](https://github.com/dernasherbrezon/r2cloud/blob/master/docs/ddnstab.png)
3. Select DDNS provider. Currently supported [noip](https://www.noip.com)
4. Fill in username/login and password 
5. Fill in domain name. This domain name should be already registered in DDNS provider
6. Save
7. Check if r2cloud now reachable using the configured domain name