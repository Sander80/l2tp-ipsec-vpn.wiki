Click the Preferences button to configure connection independent options.

Currently the only things you can configure here are related to OpenSSL.

You only need to configure these options if you are going to use PPP EAP-TLS (certificate) authentication.

A common implementation of OpenSSL engine for PKCS#11 modules can be found here http://www.opensc-project.org/opensc/wiki/engine_pkcs11

In the Engine ID edit box enter a unique identifier for OpenSSL engine.
Use Engine Path browse button to select a full path to a library implementing the OpenSSL engine interface.
Use the PKCS 11 Path browse button to select a full path to a library implementing the Cryptographic Token Interface.