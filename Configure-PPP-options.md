The first thing you have to decide here is which kind of authentication you are going to use.

ConnectionSettingsPPP.png

If your ISP provided you a user name and a passport continue with Configure user name and password authentication.
If you have got a certificate, possibly on a smart-card, make sure you have installed the ppp-2.4.5-eaptls-mppe package from my PPA and you have configured the OpenSSL settings properly.
Continue with Configure EAP TLS (certificate) authentication

Configure user name and password authentication
Tick the Allow these protocols radio button.

In the list box below tick all protocols you want to be allowed. If you are not sure about this try to enable the last three protocols. Normally you won't allow Unencrypted password (PAP) because this involves the client sending its name and a clear text password to the server.

Enter your user name in the User name edit box.

If you enter your password in the Password edit box it will be stored encrypted and used for checking your identity. If, for security reasons, you don't want your password to be stored encrypted leave it empty. In this case you are prompted for the password each time you try to establish a connection. Continue with Configure Peer authentication.