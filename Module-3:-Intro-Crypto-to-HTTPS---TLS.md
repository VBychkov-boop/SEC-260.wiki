### Cryptology Terms

* Plaintext: Original + readable text

* Ciphertext: Disguised + scrambled text

* Encrypt: The process of disguising

* Cipher: Method (read: math!) which disguises text

* Decrypt: Removes disguise

* Algorithm: Step-by-Step procedure for calculations
- Think flow chart of calculations

* Key: A piece of information that determines the functional output of a cryptographic algorithm or cipher

* Hash function: an algorithm that takes an arbitrary block of data and returns a fixed-size bit string

* Message Digest: Result of a hash function


### Cryptography and Computing
* More acronym fun
- CIA plus NR
- Different A in CIA

* Confidentiality: Using cryptography to keep data private
* Integrity: Crypto to ensure that data has not been altered
* Authentication: Verify that user is who they claim
* Non-repudiation: ensure that user performed activity (proof that they cannot deny)


### Confidentiality and Crypto

Use encryption to prevent unauthorized discloser of data
* Two common applications:
- Encryption of data in transit
- Encryption of data at res
* Two basic methods:
- Symmetric Encryption (Secret key)
- Asymmetric encryption (Public key)
* Some processes combine both types

### What's Symmetric Encryption?
* One secret key: (Number, word, a random string)
- Applied to a message to change the content in a particular way.
- Can be as simple as shifting each letter by a number of places in the alphabet. (IE: Ceaser Cipher) 
- If sender and recipient know the secret key, they can encrypt and decrypt messages

* Pros - Fast, simple and very effective
* Cons - Exchanging keys and keeping keys private!

### What's Asymmetric Encryption?

* Aka: Public key encryption
* Uses two "Key pairs"
  - Public key - One key made available to anyone
  - Private key - Another key only the key owners knows

* Any message encrypted using the public key can be only be decrypted by the matching private key.
* Any message encrypted using the private key can only be decrypted by the matching public key.

### Confidentiality - Data in transit
* Best of both worlds
 - Modern techniques use asymmetric and symmetric together.
 - Use asymmetric to start communication and then...
 - Share a symmetric key to use going forward during session

* Common uses of this technique...
 - TLS (Transport Layer Security) - New version of SSL
 - SSH (Secure shell) - Common in Linux/Unix


