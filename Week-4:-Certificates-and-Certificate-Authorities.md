### Digital Certificates

* Digital certificates provide:
 - Confidentiality: Contain the Public key used for encryption
 - Authentication: Signed by Trusted certificate authority (CIA)

* Remember Certificates contain the public key plus other public information about a server or user

* Certificates must have a corresponding private key that only the server or user should have.

### How CA's work with TLS
1. CA has a Private/Public key pair
2. Client (Alice) has a copy of the CA Public key in trusted CA ;ost
3. Server (Bob) has it's certificate signed by CA's private key
4. Client knows that Server Certificate is valid by checking the signature with CA pub key.

### Certificate Revocation
How do you know if a certificate has been compromised - should no longer be trusted?
* Certificate Revocation List (CRL): The certificate Authority (CA) publishes a list with the certificates it has revoked. 
 - Client check that website to verify that the cert is still valid
 - Must parse the full list (can be 1000's) to see if the certificate is revoked.

* Online Certificate Status Protocol (OCSP)