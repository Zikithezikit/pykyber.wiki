Within 3.x, every class gives the same bytes as before. A few calls behave differently, mostly because they now raise an error for something that went wrong silently. Here is what may need a look when you upgrade. The [changelog](https://github.com/Zikithezikit/pykyber/blob/main/CHANGELOG.md) has everything.

![Timeline of the versions from 2.0, which brought ML-KEM, over the hybrids, the TLS groups, threads, key files and HPKE, to the fix releases 3.5.2 to 3.5.4.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/timeline.png)

If you come from `Kyber512`, `Kyber768` or `Kyber1024`, see [Moving from Kyber](Migration).

## 3.5.4

- On Linux for IBM Z (s390x), upgrade if you use a class with P-256 or P-384. In the wheels of 3.1.0 to 3.5.3, a branch in their key operations depended on the secret.
- The s390x wheels need a z196 (from 2010) or newer. If you build for s390x yourself with a `RUSTFLAGS` variable, add `-C target-cpu=z196` to it, because the variable replaces the setting of the repository.
- On Linux and Android for ARM64, HPKE with AES-GCM no longer crashes on a processor that has AES instructions but not the ones for GCM. None is known.

## 3.5.3

- `SenderContext.seal` also raises an error in a forked process that was given the id of the process that set up the context. Every process needs a context of its own.
- Fewer copies of secrets stay in memory after a call. There is nothing to change in your code.
- If you check wheels with `gh attestation verify`, add `--source-ref refs/tags/v<version>`. Without it, the command doesn't check which branch or tag a file was built from.

## 3.5.2

- `Suite` refuses a `KDF` and an `AEAD` in the wrong order. 3.5.1 took `Suite(kem, AEAD.AES_256_GCM, KDF.HKDF_SHA256)` for a suite with HKDF-SHA384 and AES-128-GCM. To open messages that were sealed that way, name the suite it really was: `Suite(kem, KDF.HKDF_SHA384, AEAD.AES_128_GCM)`.
- `SenderContext.seal` raises an error in a process other than the one that set the context up.
- `from_pkcs8` and `from_spki` raise `InvalidInputError` for text that can't be encoded, not a `UnicodeEncodeError`.

## 3.5.1

- New: [HPKE](API-reference#hpke). The wheel contains four more cryptographic crates for it, see [Using PyKyber in a company](Using-PyKyber-in-a-company#dependencies).

## 3.5

- New: [key files](API-reference#key-files) for `ML_KEM_768_X25519`.

## 3.4

- `ML_KEM_768()` keeps its random seed in `seed`, where it was `None` before. If your code used that to tell random keys from seeded ones, it can't any more.
- New: [key files](API-reference#key-files) for the ML-KEM classes.

## 3.3

- The ML-KEM, hybrid and TLS classes run in parallel in several threads. Free-threaded Python 3.14 has its own wheels.
- The Kyber classes raise a `KyberError` where they raised a bare `TypeError`. The new error is still a `TypeError`.
- A type checker may report code that it let through before, here and in 3.2, because the types are more exact. Nothing changes when the code runs.
- New: `pykyber.__version__`.

3.3.1 has the same code. From this version on, every file on PyPI has an attestation.

## 3.2

- New: the [TLS 1.3 groups](API-reference#tls-13-groups).

## 3.1

- New: `ML_KEM_768_P256` and `ML_KEM_1024_P384`. Their `decapsulate` can raise a `DecapsulationError`. If your code handles several classes alike, catch `KyberError` there.
- Building from source needs Rust 1.87.

## 3.0

- Python 3.11 is the oldest version that works. On 3.8, 3.9 and 3.10, `pip install pykyber` installs 2.1.x, which gets security fixes until 2027-12-04.
- Android has one wheel for each version of Python from 3.11 to 3.15.
- New: `ML_KEM_768_X25519`.

## 2.1

- `from_keys` of the ML-KEM classes checks both keys and raises a `KeyPairMismatchError` if they don't belong together. Before, it looked only at the sizes.
- 2.1.1 brings the security fixes that concern 2.x, and Android wheels for each version of Python from 3.8 to 3.14.

## 2.0

- New: the ML-KEM classes. The Kyber classes are deprecated and give a warning on first use.
- `from_keys` of the Kyber classes raises a `KyberError` if the public key isn't the one inside the secret key.
- The license is MIT or Apache-2.0. Version 1.0.5 was released under the Unlicense, and still is.
