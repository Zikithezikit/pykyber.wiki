### Is PyKyber FIPS 140-3 validated?

No. It implements FIPS 203 and passes the NIST ACVP vectors, but the module is not CMVP validated, so it cannot by itself meet a requirement for a validated module.

### Has it been audited?

Not by an independent party. It is tested against the NIST ACVP, C2SP CCTV and Wycheproof vectors and against other implementations, on every commit. [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md) lists what was checked, what was fixed and what is still open.

### Is it constant time?

There is no constant-time claim. Secret-dependent branches and divisions were reviewed and removed, and the results are in [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md). The checks cover the compilers and machines listed there.

### Does it work on Python 3.10 or older?

`pip install pykyber` on Python 3.8, 3.9 and 3.10 installs 2.1.x, which has ML-KEM but not the hybrids. 2.x gets security fixes until 2027-12-04.

### Can ML-KEM talk to Kyber?

No. They derive keys and secrets differently, and a mixed connection fails silently: both sides get 32 bytes, and the bytes differ. See the [migration guide](https://github.com/Zikithezikit/pykyber/blob/main/docs/migration.md).

### Can the hybrid classes talk to a TLS peer?

No. `ML_KEM_768_X25519` has the key and ciphertext sizes of the TLS group `X25519MLKEM768`, but TLS uses the two secrets side by side and X-Wing hashes them into one. The same goes for `ML_KEM_768_P256` and `ML_KEM_1024_P384` and the groups `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`.

From 3.2 the classes `TLS_X25519_ML_KEM_768`, `TLS_P256_ML_KEM_768` and `TLS_P384_ML_KEM_1024` do the key exchange of those three groups (RFC 10024). They give you the shares and the shared secret; the handshake around them is up to your TLS stack. See [Choosing an algorithm](Choosing-an-algorithm#the-tls-13-groups).

### How do I store and load a key?

`keypair.to_dict()` gives the public and secret key as hex. `from_keys(public_key, secret_key)` takes the two as bytes and raises `KeyPairMismatchError` if they do not belong together. For the three hybrid classes the secret key is the 32-byte seed. Store the class name with the key. Details are in the [API reference](https://github.com/Zikithezikit/pykyber/blob/main/docs/api.md).

From 3.4 the ML-KEM classes also read and write the standard key files of RFC 9935, the ones OpenSSL 3.5 and the `cryptography` package use. `ML_KEM_768.to_pkcs8(keypair, pem=True)` writes the private key as PKCS#8, in the seed form when the key pair has its seed, and `ML_KEM_768.from_pkcs8(data)` reads PKCS#8 in any of its three forms, so a key from `openssl genpkey -algorithm ML-KEM-768` loads directly. `to_spki` and `from_spki` do the same for public keys. From 3.5 `ML_KEM_768_X25519` has the same four methods, for the X-Wing key files of its draft; like the class, that format may change with the draft. The other two hybrids and the TLS groups have no key format yet.

### How do I encrypt a message to a public key?

From 3.5.1, with HPKE (RFC 9180) in `pykyber.hpke`, over the three ML-KEM classes and the three hybrids. `Suite(pykyber.ML_KEM_768, KDF.HKDF_SHA256, AEAD.AES_128_GCM).seal(public_key, message, info=b"my app")` returns `(enc, ciphertext)`, and `open(enc, keypair, ciphertext, info=b"my app")` on the same suite gives the message back. That is safer than feeding the shared secret into a key derivation and cipher of your own. The KEM identifiers come from draft-ietf-hpke-pq-05, so messages may not open in implementations of the final RFC. Details are in the [API reference](https://github.com/Zikithezikit/pykyber/blob/main/docs/api.md#hpke-pykyberhpke).

### Does it run on Android?

Yes, from 3.0: there is a wheel for each Python version from 3.11 to 3.15 on arm64, armv7 and x86_64. On the 2.x line that is so from 2.1.1, for Python 3.8 to 3.14; the Android wheels of 2.1.0 load with Python 3.9 only.

### Can I use it from several threads?

Yes. From 3.3 the ML-KEM, hybrid and TLS classes release the GIL while they work, so calls in different threads run in parallel, and a key pair can be shared between threads. Free-threaded Python 3.14 has its own wheels. The deprecated Kyber classes still hold the GIL. An HPKE context from 3.5.1 can be shared as well: a lock keeps its messages in order. Processes are different: a process made by `os.fork()` needs a context of its own, and from 3.5.2 `seal` raises an error in a forked copy, because both processes would use the same nonce (3.5.3 closes a gap in that check). `seal` cannot notice a process or a virtual machine that was restored from a snapshot, so don't snapshot a sender's context.

### How do I report a vulnerability?

Privately, as described in [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md). Please do not open a public issue for it.
