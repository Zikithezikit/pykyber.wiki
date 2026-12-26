PyKyber hasn't been audited by an independent party, and it isn't FIPS 140-3 validated. This page says what was done about timing and memory, and what wasn't. The log of every finding is in [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md), with how to report a new one.

![Grid of the checks. Reading the compiled code: parts of ML-KEM, Kyber, the hybrids and the TLS groups, HPKE not. valgrind: all. Timing of decapsulation: all but HPKE. The path on s390x: all, the hybrids through HPKE.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/checks.png)

There is no promise that PyKyber is constant-time. These checks are evidence for the builds they were made on, and another compiler or processor can behave differently.

## How the code is written

Constant-time code runs the same instructions and reads the same addresses, whatever the secret is. The Rust code is written to that rule for everything that comes from a secret key, a seed, the random bytes of an encapsulation or a decrypted message: no branch, no division and no table index depends on it. There are two exceptions, both on purpose:

- The hybrids with P-256 and P-384 make their curve key from the seed by trying numbers until one is in range, as their draft says. The time of a call shows how many tries it took, and nothing else about the key. On P-256, one key in about 4 billion takes a second try, and on P-384 practically none.
- The TLS groups stop if the X25519 secret is all zeros. The other side sees that anyway, because TLS ends the handshake.

How the parts do it:

- ML-KEM and Kyber compare the ciphertext over its whole length, and pick the right secret or the other one with a mask. That mask, and the one made from the bits of the message, go through `std::hint::black_box`. It keeps compilers from turning a mask into a branch, which happened to other Kyber code in CVE-2024-37880. Rust doesn't guarantee that, so the compiled code was read too.
- The curves come from `curve25519-dalek`, `p256` and `p384`, which are constant-time by their own documentation. For P-256 and P-384 that doesn't cover s390x and ppc64le. In the s390x wheels of 3.1.0 to 3.5.3, a branch depended on the secret. From 3.5.4 they are built for newer processors, where that step is a single instruction, and CI checks it. The ppc64le wheels of 3.5.2 took the same path for four secrets in an emulator. CI doesn't check them.
- HPKE branches only on lengths, the suite and the message number. AES-GCM and ChaCha20-Poly1305 come from crates that check the tag in constant time. AES uses the instructions of the processor, or constant-time code where there are none.

Checks of lengths, public keys, hashes of public keys and curve points take different times, and so does making the public matrix. Their inputs are public.

Python itself isn't constant-time. Compare secrets with `hmac.compare_digest`, not with `==`.

## What was measured

| Check | Result |
| --- | --- |
| Time of decapsulation for right and wrong ciphertexts, every class, 2026-12-24 | No difference found. The largest t value was 2.58, and 5 is the usual limit. |
| valgrind with the secrets marked, every class and HPKE, x86_64, 2026-12-24 | No memory address depends on a secret. Item 28 of SECURITY.md lists the jumps that it reports. They are on public data, on answers that come out anyway, or the first exception above. |
| Path through the code for four secrets, s390x in an emulator, 2026-12-24 | The same path every time |
| Divisions in the compiled code, 2026-12-14 | One in PyKyber, on a public length |

<details>
<summary>All measurements with their numbers</summary>

The first checks were made on 2026-12-04 on an Intel Core i7-7700 (Linux, x86_64), with a release build by rustc 1.95.0.

- Divisions, 2026-12-04. The extension had 1027 functions and 18 `div` or `idiv` instructions, all in the backtrace code of the Rust standard library. On 2026-12-14, with rustc 1.100.1, one was in PyKyber's code: HKDF rounds the output length up to the hash size, and both are public. The other 13 were in the standard library.
- The last select of ML-KEM. In the build of 2026-12-04 it had 8 conditional jumps, each on a length or a loop counter, and none on the result of the comparison. In the build of 2026-12-14 it picks one byte at a time and has 9, of the same kind. The bytes that held the comparison, the flag and the mask are zero before it returns. The same was read on aarch64.
- Timing of ML-KEM, 2026-12-04. 100,000 calls each with a valid ciphertext, one with a flipped bit and random bytes, for all three sizes. The largest |t| of Welch's test was 2.92. The run could have shown a difference of about 7 to 22 ns. A control with 110 to 130 ns added was flagged, with |t| up to 37.6. Repeated on 2026-12-14, the largest |t| was 1.44, and a control with 120 ns was flagged with up to 90.3.
- Timing of the TLS groups, 2026-12-04. The same method. The largest |t| was 3.05. The run could have shown about 24 ns with X25519, 103 ns with P-256 and 323 ns with P-384. A control on the X25519 group was flagged, with |t| up to 17.1.
- Timing of every class, 2026-12-24, on a build of 3.5.3. 100,000 calls per kind of ciphertext for ML-KEM, Kyber and `ML_KEM_768_X25519`, and 50,000 for the rest. The largest |t| was 2.58. The runs could have shown about 7 to 29 ns for ML-KEM and Kyber, 40 to 55 ns for the two classes with X25519, 120 and 490 ns for the TLS groups with P-256 and P-384, and 360 and 880 ns for the hybrids with these curves. Controls for ML-KEM and `ML_KEM_768_X25519` were flagged, with |t| up to 84.4 and 38.3. The other classes had no control.
- valgrind, 2026-12-22 to 2026-12-24. Decapsulation of ML-KEM and Kyber in the published x86_64 wheel of 3.5.2, and every class and HPKE in a build of 3.5.3, with the secret parts marked as undefined. A control with a leak built in was reported.
- s390x, 2026-12-24, in an emulator that recorded every executed block. ML-KEM, Kyber and the TLS groups with four secrets each, and HPKE over `ML_KEM_768` and the three hybrids with four messages each. With the setting of 3.5.4 the recordings are the same. In a build like the wheels of 3.1.0 to 3.5.3, those with P-256 and P-384 differ. This doesn't show which addresses are read, and nothing was timed on a real machine.
- Copies of secrets in memory. `python/tests/test_stack_copies.py` looks for pieces of 24 bytes of seeds, shared secrets, the secret keys of the hybrids and of Kyber, and an AES-128 key of HPKE after each call. From 3.5.3 on it finds none on x86_64, nor on aarch64 in an emulator. It doesn't look for the expanded secret key of ML-KEM or for the known limits below. It runs on Linux only. The fix wasn't tested on armv7, ppc64le and s390x, and nothing was measured on macOS and Windows. Item 28 of SECURITY.md has the details.

The compiled code of Kyber (items 7 and 8 of [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md)), of X-Wing (item 17), of the hybrids with NIST curves (item 19) and of the TLS groups (item 22) was read with rustc 1.95. For the hybrids that was the curve and the joining of the secrets, not ML-KEM again. It wasn't repeated after 3.5.3, which passes secrets around in another way. The scripts are in [scripts/security](https://github.com/Zikithezikit/pykyber/tree/main/scripts/security).

</details>

## What was not checked

- The time of key generation and encapsulation, and of HPKE. The compiled code of HPKE wasn't read.
- The wheels on PyPI. The checks were made on builds of our own, except that ML-KEM and Kyber also ran under valgrind in the published x86_64 wheel of 3.5.2. CI builds the wheels with the newest Rust, and checks one kind of jump in those for s390x.
- Differences in time that a run is too coarse to show. That is up to 29 ns for ML-KEM and Kyber, 490 ns for the TLS groups and 880 ns for the hybrids. The runs go through Python on one desktop machine.
- Processors on which a multiplication takes longer for some numbers. Common ones don't, but some 32-bit PowerPC processors and microcontrollers do.
- The key file methods. They are Python, branch only on the public structure of the file, and compare secrets with `hmac.compare_digest`.
- Power, electromagnetic, cache and fault attacks. Nothing is formally verified.

## Known limits

- Secrets come back to Python as `bytes`, which can't be wiped.
- The Keccak code leaves copies of its state on the stack of the process.
- The crates for the curves, the ciphers and HMAC don't wipe everything either. After a call, somebody who can read the memory of the process may find a private key, a raw secret of the curve, or values from which the keys of an HPKE context can be computed. They stay there until other calls overwrite them.
