## We can use this page to discuss how SSL works, KEYS, and also compare with ssh keys


## Stages of generating private, csr, crt and pem file.


Easy way to understand: Just Remember the below 4 Extensions:

1. Generate the **Private** Key that ends with *.key like **server.key**
2. Generate a CSR (Certificate Signing Request) ends with ***.csr**.
       	The CSR is sent to a Certificate Authority, such as Verisign, that verifies the identity of the requestor 
	and issues a signed certificate. The second option is to self-sign the CSR.
3. Generate a self-signed Certificate ends in **.crt** file
4. Convert the CRT to PEM format which is in **.pem** file format and readable

***
