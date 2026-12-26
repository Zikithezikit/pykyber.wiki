PyKyber lets two programs agree on a secret, and encrypt messages to each other, in a way that quantum computers aren't expected to break. It's ML-KEM (FIPS 203), the NIST standard that came out of Kyber, written in Rust for Python 3.11 and newer.

![Alice makes a key pair and sends the public key, 1184 bytes. Bob makes a secret and a ciphertext, 1088 bytes. Alice opens the ciphertext with her secret key. Both have the same 32 bytes.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/exchange.png)

```bash
pip install pykyber
```

```python
import pykyber

alice = pykyber.ML_KEM_768()
bob = pykyber.ML_KEM_768.encapsulate(alice.public_key)  # Bob only needs her public key
secret = alice.decapsulate(bob.ciphertext)  # the same 32 bytes as bob.shared_secret
```

Nothing here proves who Alice is, so Bob has to get her public key from a source he trusts. To encrypt a message right away, use [HPKE](API-reference#hpke).

| Page | What it answers |
| --- | --- |
| [How it works](How-it-works) | What the two sides do, step by step, in drawings |
| [Inside the bytes](Inside-the-bytes) | What is in a key, a ciphertext, a TLS key share, a message and a key file |
| [Choosing an algorithm](Choosing-an-algorithm) | Which class fits, how big its keys are and how fast it is |
| [API reference](API-reference) | Every class, method and error, with examples |
| [FAQ](FAQ) | Short answers on audits, old Python versions, storing keys and threads |
| [Moving from Kyber](Migration) | How to switch from the `Kyber` classes to ML-KEM |
| [Upgrading](Upgrading) | What to check for each version |
| [Performance](Performance) | All the timings, next to two other libraries |
| [Testing](Testing) | Which official test vectors run |
| [Security status](Security-status) | What was checked, and what wasn't |
| [Using PyKyber in a company](Using-PyKyber-in-a-company) | Licenses, dependencies, platforms and releases |

In the repository there are the [README](https://github.com/Zikithezikit/pykyber#readme), the [changelog](https://github.com/Zikithezikit/pykyber/blob/main/CHANGELOG.md), and [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md) with the log of every security check and how to report a vulnerability.
