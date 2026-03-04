### Basic Terms
- Cryptography - Art of writing and solving codes
- Cryptology - Study of cryptography
- Cipher - Method/code used to disguise text
- Plaintext
- Encrypt/Encode
- Decrypt/Decode
<img width="504" height="90" alt="image" src="https://github.com/user-attachments/assets/bb6f5b03-fae1-4f8d-ba0d-9fea338a34ad" />

- Non-repudiation - Ensure that user performed activity online
### Multi-Factor Authentication (MFA)
- Uses 2 out of 3 of the following:
     - What you know (username, password, pin, security question)
     - What you have (Key card, USB, Smart phone, email)
     - What you are (Fingerprint, facial recognition, retina scan)
### Cryptography Methods
- Symmetric Encryption
     - Only one secret key. Applied to a message to change the content in a particular way.
     - Examples: Atbash, Caesar
- Asymmetric Encryption
     - Uses key pairs
          - Public Key - Key made available to anyone
          - Private key - only the key owner knows
     - Any message encrypted using the public key can only be decrypted by the matching private key
     <img width="313" height="80" alt="image" src="https://github.com/user-attachments/assets/e1cdad50-d832-471c-9c9d-ef5ce4d25403" />

### Data
- Data in Transit - Uses asymmetric encryption
     - SSL
     - TLS
     - SSH
- Data at rest - Uses Symmetric Encryption
### Digital Certificates
- Electronic file that verifies the identity of a user
### Hash Functions
- Algorithm that computes a fixed-bit-length string from a block of data and used to test the integrity of a file
     - Message: The data
     - Hash: The fixed-bit string output
<img width="196" height="192" alt="image" src="https://github.com/user-attachments/assets/55d8367d-b437-4570-99d1-abbee6c63f94" />

- Digital signatures - Ensures that a party cannot deny the sending of a message. Uses both digital certificates and hashes.


