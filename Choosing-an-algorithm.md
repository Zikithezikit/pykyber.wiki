Use `ML_KEM_768` unless you have a reason to pick another class. It's the parameter set that NIST recommends.

![For a TLS 1.3 stack, take one of the TLS classes. If the other side still uses Kyber, take the Kyber classes for now. If you don't want a second algorithm in case ML-KEM breaks, take ML_KEM_768. If you do, and its curve has to be P-256 or P-384, take ML_KEM_768_P256 or ML_KEM_1024_P384. Otherwise take ML_KEM_768_X25519.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/choose.png)

| Class | What it is | Public key, bytes | Ciphertext, bytes | One exchange |
| --- | --- | --- | --- | --- |
| `ML_KEM_512` | ML-KEM, security category 1 (like AES-128) | 800 | 768 | 0.11 ms |
| `ML_KEM_768` | ML-KEM, security category 3 (like AES-192) | 1184 | 1088 | 0.19 ms |
| `ML_KEM_1024` | ML-KEM, security category 5 (like AES-256) | 1568 | 1568 | 0.28 ms |
| `ML_KEM_768_X25519` | ML-KEM-768 and X25519 | 1216 | 1120 | 0.46 ms |
| `ML_KEM_768_P256` | ML-KEM-768 and P-256 | 1249 | 1153 | 1.31 ms |
| `ML_KEM_1024_P384` | ML-KEM-1024 and P-384 | 1665 | 1665 | 4.05 ms |
| `TLS_X25519_ML_KEM_768` | The same two, for TLS 1.3 | 1216 | 1120 | 0.37 ms |
| `TLS_P256_ML_KEM_768` | The same two, for TLS 1.3 | 1249 | 1153 | 1.06 ms |
| `TLS_P384_ML_KEM_1024` | The same two, for TLS 1.3 | 1665 | 1665 | 3.24 ms |

One exchange is a key pair, an encapsulation and a decapsulation, on the desktop machine of the [Performance](Performance) page.

![The public key and the ciphertext together are 64 bytes for X25519 alone, 1568 for ML_KEM_512, 2272 for ML_KEM_768, 2336 with X25519, 2402 with P-256, 3136 for ML_KEM_1024 and 3330 with P-384.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/sizes.png)

## Rules for every class

- Both sides must use the same class. A mix of Kyber and ML-KEM doesn't raise an error: both sides get 32 bytes, and the bytes differ.
- Store the class name next to every key. Keys of different classes can have the same size, so the bytes don't tell you which class made them.
- The shared secret doesn't prove who you are talking to. Get public keys from a source you trust, or sign them.

## The hybrids

A hybrid runs ML-KEM and a classical curve, and hashes the two results into one 32-byte secret. That secret is safe as long as one of the two holds.

`ML_KEM_768_X25519`, also called X-Wing, is the smallest and fastest of the three. The two with NIST curves are for systems where the classical part has to be P-256 or P-384.

- None of the three is an RFC yet, and none is a NIST standard. If a final document differs from the draft, keys and ciphertexts that you store now won't work with it. Each class names its draft in `SPEC`.
- If your requirement is FIPS 203, use one of the `ML_KEM` classes without a curve.
- They don't work together with the TLS groups below, even where the sizes match.

## The TLS 1.3 groups

These three do the key exchange of the hybrid groups of RFC 10024, and nothing else. PyKyber isn't a TLS stack.

| Class | Group in TLS | Code point | Shared secret |
| --- | --- | --- | --- |
| `TLS_X25519_ML_KEM_768` | `X25519MLKEM768` | 4588 | 64 bytes |
| `TLS_P256_ML_KEM_768` | `SecP256r1MLKEM768` | 4587 | 64 bytes |
| `TLS_P384_ML_KEM_1024` | `SecP384r1MLKEM1024` | 4589 | 80 bytes |

The shared secret is the two parts side by side, not a hash of them. It's the input of the TLS key schedule and must not be used for anything else. Make a new key pair for every handshake. The details are in the [API reference](API-reference#tls-13-groups).

## Kyber

`Kyber512`, `Kyber768` and `Kyber1024` are the old round-3 Kyber. They're deprecated, and only there to talk to somebody who still uses Kyber or to read data that was made with it. See [Moving from Kyber](Migration).
