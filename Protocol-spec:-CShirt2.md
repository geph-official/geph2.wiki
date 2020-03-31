# Protocol spec: CShirt2 (unfinished)

## Overview

CShirt2 is an obfuscation protocol in the same family as ScrambleSuit. Some features:

- Inherently resilient agaisnt active probing attacks
- Passive security even with leaked secret
- Easily improvable padding mechanism

CShirt2's authentication and obfuscation mechanism rely on a preshared secret key, `cookie`. We use the [UniformDH](https://github.com/NullHypothesis/obfsproxy/blob/master/doc/obfs3/obfs3-protocol-spec.txt) key exchange over [group 5 from RFC3526](https://tools.ietf.org/html/rfc3526).

## Initial handshake

### Client hello

The client first derives `ephCookie = blake2b_256(m=cookie, key=printf("%d", unix_epoch() / 30)`. This is an _ephemeral cookie_ that changes every 30 seconds.

Then, the client sends a client hello:

```
(myPK, mySK) <- uniformdh_generate()
send(myPK)
myPKMAC <- blake2b_256(myPK, ephCookie)
send(0 to 256 bytes of random padding)
send(myPKMAC)
```

### Server hello

After receiving the client hello, the server processes it and creates a server hello:

```
theirPK <- read()
theirPKMAC <- read_until_last_32_bytes_are_valid_mac(theirPK)
(myPK, mySK) <- uniformdh_generate()
send(myPK)
```

### Key derivation

After the initial exchange of messages, both client and server will have `myPK, mySK, theirPK`. This lets them derive the Diffie-Hellman shared secret `sharedSec = uniformdh_ssecret(mySK, theirPK)`.

Then, the two symmetric keys for transport are derived:

**TBD**
