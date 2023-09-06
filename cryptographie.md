Voir aussi [[sécurité]]

## Secure Cryptographic Hashing

Cryptographic hash functions are hash functions that are designed to be [collision resistant, second pre-image resistant and pre-image resistant](https://en.wikipedia.org/wiki/Cryptographic_hash_function#Properties), however the pre-image resistance assumes that the inputs are randomly selected from a large domain.  These hash functions were originally designed for cryptographic usage, however engineers have found a use for them for a variety of other purposes.  One well known use is for password storage, but that brings additional requirements such as [salting](https://en.wikipedia.org/wiki/Salt_(cryptography)) and [key stretching](https://en.wikipedia.org/wiki/Key_stretching).

The most common problems with cryptographic hash functions are using insecure algorithms like MD5 or SHA1 (which are not collision-resistant), and using them for a purpose that has very restricted inputs, such as human memorised passwords.  Using insecure hash functions also has implications for meeting compliance requirements such as FedRAMP.

Cryptographic hash functions are not designed for use on relatively small input sizes that can be brute forced, such as memorised passwords.  Instead, dedicated password hashing functions that are designed to be slow (PBKDF2, bcrypt, scrypt, argon2) to resist brute force should be used instead.

It is frequently the case that hackers find a way to exfiltrate databases, and the next step is usually is brute forcing passwords when the passwords have been hashed using a normal cryptographic hash function.  Advanced techniques use precomputed [rainbow tables](https://en.wikipedia.org/wiki/Rainbow_table), but even when passwords are salted (which precludes rainbow tables), the brute forcing can be done using accelerated hardware.

Outside of the misuse of hash functions for passwords, there are several other cases where an insecure hash function can lead to problems.  A great example of this the [Flame malware](https://arstechnica.com/information-technology/2012/06/flame-crypto-breakthrough/) that exploited the fact that it is easy to find collisions in MD5.  This allowed the hackers to create a rogue certificate authority that was trusted by browsers and operating systems, and create malware that looked like it was digitally signed by Microsoft.

There are a large number of ways cryptographic hash functions are used in software, many of which were never anticipated by the designers of these functions.  Consequently, it is not always easy to say what the implications are.  At the minimum, people should understand that insecure hash functions cannot be relied upon for generating unique values simply because they are not collision resistant.

### NEVER USE
* definitely NOT md5
  * MD5 has been [broken](https://web.archive.org/web/20090521024709/http://merlot.usc.edu/csac-f06/papers/Wang05a.pdf) since 2005.  Even when not being used for a security purpose, it causes difficulty in justifying it esp. when going for compliance.
* not SHA1
  * [SHA1 is currently allowed for non-digital signature operations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar1.pdf), but the US government is [pushing migration away from it](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) and will completely avoid it by 2030.
  * The US government will not purchase any software that contains SHA1 starting from 2030.  This will have implications for FedRAMP compliance.


### password hashing
* Argon2
* Bcrypt or Scrypt
* maybe PBKDF2 (only allowed algo in FedRAMP)


### Non-password Cryptographic Hashing
* SHA2 family of functions (typically SHA-256)
* MurmurHash ?



## cryptographically secure PRNG
...


## TOSORT
* https://science.slashdot.org/story/20/11/10/1922225/computer-scientists-achieve-crown-jewel-of-cryptography