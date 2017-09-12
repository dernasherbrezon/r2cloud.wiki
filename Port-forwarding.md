If your RPi attached to the home router or any other device behind NAT, then you won't be able to access it from the internet. To solve this, you need to configure port forwarding and [DDNS](https://github.com/dernasherbrezon/r2cloud/wiki/DDNS).

Prerequisites:

  * understand what the [port forwarding](https://www.howtogeek.com/66214/how-to-forward-ports-on-your-router/) is.

Configuration:

  * Forward TCP port 80 from your router to the RPi address and TCP port 80
  * Forward TCP port 443 from your router to the RPi address and TCP port 443

Guidelines on how to configure port forwarding on different routers:

  * [NETGEAR](http://www.noip.com/support/knowledgebase/port-forwarding-on-the-netgear-wgr614-v6-router/)
  * [ASUS](http://www.noip.com/support/knowledgebase/port-forwarding-on-asus-rc-ac66u/)
  * [Apple Airport](https://discussions.apple.com/docs/DOC-3415)
  * [Apple TimeCapsule](https://owlr.uservoice.com/knowledgebase/articles/875730-i-have-an-apple-router-how-do-i-set-up-port-forw)
  * [Linksys](http://www.noip.com/support/knowledgebase/port-forwarding-on-a-linksys-wrt610n-router/)
  * [TP-Link](http://www.noip.com/support/knowledgebase/tp-link-router-port-forwarding/)
  * [OpenWRT](https://wiki.openwrt.org/doc/howto/port.forwarding)

