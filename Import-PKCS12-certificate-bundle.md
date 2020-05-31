If you have got a PKCS12 certificate bundle file (*.p12, *.pfx) you can import it from here.

Such a file should contain

* 1 certificate used to authenticate to the IPsec security gateway
* 1 private key for the authentication certificate
* optionally a chain of root and trusted certificates necessary to validate the authentication certificate
To import, hit the browse button right to the PKCS12 File: edit box, search and select the file to import. If the file was encrypted a password entry dialog appears. Enter the password that was used to encrypt the certificate and click the OK button.

Now the content of the file is shown below the Use this certificate for IPsec authentication check box.

If you want to use this certificate for IPsec authentication mark the Use this certificate for IPsec authentication check box. If marked all fields in the underlying Connection Settings dialog are filled appropriately for you.

Finally enter a passphrase used to encrypt the imported private key for storage on this computer. Enter the passphrase for verification again and hit the OK button.

Note: the OK button is only enabled if all your input is valid.