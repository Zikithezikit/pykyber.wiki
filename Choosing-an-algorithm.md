Use `ML_KEM_768` unless you have a reason to pick another class. It is NIST's default parameter set.

| Class | What it is | Pick it when |
|-------|------------|--------------|
| `ML_KEM_768` | ML-KEM, FIPS 203, security category 3 | You have no special requirement |
| `ML_KEM_512` | ML-KEM, security category 1 | Key and ciphertext size matter more than margin |
| `ML_KEM_1024` | ML-KEM, security category 5 | A policy asks for the highest category |
| `ML_KEM_768_X25519` | X-Wing: ML-KEM-768 combined with X25519 | You want the secret to hold even if one of the two is broken |
| `ML_KEM_768_P256` | ML-KEM-768 combined with ECDH on P-256 (from 3.1) | You want a hybrid and the classical part has to be a NIST curve |
| `ML_KEM_1024_P384` | ML-KEM-1024 combined with ECDH on P-384 (from 3.1) | The same, where a policy asks for category 5 and P-384 |
| `TLS_X25519_ML_KEM_768`, `TLS_P256_ML_KEM_768`, `TLS_P384_ML_KEM_1024` | The TLS 1.3 groups of RFC 10024 (from 3.2) | You are building or testing a TLS stack |
| `Kyber512`, `Kyber768`, `Kyber1024` | Round-3 Kyber, deprecated | Only to talk to a peer or read data that still uses Kyber |

Sizes and timings for each class are in the [README](https://github.com/Zikithezikit/pykyber#sizes).

## The hybrids

A hybrid runs ML-KEM and an elliptic-curve key exchange and hashes both results into one 32-byte secret. The secret holds as long as one of the two does. In all three classes the secret key is a 32-byte seed.

If nothing forces a curve on you, take `ML_KEM_768_X25519`. It is the smallest of the three and its specification is the furthest along. The two NIST-curve classes are for systems where the classical part must be P-256 or P-384.

The curve work dominates the cost. On the machine the README timings come from, a call takes up to 0.2 ms with X25519, 0.5 ms with P-256 and 1.6 ms with P-384, against 0.07 ms for `ML_KEM_768` alone.

| Class | Public key | Ciphertext | Specification |
|-------|------------|------------|---------------|
| `ML_KEM_768_X25519` | 1216 bytes | 1120 bytes | `draft-connolly-cfrg-xwing-kem-11` |
| `ML_KEM_768_P256` | 1249 bytes | 1153 bytes | `draft-irtf-cfrg-concrete-hybrid-kems-04` |
| `ML_KEM_1024_P384` | 1665 bytes | 1665 bytes | `draft-irtf-cfrg-concrete-hybrid-kems-04` |

Check these before you choose one:

- None of the three is an RFC yet. Keys and ciphertexts you store may not work with the final documents. The draft behind the two NIST-curve classes is still being revised, so they are the more likely to change. Each class names its draft in `SPEC`.
- They do not interoperate with the TLS groups `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`. TLS uses the two secrets side by side, and these classes hash them into one. For the TLS groups, use the `TLS_*` classes below.
- They are not NIST standards. If your requirement is FIPS 203, use an `ML_KEM_*` class.
- With the two NIST-curve classes, `decapsulate` raises `DecapsulationError` when the curve point in the ciphertext is not on the curve. Any other wrong ciphertext gives a different secret without an error, as with ML-KEM.

## The TLS 1.3 groups

From 3.2 there is one class for each hybrid group of RFC 10024. They do the key exchange of the group and nothing else: PyKyber is not a TLS stack.

| Class | TLS group (`ALGORITHM`) | Code point | Client share | Server share | Shared secret |
|-------|-------------------------|------------|--------------|--------------|---------------|
| `TLS_X25519_ML_KEM_768` | `X25519MLKEM768` | 4588 | 1216 bytes | 1120 bytes | 64 bytes |
| `TLS_P256_ML_KEM_768` | `SecP256r1MLKEM768` | 4587 | 1249 bytes | 1153 bytes | 64 bytes |
| `TLS_P384_ML_KEM_1024` | `SecP384r1MLKEM1024` | 4589 | 1665 bytes | 1665 bytes | 80 bytes |

An instance is the client's key share, `encapsulate` is the server's step and `decapsulate` the client's.

- The shared secret is the two component secrets side by side, not a hash of them. Feed it to the TLS key schedule and to nothing else.
- Make a new key share for every handshake. The secret key holds the ML-KEM decapsulation key and the curve private key in a layout of PyKyber's own, so do not store it or pass it to another library.
- `encapsulate` and `decapsulate` raise an error for a share whose curve part is not a point on the curve, and for an X25519 share that gives an all-zero secret.
- RFC 10024 has no test vectors. The tests exchange keys with OpenSSL's own groups and with a peer built from the `cryptography` package.

## Rules that apply to every class

- Both sides must use the same class. A mismatch between Kyber and ML-KEM does not raise an error: decapsulation returns 32 bytes that are not the other side's secret.
- Keys from different families can have the same size, so bytes alone do not say which class made them. Store the algorithm name next to the key.
