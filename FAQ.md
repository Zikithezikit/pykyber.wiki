### Which class should I use?

`ML_KEM_768`, unless you have a reason for another one. [Choosing an algorithm](Choosing-an-algorithm) has a drawing for that.

### Has it been audited?

Not by an independent party. It passes the official test vectors of NIST and others, on every pull request. [Security status](Security-status) says what was checked and what wasn't.

### Is it FIPS 140-3 validated?

No. It implements FIPS 203 and passes the NIST vectors, but the module isn't validated. So it can't meet a requirement for a validated module by itself.

### Is it constant time?

The code is written to be, and it was checked in several ways, but there is no promise. The [details](Security-status) are for the compilers and machines that are named there.

### How do I encrypt a message?

With [HPKE](API-reference#hpke), from 3.5.1. `suite.seal(public_key, message)` gives you `enc` and the ciphertext, and `suite.open(enc, keypair, ciphertext)` gives the message back. That's safer than using the shared secret with a cipher yourself.

### How do I store a key?

As a [key file](API-reference#key-files): `ML_KEM_768.to_pkcs8(keypair, pem=True)` writes a private key that OpenSSL 3.5 can read, and `ML_KEM_768.from_pkcs8(data)` reads one. `ML_KEM_768_X25519` has the same methods. The file isn't encrypted, so keep it as safe as the key.

The other hybrids have no key files. Store their `secret_key`, which is a 32-byte seed. `ML_KEM_768_P256(seed=secret_key)` gives the key pair back. Store the name of the class with it, and never use one seed with two classes, because their keys would share their secrets.

### Can ML-KEM talk to Kyber?

No. Both sides get 32 bytes, and the bytes differ, without an error. See [Moving from Kyber](Migration).

### Can the hybrids talk to a TLS server?

No. `ML_KEM_768_X25519` has the same sizes as the TLS group `X25519MLKEM768`, but makes another secret. For TLS there are the [`TLS_` classes](API-reference#tls-13-groups). They do the key exchange, and the rest of TLS is up to your stack.

### Does it work on Python 3.10 or older?

`pip install pykyber` on Python 3.8, 3.9 and 3.10 installs 2.1.x. It has ML-KEM, but no hybrids, no TLS groups, no key files and no HPKE. It gets security fixes until 2027-12-04.

### Does it run on Android?

Yes. There is a wheel for each version of Python from 3.11 to 3.15, on arm64, armv7 and x86_64. For 2.x, take 2.1.1, which has them for Python 3.8 to 3.14.

### Can I use it from several threads?

Yes, and from 3.3 the calls run in parallel. A key pair can be shared. For HPKE and for several processes, read [Threads and processes](API-reference#threads-and-processes).

### How do I report a vulnerability?

In private, as described in [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md). Please don't open a public issue for it.
