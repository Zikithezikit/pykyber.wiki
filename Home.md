PyKyber is post-quantum key encapsulation for Python: ML-KEM (FIPS 203) and hybrids of ML-KEM with X25519, P-256 or P-384, written in Rust with no Python dependencies. From 3.2 it also has the key exchange of the three TLS 1.3 hybrid groups of RFC 10024. ML-KEM keys can be saved and loaded as the PKCS#8 and SubjectPublicKeyInfo files of RFC 9935 (from 3.4), and X-Wing keys as the files of its draft (from 3.5). From 3.5.1, `pykyber.hpke` encrypts messages to an ML-KEM or hybrid public key with HPKE (RFC 9180).

```bash
pip install pykyber
```

Python 3.11 or newer. Wheels cover Linux, macOS, Windows and Android, and from 3.3 free-threaded Python 3.14 on Linux, macOS and Windows.

```python
import pykyber

alice = pykyber.ML_KEM_768()                               # Alice makes a keypair
bob = pykyber.ML_KEM_768.encapsulate(alice.public_key)     # Bob encapsulates against her public key
secret = alice.decapsulate(bob.ciphertext)                 # Alice recovers the same 32-byte secret
assert secret == bob.shared_secret
```

## On this wiki

- [Choosing an algorithm](Choosing-an-algorithm): which class to use, and when a hybrid is worth it
- [FAQ](FAQ): validation, audits, old Python versions, storing keys

## In the repository

The reference is kept next to the code and versioned with it:

- [API reference](https://github.com/Zikithezikit/pykyber/blob/main/docs/api.md)
- [Using PyKyber in a company](https://github.com/Zikithezikit/pykyber/blob/main/docs/enterprise.md): licensing, dependencies, supply chain, security status
- [Migration](https://github.com/Zikithezikit/pykyber/blob/main/docs/migration.md): upgrading to 3.0, 3.1, 3.2, 3.3, 3.4, 3.5, 3.5.1, 3.5.2, 3.5.3 and 3.5.4, and moving from Kyber to ML-KEM
- [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md): how to report a vulnerability, and the log of what was checked
- [CHANGELOG](https://github.com/Zikithezikit/pykyber/blob/main/CHANGELOG.md)
