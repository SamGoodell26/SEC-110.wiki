### Hash Functions 
- Maps digital data of arbitay size to digital data of fixed size.
     - Practically impossible to invert.
     - Collision Resistant - Impossible to find two inputs that have the same hash value
     - Effiencient - Fast and simple
     - Pseudorandomness - Imitates randomness
- Uses:
     - Password Files - Hashes of passwords are stored. No one can see the plain passwords if file is stolen
     - Digital Signatures - Hash value of the message is encrypted instead of the message itself. 
     - File Signatures - Verify the file is not malware or corrupted
     - Intrusion/Virus Detection - Change in hash value of a file

<img width="203" height="215" alt="image" src="https://github.com/user-attachments/assets/e578c18e-8b61-4171-b843-d2a353ebcd3c" />

### Hash Algorithms
- MD - Message Digest Algorithms. Both no longer used due to secruity promblams and repeat hashes
     - MD4 - 128 bit digests; used in TLS certificates
     - MD5 - Similar to Md4
- SHA - Secure Hash Algorithm
     - SHA-1 - Published in 1993. Used in legacy context
     - Sha-2 - Published in 2001. Much stronger than Sha-1. Processing/current standard
### Salting
- Technique for securing hash functions.
- Adds a string of random characters to a password before it is hashed to create an extra layer of randomness
### Rainbow Tables
- Password cracking tool that uses a table with precomputed hash values to crack the hashes in a database. Salting help prevents this
### Modern Cipher Examples
- Caesar Cipher
- RSA Encryption - Public and private key system to secure digital communication
- AES Encryption - Algorithm that takes a fixed-size input and makes a ciphertext of bits
### Steganography 
- Practice of concealing information within another message to avoid detection.
- Invisible Ink, Embedding a picture, masking in an audio file, inserting data into a video frame, hiding text in whitespaces, metadata


