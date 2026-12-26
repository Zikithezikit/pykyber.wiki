Everything is in the module `pykyber`, except HPKE, which is in `pykyber.hpke`. The examples run as they are.

[ML-KEM](#ml-kem) · [Key pairs and results](#key-pairs-and-results) · [Key files](#key-files) · [Hybrids](#hybrids) · [TLS 1.3 groups](#tls-13-groups) · [HPKE](#hpke) · [Errors](#errors) · [Threads and processes](#threads-and-processes) · [Kyber](#kyber-deprecated) · [Version](#version)

## ML-KEM

`ML_KEM_512`, `ML_KEM_768` and `ML_KEM_1024` are the three parameter sets of FIPS 203. They work the same way.

![UML class diagram. ML_KEM_768 has the sizes and the methods encapsulate, decapsulate, from_keys, to_pkcs8, from_pkcs8, to_spki and from_spki. It makes MlKemKeypair and MlKemEncapsulationResult objects. HybridKeypair and TlsKeypair are subclasses of MlKemKeypair, and the results have the same two subclasses.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/class-ml-kem.png)

```python
import pykyber

alice = pykyber.ML_KEM_768()  # a new key pair
bob = pykyber.ML_KEM_768.encapsulate(alice.public_key)  # a secret and its ciphertext
secret = pykyber.ML_KEM_768.decapsulate(bob.ciphertext, alice.secret_key)
assert secret == bob.shared_secret
```

| Call | What you get |
| --- | --- |
| `ML_KEM_768(seed=None)` | A new [key pair](#key-pairs-and-results) |
| `ML_KEM_768.encapsulate(public_key)` | A [result](#key-pairs-and-results) with a shared secret and the ciphertext to send |
| `ML_KEM_768.decapsulate(ciphertext, secret_key)` | The shared secret, as `bytes` |
| `ML_KEM_768.from_keys(public_key, secret_key)` | A key pair from keys you already have |

Keys and ciphertexts are `bytes`. You can also pass the object that holds them: `encapsulate(alice)` uses the public key of that key pair. A `bytearray`, a `memoryview` or hex text raises `InvalidInputError`.

| Bytes | `ML_KEM_512` | `ML_KEM_768` | `ML_KEM_1024` |
| --- | --- | --- | --- |
| `PUBLIC_KEY_SIZE` | 800 | 1184 | 1568 |
| `SECRET_KEY_SIZE` | 1632 | 2400 | 3168 |
| `CIPHERTEXT_SIZE` | 768 | 1088 | 1568 |
| `SHARED_SECRET_SIZE` | 32 | 32 | 32 |
| `SEED_SIZE` | 64 | 64 | 64 |

`ALGORITHM` is the name as text, for example `"ML-KEM-768"`.

### Seeds

A 64-byte `seed` always gives the same keys. It's `d || z` in FIPS 203 (Algorithm 16). Without one, the operating system's random generator picks it. Either way the key pair keeps it in `seed`. Treat it like the secret key, because the secret key can be made from it.

### A wrong ciphertext gives no error

If the ciphertext was changed, or made for another key, `decapsulate` returns a different secret that looks just as random. FIPS 203 wants it that way. You notice it when the two sides try to use their secrets.

### Checks

| Call | What it checks | Error |
| --- | --- | --- |
| `encapsulate` | The public key (FIPS 203 section 7.2) | `InvalidEncapsulationKeyError` |
| `decapsulate` | The hash inside the secret key (section 7.3) | `InvalidDecapsulationKeyError` |
| `from_keys` | Both of these, and that the two keys belong together, with one encapsulation and decapsulation as a test | The two above, or `KeyPairMismatchError` |

The last 32 bytes of the secret key can't be checked without the seed. If they are damaged, only the secret for a wrong ciphertext changes.

## Key pairs and results

| Key pair | |
| --- | --- |
| `public_key`, `secret_key` | The keys as `bytes` |
| `public_key_hex`, `public_key_b64`, `secret_key_hex`, `secret_key_b64` | The keys as text |
| `seed` | What the keys were made from. ML-KEM: 64 bytes, or `None` after `from_keys` or a key file without a seed. Hybrids: the 32-byte secret key. TLS groups: always `None` |
| `algorithm` | For example `"ML-KEM-768"` |
| `decapsulate(ciphertext)` | The shared secret |
| `encapsulate()` | A result for its own public key |
| `to_dict()` | `public_key` and `secret_key` in hex, without the seed |

| Result of `encapsulate` | |
| --- | --- |
| `ciphertext`, `shared_secret` | `bytes` |
| `ciphertext_hex`, `ciphertext_b64`, `shared_secret_hex`, `shared_secret_b64` | The same as text |
| `algorithm` | For example `"ML-KEM-768"` |
| `to_dict()` | `ciphertext` and `shared_secret` in hex |

Both can be unpacked:

```python
import pykyber

public_key, secret_key = pykyber.ML_KEM_768()
ciphertext, shared_secret = pykyber.ML_KEM_768.encapsulate(public_key)
```

For type hints there are `MlKemKeypair` and `MlKemEncapsulationResult`, `HybridKeypair` and `HybridEncapsulationResult`, and `TlsKeypair` and `TlsEncapsulationResult`, all in `pykyber`.

## Key files

The ML-KEM classes read and write the key files of RFC 9935 (from 3.4). OpenSSL 3.5 uses the same files. The `cryptography` package reads the seed form only, and has no ML-KEM-512.

```python
import pykyber

keypair = pykyber.ML_KEM_768()
private_pem = pykyber.ML_KEM_768.to_pkcs8(keypair, pem=True)  # as secret as the key
public_pem = pykyber.ML_KEM_768.to_spki(keypair, pem=True)

loaded = pykyber.ML_KEM_768.from_pkcs8(private_pem)
public_key = pykyber.ML_KEM_768.from_spki(public_pem)
assert loaded.secret_key == keypair.secret_key
assert public_key == keypair.public_key
```

| Call | What you get |
| --- | --- |
| `to_pkcs8(secret_key, *, pem=False)` | The private key as DER, or as PEM. Both are `bytes` |
| `from_pkcs8(data)` | A key pair. `data` is DER as `bytes`, or PEM as `bytes` or `str` |
| `to_spki(public_key, *, pem=False)` | The public key as DER or PEM |
| `from_spki(data)` | The public key as raw `bytes`. It's checked when you use it |

[Inside the bytes](Inside-the-bytes#key-files) shows what is in these files. A key made with `openssl genpkey -algorithm ML-KEM-768 -out key.pem` loads directly. RFC 9935 allows three forms of the private key:

| Form | When PyKyber writes it | When PyKyber reads it |
| --- | --- | --- |
| Seed | The key pair has its seed | The keys are made from the seed |
| Expanded key | It hasn't, or you passed raw bytes | The checks of `from_keys` run, and `seed` is `None` |
| Both, OpenSSL's default | Never | The two must match, or you get a `KeyPairMismatchError` |

Reading a file with both and writing it again gives the seed form.

Anything else raises `InvalidInputError`: the key of another class, extra fields or bytes, or PEM with another label.

`ML_KEM_768_X25519` has the same four methods (from 3.5), for the files of the X-Wing draft (section 5.8, OID 1.3.6.1.4.1.62253.25722). The private file holds the 32-byte secret key. That format can change with the draft, and neither OpenSSL nor `cryptography` reads it. The other hybrids and the TLS groups have no key files, because their documents don't define any.

## Hybrids

A hybrid combines ML-KEM with a classical curve, and its secret is safe as long as one of the two holds. The calls are those of ML-KEM.

```python
import pykyber

alice = pykyber.ML_KEM_768_X25519()
bob = pykyber.ML_KEM_768_X25519.encapsulate(alice.public_key)
assert alice.decapsulate(bob.ciphertext) == bob.shared_secret

again = pykyber.ML_KEM_768_X25519(seed=alice.secret_key)  # the secret key is the seed
assert again.public_key == alice.public_key
```

| | `ML_KEM_768_X25519` | `ML_KEM_768_P256` | `ML_KEM_1024_P384` |
| --- | --- | --- | --- |
| `PUBLIC_KEY_SIZE` | 1216 | 1249 | 1665 |
| `SECRET_KEY_SIZE`, `SEED_SIZE` | 32 | 32 | 32 |
| `CIPHERTEXT_SIZE` | 1120 | 1153 | 1665 |
| `SHARED_SECRET_SIZE` | 32 | 32 | 32 |
| `ALGORITHM` | `"X-Wing"` | `"MLKEM768-P256"` | `"MLKEM1024-P384"` |
| `SPEC` | `"draft-connolly-cfrg-xwing-kem-11"` | `"draft-irtf-cfrg-concrete-hybrid-kems-04"` | the same |
| Available from | 3.0 | 3.1 | 3.1 |

In a key and in a ciphertext, the ML-KEM part comes first. After it comes the X25519 key (32 bytes) or the uncompressed curve point (65 or 97 bytes).

- The secret key is a 32-byte seed. The keys are made from it again on every use, so `seed` and `secret_key` are the same bytes.
- Use a seed with one class only. The three classes expand it in the same way, so keys from one seed share their secrets.
- All three follow Internet-Drafts. If a final document differs, the keys and ciphertexts of today won't work with it. The draft of the two NIST curves is still being revised.
- `encapsulate` raises `InvalidEncapsulationKeyError` if the ML-KEM part fails its check, or if the P-256 or P-384 part isn't a point on the curve. The X25519 part isn't checked, because the draft doesn't ask for it.
- `decapsulate` raises `DecapsulationError` if the P-256 or P-384 part isn't a point on the curve. Any other wrong ciphertext gives a different secret, as with ML-KEM.
- They aren't the TLS groups of the next section, and don't work together with them.

## TLS 1.3 groups

These are the hybrid groups of RFC 10024 (from 3.2), for writing or testing a TLS 1.3 stack.

```python
import pykyber

client = pykyber.TLS_X25519_ML_KEM_768()
server = pykyber.TLS_X25519_ML_KEM_768.encapsulate(client.public_key)
assert client.decapsulate(server.ciphertext) == server.shared_secret
```

The shared secret is the two component secrets side by side (RFC 10024 section 4.3). It belongs in the TLS key schedule, which hashes it together with the handshake, and nowhere else. Outside TLS, use one of the [hybrids](#hybrids).

| Here | In TLS 1.3 |
| --- | --- |
| `client.public_key` | `key_exchange` in the client's `KeyShareEntry` |
| `encapsulate(public_key)` | The server's step |
| `server.ciphertext` | `key_exchange` in the server's `KeyShareEntry` |
| `client.decapsulate(ciphertext)` | The client's step |
| `shared_secret` | The (EC)DHE input of the key schedule |

| | `TLS_X25519_ML_KEM_768` | `TLS_P256_ML_KEM_768` | `TLS_P384_ML_KEM_1024` |
| --- | --- | --- | --- |
| `ALGORITHM`, the name in TLS | `"X25519MLKEM768"` | `"SecP256r1MLKEM768"` | `"SecP384r1MLKEM1024"` |
| `CODE_POINT` | 4588 | 4587 | 4589 |
| `PUBLIC_KEY_SIZE` | 1216 | 1249 | 1665 |
| `SECRET_KEY_SIZE` | 2432 | 2432 | 3216 |
| `CIPHERTEXT_SIZE` | 1120 | 1153 | 1665 |
| `SHARED_SECRET_SIZE` | 64 | 64 | 80 |
| Order of the parts | ML-KEM, X25519 | P-256, ML-KEM | P-384, ML-KEM |

- Make a new key pair for every handshake. These classes take no seed.
- `encapsulate` raises `InvalidEncapsulationKeyError` if the ML-KEM part fails its check, if the P-256 or P-384 part isn't a point on the curve, or if the X25519 secret is all zeros. In TLS, each of them is an `illegal_parameter` alert.
- `decapsulate` raises `DecapsulationError` for the same two problems of the curve part. A changed ML-KEM part gives a different secret, and the handshake fails at the Finished messages.
- The secret key holds the two private keys in the order of the group. That layout is PyKyber's own, so don't store it or give it to another library.
- `SPEC` is `"RFC 10024"`.

## HPKE

HPKE (RFC 9180) encrypts messages to a public key (from 3.5.1). It makes the keys and nonces for you. [How it works](How-it-works#hpke) shows the whole flow.

![UML class diagram. A Suite is made of a KEM class, a KDF and an AEAD. Its method sender gives a SenderContext with seal and export, and its method recipient gives a RecipientContext with open and export.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/class-hpke.png)

```python
import pykyber
from pykyber.hpke import AEAD, KDF, Suite

suite = Suite(pykyber.ML_KEM_768, KDF.HKDF_SHA256, AEAD.AES_128_GCM)
alice = pykyber.ML_KEM_768()

# One message. Send both parts to Alice.
enc, sealed = suite.seal(alice.public_key, b"attack at dawn", info=b"my app v1")
assert suite.open(enc, alice, sealed, info=b"my app v1") == b"attack at dawn"

# Several messages with one enc, opened in the order they were sealed.
enc, sender = suite.sender(alice.public_key, info=b"my app v1")
first, second = sender.seal(b"first"), sender.seal(b"second", aad=b"header")
recipient = suite.recipient(enc, alice, info=b"my app v1")
assert recipient.open(first) == b"first"
assert recipient.open(second, aad=b"header") == b"second"

# A secret that both sides can derive from the same context.
assert sender.export(b"label", 32) == recipient.export(b"label", 32)
```

A suite is three choices. The KEM class makes the secret. The KDF turns it into keys. The AEAD is the cipher that encrypts each message and notices every change. If you have no reason for others, take the ones above.

| Call | What you get |
| --- | --- |
| `Suite(kem, kdf, aead)` | The three algorithms. Both sides need the same ones |
| `suite.seal(public_key, plaintext, *, info=b"", aad=b"")` | `(enc, ciphertext)` for one message |
| `suite.open(enc, secret_key, ciphertext, *, info=b"", aad=b"")` | The message |
| `suite.sender(public_key, *, info=b"")` | `(enc, SenderContext)` for several messages |
| `suite.recipient(enc, secret_key, *, info=b"")` | The matching `RecipientContext` |
| `sender.seal(plaintext, *, aad=b"")` | The ciphertext of the next message |
| `recipient.open(ciphertext, *, aad=b"")` | The next message |
| `export(exporter_context, length)`, on both contexts | The same secret on both sides, at most 255 times the hash size of the KDF |

- HPKE doesn't say who sent a message. Anybody with the public key can seal one.
- `info` names your application, and both sides must pass the same. `aad` is extra data for one message. It's protected against changes but not encrypted, and you have to send it yourself.
- `open` raises `OpenError` if the key, `info` or `aad` is another one, if the message was changed, or if it's out of order. The context then still waits for the same message.
- Keys are `bytes` or key pairs of the suite's class. For ML-KEM the secret key is `secret_key`, not the 64-byte seed that the draft writes.
- The errors of the KEM come through as they are. A damaged secret key raises `InvalidDecapsulationKeyError`, and an `enc` with a wrong P-256 or P-384 point raises `DecapsulationError`. To catch them all, catch `KyberError`.
- `KDF` has `HKDF_SHA256`, `HKDF_SHA384` and `HKDF_SHA512`. `AEAD` has `AES_128_GCM`, `AES_256_GCM`, `CHACHA20_POLY1305`, and `EXPORT_ONLY`, whose contexts can only `export`. The numbers of RFC 9180 work too.
- A context can seal 2^64 - 1 messages. After that you get a `MessageLimitReachedError`.

![UML state diagram. The sender's context is ready for message n. Each seal gives a ciphertext and moves on to n + 1. In a forked copy, or after 2^64 - 1 messages, seal raises an error. The recipient's context waits for message n. Opening it moves on to n + 1, and anything else is an OpenError and changes nothing.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/hpke-states.png)

| KEM class | Name in HPKE | Identifier |
| --- | --- | --- |
| `ML_KEM_512` | ML-KEM-512 | `0x0040` |
| `ML_KEM_768` | ML-KEM-768 | `0x0041` |
| `ML_KEM_1024` | ML-KEM-1024 | `0x0042` |
| `ML_KEM_768_P256` | MLKEM768-P256 | `0x0050` |
| `ML_KEM_1024_P384` | MLKEM1024-P384 | `0x0051` |
| `ML_KEM_768_X25519` | MLKEM768-X25519 | `0x647a` |

These identifiers come from `draft-ietf-hpke-pq-05`. If the final RFC changes them, messages from today won't open there. The Kyber classes and the TLS groups have no identifier, so `Suite` refuses them.

Only the base mode is here. There is no pre-shared key mode, no `DeriveKeyPair` and none of the draft's SHAKE KDFs, and RFC 9180's authenticated modes aren't defined for these KEMs.

The keys of a context stay in the compiled module and are wiped when it's freed. [Security status](Security-status#known-limits) says what can still be in memory after a call.

## Errors

Every error for a wrong input is a `KyberError`. The name is older than ML-KEM and stayed, so that existing code keeps working.

![All errors are subclasses of KyberError: InvalidInputError and AlgorithmMismatchError for wrong calls, InvalidEncapsulationKeyError, InvalidDecapsulationKeyError and KeyPairMismatchError for keys, DecapsulationError, OpenError and MessageLimitReachedError for messages, and RandomnessError for the system.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/errors.png)

```python
import pykyber

try:
    pykyber.ML_KEM_768.encapsulate(b"too short")
except pykyber.KyberError as error:
    print(error)
```

| Error | What happened |
| --- | --- |
| `InvalidInputError` | An argument has the wrong type or length |
| `AlgorithmMismatchError` | You passed the key pair or result of another class. It's also a `TypeError` |
| `InvalidEncapsulationKeyError` | The public key is not valid, see [ML-KEM](#checks), [hybrids](#hybrids) and [TLS](#tls-13-groups) |
| `InvalidDecapsulationKeyError` | The secret key is damaged: its hash is wrong, or its curve part is no private key of the curve |
| `KeyPairMismatchError` | The public key and the secret key don't belong together |
| `DecapsulationError` | The curve part of a hybrid ciphertext or a TLS server share is not valid |
| `OpenError` | HPKE can't open the message |
| `MessageLimitReachedError` | The HPKE context has used up its message numbers |
| `RandomnessError` | The operating system's random generator failed |

## Threads and processes

You can use the ML-KEM, hybrid and TLS classes from several threads, and share a key pair between them. From 3.3 they release the GIL while they work, so the calls run in parallel. The Kyber classes are safe too, but hold the GIL.

An HPKE context can be shared between threads as well. A lock gives every message its own number. Send the messages in the order in which `seal` returned them, because the recipient has to open them in that order.

![A sender's context has a key and the next message number. After os.fork() the copy has the same key and number. The original can go on, and seal in the copy raises a KyberError.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/fork.png)

A sender's context must not be used in two processes, because both would encrypt with the same nonce, and that can give away both messages. After `os.fork()`, `seal` raises a `KyberError` in the child, so set up a new context there. It can't notice a `fork()` made by C code that also reuses the process id, or a process or virtual machine that was restored from a snapshot. Don't take snapshots while a sender's context is in use.

## Kyber (deprecated)

`Kyber512`, `Kyber768` and `Kyber1024` are round-3 Kyber. They give the same bytes as in PyKyber 1.0.5, and nothing was removed. New code should use ML-KEM, see [Moving from Kyber](Migration).

- They have the calls and the sizes of the ML-KEM classes, but their keys, ciphertexts and secrets don't fit ML-KEM.
- They take `bytes` only, not key pair objects. Every wrong argument raises a plain `KyberError`, so catch that one.
- The objects are called `Keypair` and `EncapsulationResult`. They have no `algorithm` and no `seed`, and there are no key files. The optional `seed` argument takes 64 bytes.
- The first use in a process gives one `KyberDeprecationWarning`, a `DeprecationWarning`. Python hides it if that call isn't in your main script, see [Finding the old calls](Migration#finding-the-old-calls).
- The private functions of older versions, such as `_generate_keypair` and `_encapsulate_512`, are still there. They give no warning.

## Version

`pykyber.__version__` is the installed version as text, for example `"3.5.4"` (from 3.3).
