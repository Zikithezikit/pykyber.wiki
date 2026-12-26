The official test vectors run on every pull request and on every push to `main` and `dev`.

![The vectors of NIST ACVP, Wycheproof, C2SP CCTV, two RFCs and three drafts are downloaded at fixed versions. The Rust code and the Python classes are tested with them, and against RustCrypto, OpenSSL and the cryptography package, on Linux, macOS and Windows.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/testing.png)

| Vectors | Cases | What they check |
| --- | --- | --- |
| [NIST ACVP](https://github.com/usnistgov/ACVP-Server) | 501 | ML-KEM key generation, encapsulation and decapsulation in all three sizes. In 111 cases decapsulation must give the other secret, because the ciphertext was changed or the key has too much noise. 60 keys must be refused. |
| [Wycheproof](https://github.com/C2SP/wycheproof), ML-KEM | 1725 | Edge cases, and 534 inputs that must be refused |
| Wycheproof, X25519, P-256 and P-384 | 1663 | The curve code under the hybrids, with points that must be refused |
| [C2SP CCTV](https://c2sp.org/CCTV/ML-KEM) | 2595 keys and more | Keys with numbers that are too large, rare paths in the sampling, and 10,000 random runs per size |
| RFC 9180 | 32 suites | The key schedule of HPKE, the exports, and 257 encryptions in each suite that encrypts |
| `draft-ietf-hpke-pq-05` | 6 suites | HPKE from end to end, one suite for each KEM |
| RFC 9935 | 16 keys | Key files in all three forms, and four private keys that must be refused |
| X-Wing draft | 3, and 2 key files | `ML_KEM_768_X25519` and its key files |
| Hybrid KEM draft | 30 | All three hybrids |
| PyKyber 1.0.5 | 9 | That the Kyber classes still give the same bytes |

RFC 10024 has no vectors for the TLS groups. So the tests exchange keys in both directions, with a peer made from the parts of the `cryptography` package, and with OpenSSL's own groups where OpenSSL 3.5 or newer can be loaded. In CI that is everywhere except on Windows with Python 3.11. HPKE messages go both ways between PyKyber and the `cryptography` package, for the four KEMs that it has. ML-KEM results are also compared with the RustCrypto crate `ml-kem`.

## Run them yourself

You need a copy of the repository and what [CONTRIBUTING.md](https://github.com/Zikithezikit/pykyber/blob/main/CONTRIBUTING.md) lists.

```bash
python scripts/fetch_vectors.py
cargo test --lib -- acvp wycheproof cctv
maturin develop && pytest python/tests
```

The first command downloads the vectors, which aren't in the repository. Each file has a fixed version and SHA-256 in `tests/vectors/manifest.json`, and a file that doesn't match is refused.

Passing tests show that the results are right. They say nothing about timing. For that, see [Security status](Security-status).
