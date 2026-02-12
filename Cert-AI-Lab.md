## Main Goal

The main goal of this lab is to build a Certificate Authority for the CA and Web server. There is a new clean Rocky VM.

### Phase 0: Configure new user in Rocky like normal
* Start with logging into Champlain regular. Go with `sudo useradd Victoria ` in the new vm.
* Continue with `passwd Victoria` and then insert password as needed.
* Add new user to the wheel group, within Rocky's admin circle. `sudo usermod -aG wheel Victoria.`

## Phase 1: Generate Private Keys 
### On the web server:
 `openssl genrsa -out websrv.key 2048`

This command does:
* genrsa = Genrates an RSA private key.
* -out webrsv.key = Output filename 
* 2048 = Key length in bits 

### Create the certificate authority 
On the CA Server:
`openssl req - new -x509 -key cakey.pem -out cacert.pem -days 365 `

This command does: 
* `req` = certificate request utility
* `-new` = generate new certificate request
* `-x509` = Outpit self-signed certificate (not a request)
*` -key cakey.pem` = Use this private key
* `-out cacert.pem` = Output certificate file
* `-days 365 `= Days the cert is valid for, this being one year.
When you are prompted, enter:
* Organization Name: Joyce310
* Organizational Unit Name: Joyce310
* Common Name: Joyce310
*Do NOT put in a password. Other fields can be left with defaults.* 
Now, your file: `cacert.pem` is created. The CA's self signed certificate.
### Phase 3: Generate Certificate signing
On Web server:
`openssl req -new -key websrv.key -out websrv.csr`

This command does: 
* `req -new` = Creates a new certificate equest
* `-key websrv.key` = Use existing private key
* `-out websrv.csr` = Output CSR file
When prompted, enter:
* Organization name: Joyce 310
* Organization Unit Name: Joyce310
* Common name: Joyce310
**LEAVE THE CHALLENGE PASSWORD BLANK. NO PARAPHRASE NEEDED**

Now, your file `websrv.csr` is created. This is your Certificate Signing Request


### Phase 4: Transfer CSR to CA
Ob web server: scp websrv.cs root@10.0.17.41:/root/

What this does:
`scp` = Secure copy over SSH
* Transer websrv.csr to the CA'S/root/direcory

### Phase 5: Sign the Certificate:
On the CA Server: 
`openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey cakey.pem -CAcreateserial -out websrv.crt -days 365`

What this command does:
* `x509 `= Certificate utility
* `-req `= Input is a certificate request
*` -in websrv.csr` = Input CSR file
* `-CA cacert.pem` = CA certificate to sign with
* `-CAkey cakey.pem` = CA's private key
* `-CAcreateserial` = Create serial number file automatically
* `-out websrv.crt` = Output signed certificate
* `-days 365 `= Certificate validity period

The files created:
* websrv.crt - The signed certificate for the web server.
* cacert.srl - The serial number file (auto-generated_

### Phase 6: Transfer Signed Certificate Back
On the CA server: sco websrc.csr root@10.0.14.41/root/

### Verification!!
Always verify files whenever doing literally anything, if they exist and their locations.

On CA Server:
`ca cacert.pem`

Ob web server:
`cat websrv.key`
`cat websrv.crt`

AI Chat used for this assignment: 
https://claude.ai/share/b1133eac-d4fb-4a0a-9b0c-c1cb9ef0938b