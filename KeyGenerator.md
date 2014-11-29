### Introduction:
Provides cryptographic key generation facilities.

### Description:
//TODO

### Supported Algorithms:
###### Symmetric
- **AES**, **Serpent**, **Twofish** in **GCM**, **CCM** & **EAX** modes<br>

_Note:_ **CBC**, **PCBC**, **CFB**, **OFB**, **CTR** modes **may** be added in the future

###### Asymmetric
- **RSA** encryption scheme with **OAEP** & **SHA1**
- **Elliptic Curve** (**EC**) encryption scheme over prime fields with the following parameters:
    - **COFACTOR_OPTION** = `IncompatibleCofactorMultiplication`
    - **DHAES_MODE** = `true`
    - Supported curves:
        - secp192r1
        - secp224r1
        - secp256r1
        - secp384r1
        - secp521r1
        - brainpoolP160r1
        - brainpoolP192r1
        - brainpoolP224r1
        - brainpoolP256r1
        - brainpoolP320r1
        - brainpoolP384r1
        - brainpoolP512r1

###### Password Derivation Functions
- **PBKDF2** with **SHA256**, **SHA512**, **SHA3_256**, **SHA3_512**

### Dependencies:
CryptoPP

Internal:
- [FileLogger](https://github.com/sndnv/Syn/wiki/FileLogger)
- SaltGenerator

### Adapting to other projects:
- The 'FileLogger' internal dependency can be easily dealt with by removing all logging function calls. This will not modify the behavior of the class; they are there for debugging purposes only.

- The 'SaltGenerator' internal dependency can be removed by replacing the calls to it, in two of the `getSymmetricCryptoDataFromPassphrase` function overloads, with the code required to generate a new random salt:

`CryptoPP::AutoSeededRandomPool rnd;`<br>
`SaltData salt(size);`<br>
`rnd.GenerateBlock(salt, size);`
      