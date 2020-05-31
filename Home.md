l2tp-ipsec-vpn is a gui tool creating ppp vpn connections with the use of l2tp and ipsec. An important feature is that is supports pkc11 smart cards and authorization by certificates stored at those cards, which is impossible with tools build into Linux distibutions such at network-manager. 

Connections like that are set up with ease in Windows, but Linux lacks an easy way... without this repository.

**Installation**

To get the tool working you need
- install some libraries (sudo apt-get install build-essential automake cmake libtool libltdl-dev libssl-dev libcrypto++-dev pkg-config libpcsclite-dev debhelper qt5-qmake qt5-default strongswan xl2tpd libctemplate3 libctemplate-dev libpam0g-dev libpcap0.8-dev)
- make
- sudo make install
- also get a version of ppp (point to point protocol) that supports eap-tls. 
Currently it is available in the repository of [jjkeijser](https://github.com/jjkeijser/ppp), but we hope to get it into the [main ppp repository](https://github.com/paulusmack/ppp).

As a result you should see a small icon on your system tray.
ConnectNo.png ????????????

Right click the system tray icon and select Edit Connections .... If you are asked to authenticate as system administrator enter the system administrator password.

Note: this wiki is based on [original instructions](http://wiki.l2tpipsecvpn.tuxfamily.org/wiki/index.php?title=Main_Page) by Werner Jaeger