What the bytes of keys, ciphertexts, key shares, messages and files mean, and where each part starts.

[ML-KEM](#ml-kem) · [Down to the bits](#down-to-the-bits) · [Hybrids](#hybrids) · [TLS key shares](#tls-key-shares) · [HPKE messages](#hpke-messages) · [Key files](#key-files)

## ML-KEM

![The seed is d and z. The public key is t and rho. The secret key is s, the public key, its hash and z. The ciphertext is c1 and c2. The shared secret is K.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-ml-kem.png)

The secret key contains the whole public key, and a hash of it that shows damage. The other two parameter sets have the same parts in other sizes:

| Bytes | ML-KEM-512 | ML-KEM-768 | ML-KEM-1024 |
| --- | --- | --- | --- |
| Public key: `t`, `rho` | 768 + 32 | 1152 + 32 | 1536 + 32 |
| Secret key: `s`, public key, hash, `z` | 768 + 800 + 32 + 32 | 1152 + 1184 + 32 + 32 | 1536 + 1568 + 32 + 32 |
| Ciphertext: `c1`, `c2` | 640 + 128 | 960 + 128 | 1408 + 160 |

You can take a key apart yourself:

```python
import hashlib

import pykyber

alice = pykyber.ML_KEM_768()
s, public_key = alice.secret_key[:1152], alice.secret_key[1152:2336]
key_hash, z = alice.secret_key[2336:2368], alice.secret_key[2368:]

assert public_key == alice.public_key
assert key_hash == hashlib.sha3_256(public_key).digest()
assert z == alice.seed[32:]
```

## Down to the bits

![The public key is three polynomials of 384 bytes and rho. A polynomial is 256 numbers of 12 bits. Two numbers fill three bytes, the lowest bit first.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-numbers.png)

`s` is packed the same way. The numbers in a ciphertext are rounded, so they need fewer bits: 10 in `c1` and 4 in `c2`, or 11 and 5 in ML-KEM-1024.

## Hybrids

![In the public key and the ciphertext of the hybrids, the ML-KEM part comes first and the X25519 key or the curve point last. The secret key is a seed of 32 bytes.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-hybrid.png)

A P-256 or P-384 point is not compressed: it's the byte `04`, then the two coordinates of 32 or 48 bytes.

## TLS key shares

![A key share is the group in 2 bytes, the length in 2 bytes, and the key_exchange value. X25519MLKEM768 puts ML-KEM first. SecP256r1MLKEM768 and SecP384r1MLKEM1024 put the curve point first.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-tls.png)

PyKyber gives you `key_exchange`, and your TLS stack puts the four bytes in front:

```python
import struct

import pykyber

group = pykyber.TLS_X25519_ML_KEM_768
client = group()
key_share = struct.pack(">HH", group.CODE_POINT, len(client.public_key)) + client.public_key
assert key_share[:4] == bytes.fromhex("11 ec 04 c0")
```

The shared secret has its parts in the same order:

| Group | First | Then |
| --- | --- | --- |
| `X25519MLKEM768` | ML-KEM secret, 32 bytes | X25519 secret, 32 bytes |
| `SecP256r1MLKEM768` | P-256 secret, 32 bytes | ML-KEM secret, 32 bytes |
| `SecP384r1MLKEM1024` | P-384 secret, 48 bytes | ML-KEM secret, 32 bytes |

## HPKE messages

![One message is enc and the ciphertext, which is the encrypted message and a tag of 16 bytes. For several messages, enc is sent once. The nonce is the base nonce XOR the message number, and is never sent.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-hpke.png)

The ciphertext is 16 bytes longer than the message. HPKE doesn't say how to put `enc` and the ciphertexts on the wire, so that's up to you. The size of `enc` depends on the class:

| Class | `enc` |
| --- | --- |
| `ML_KEM_512` | 768 bytes |
| `ML_KEM_768` | 1088 bytes |
| `ML_KEM_1024` | 1568 bytes |
| `ML_KEM_768_X25519` | 1120 bytes |
| `ML_KEM_768_P256` | 1153 bytes |
| `ML_KEM_1024_P384` | 1665 bytes |

## Key files

![A private key file is a DER sequence with a version, the OID of ML-KEM-768 and the seed, 86 bytes. A public key file has the OID and the public key, 1206 bytes. A private key can hold the seed, the expanded key or both.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/bytes-key-files.png)

`to_pkcs8` writes the seed form if the key pair has its seed, which every key pair has that PyKyber made. After `from_keys` there is no seed, and it writes the expanded key.

The bytes in the grey and blue boxes are hex, and always the same for ML-KEM-768. PEM files hold the same bytes as Base64 text.

The private key file of `ML_KEM_768_X25519` has the same frame with its own OID, and the 32-byte secret key directly in the key field. That makes 54 bytes.
