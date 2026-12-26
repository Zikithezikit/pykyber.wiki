What a security, legal or platform team usually asks before it approves a dependency. The answers are for 3.5.4.

| Question | Answer |
| --- | --- |
| License | MIT or Apache-2.0, as you like. Both allow commercial and closed-source use, and Apache-2.0 includes a patent grant. |
| Python dependencies | None |
| Independent audit | No |
| FIPS 140-3 validation | No. If you need a validated module, PyKyber can't be it. |
| Tests | [Official vectors](Testing) of NIST and others, on every pull request |
| Support | No contract and no guaranteed answer time. One maintainer, unfunded. |

## Dependencies

![The wheel has a Python part without dependencies and a compiled part. ML-KEM, Kyber, SHA-3, the hybrids, the TLS groups and HPKE are written for PyKyber. The curves, HMAC, SHA-2, AES-GCM and ChaCha20-Poly1305 come from crates by others at fixed versions.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/layers.png)

These crates by others do cryptography in the wheel. Each is pinned to an exact version, and changing one is a reviewed step of its own.

| Crate | Version | What it does here |
| --- | --- | --- |
| `curve25519-dalek` | 5.1.0 | X25519 |
| `p256`, `p384` | 0.14.0 | Scalar multiplication and the check of points |
| `hmac` | 0.13.0 | HMAC for HKDF, which is written in this repository |
| `sha2` | 0.11.0 | SHA-256, SHA-384 and SHA-512 under it |
| `aes-gcm` | 0.11.1 | AES-GCM for HPKE |
| `chacha20poly1305` | 0.11.0 | ChaCha20-Poly1305 for HPKE |

`poly1305` 0.9.1, which comes with `chacha20poly1305`, is pinned as well, only to turn on the wiping of its state.

The crates under these do a part of the cryptography too, for example `crypto-bigint` for P-256 and P-384, and `aes` and `ghash` for AES-GCM. With them, `pyo3`, `zeroize` and `rand`, the Linux wheel for x86_64 contains 48 crates. `cargo tree -e normal,no-proc-macro` lists them. `Cargo.lock` fixes every version, and an audit against the RustSec database runs every week. Crates that only the tests use are never in the wheel.

## Platforms

Python 3.11 and newer. One wheel per platform works for all of these versions, except where the table says something else.

| System | Processors | Notes |
| --- | --- | --- |
| Linux with glibc | x86_64, x86, aarch64, armv7, s390x, ppc64le | s390x needs a z196 or newer |
| Linux with musl (Alpine) | x86_64, x86, aarch64, armv7 | |
| macOS | Intel, Apple silicon | |
| Windows | x64, x86, arm64 | |
| Android | arm64, armv7, x86_64 | One wheel per version, 3.11 to 3.15 |

All but Android also have a wheel for free-threaded Python 3.14. There is a wheel for PyPy 3.11 on Linux x86_64. Everywhere else, pip builds from source, which needs Rust 1.87 or newer. Free-threaded Python 3.13 isn't supported.

The tests run on Linux, macOS and Windows. For the other processors CI only builds the wheels. The Android wheels for x86_64 with Python 3.14 and 3.15 are also tried in an emulator.

## From the source to your computer

![A v tag starts the workflow. If a test or build fails, nothing is published. The files are signed with a build-provenance attestation and uploaded with Trusted Publishing. You can check them with gh attestation verify and pip's require-hashes.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/release.png)

To check a file that you downloaded, with a recent version of the GitHub CLI:

```bash
gh attestation verify pykyber-3.5.4-cp311-abi3-manylinux2014_x86_64.manylinux_2_17_x86_64.whl \
  --repo Zikithezikit/pykyber --source-ref refs/tags/v3.5.4
```

Always give `--source-ref`. Without it, the command doesn't check which branch or tag the file was built from.

PyPI shows a second attestation (PEP 740) on the page of each file. To get the same file every time, write its hash into a requirements file, `pykyber==3.5.4 --hash=sha256:...`, and install with `pip install --require-hashes -r requirements.txt`.

The workflow names every action by its commit. The Rust compiler and `maturin` are not pinned, so it takes the newest stable ones, and the container images are named by tag.

## Security

[Security status](Security-status) says what was checked and what wasn't. In short:

- There is no promise that the code is constant-time.
- Keys, curve points and lengths are checked, and a wrong one raises a typed error. A changed ciphertext of the right length gives a different secret and no error, as FIPS 203 wants it.
- Random bytes come from the operating system. If it fails, you get an error, and never a weaker source.
- Secrets come back as `bytes`, which Python can't wipe.

Report a vulnerability in private, as [SECURITY.md](https://github.com/Zikithezikit/pykyber/blob/main/SECURITY.md) describes. The aim is to answer within a few days. Fixes are listed there and in the [changelog](https://github.com/Zikithezikit/pykyber/blob/main/CHANGELOG.md).

## Versions

- Version numbers follow semantic versioning, with one exception: 3.5.1 looks like a fix release, but brought HPKE and four more crates. [Upgrading](Upgrading) lists what to check.
- 2.x is for Python 3.8 to 3.10 and gets security fixes until 2027-12-04.
- The Kyber classes are frozen: CI compares their output with version 1.0.5 byte by byte.
- The three hybrids and the numbers of the KEMs in HPKE follow drafts. If the final documents differ, stored keys and messages won't fit them. The class attribute `SPEC` names the draft.
