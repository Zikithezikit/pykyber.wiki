Milliseconds per call from Python, on an Intel Core i7-7700 with Python 3.14. Each number is the median of 7 rounds of 500 calls.

![Columns with the time of key generation, encapsulation and decapsulation for ML_KEM_512, ML_KEM_768 and ML_KEM_1024, from 0.03 to 0.1 milliseconds](https://raw.githubusercontent.com/Zikithezikit/pykyber/main/performance-tests/latency.png)

| Class | Key pair | Encapsulate | Decapsulate |
| --- | --- | --- | --- |
| `ML_KEM_512` | 0.030 ms | 0.036 ms | 0.045 ms |
| `ML_KEM_768` | 0.053 ms | 0.061 ms | 0.073 ms |
| `ML_KEM_1024` | 0.082 ms | 0.091 ms | 0.103 ms |
| `ML_KEM_768_X25519` | 0.098 ms | 0.154 ms | 0.212 ms |
| `ML_KEM_768_P256` | 0.268 ms | 0.490 ms | 0.553 ms |
| `ML_KEM_1024_P384` | 0.815 ms | 1.576 ms | 1.657 ms |
| `TLS_X25519_ML_KEM_768` | 0.102 ms | 0.154 ms | 0.118 ms |
| `TLS_P256_ML_KEM_768` | 0.269 ms | 0.501 ms | 0.292 ms |
| `TLS_P384_ML_KEM_1024` | 0.822 ms | 1.576 ms | 0.842 ms |

In the hybrids, the curve takes most of the time. The server's step of a TLS group (encapsulate) does two curve multiplications, and the client's step (decapsulate) does one.

The numbers are from 2026-12-05, with PyKyber 3.2.0. The published 3.5.4 was timed on the same machine on 2026-12-26, with free-threaded Python 3.14.7. A whole exchange took the same time in every class, within about 3 percent. It's one machine, so yours will give other numbers.

## Next to other libraries

[liboqs-python](https://github.com/open-quantum-safe/liboqs-python) wraps the C library liboqs. It's 3 to 4 times faster than PyKyber, because its ML-KEM code is written for the processor. PyKyber has no such code for ML-KEM. [kyber-py](https://github.com/GiacomoPope/kyber-py) is pure Python, made for learning, and about 65 times slower.

| Parameter set | Library | Key pair | Encapsulate | Decapsulate |
| --- | --- | --- | --- | --- |
| ML-KEM-512 | PyKyber 3.2.0 | 0.030 ms | 0.036 ms | 0.045 ms |
| | liboqs-python 0.16.0.2 | 0.011 ms | 0.013 ms | 0.012 ms |
| | kyber-py 1.2.0 | 1.781 ms | 2.678 ms | 3.701 ms |
| ML-KEM-768 | PyKyber 3.2.0 | 0.053 ms | 0.061 ms | 0.073 ms |
| | liboqs-python 0.16.0.2 | 0.016 ms | 0.017 ms | 0.018 ms |
| | kyber-py 1.2.0 | 2.992 ms | 4.000 ms | 5.407 ms |
| ML-KEM-1024 | PyKyber 3.2.0 | 0.082 ms | 0.091 ms | 0.103 ms |
| | liboqs-python 0.16.0.2 | 0.021 ms | 0.023 ms | 0.024 ms |
| | kyber-py 1.2.0 | 4.504 ms | 5.682 ms | 7.452 ms |

All three were timed on 2026-12-05 by the same script, in the same process and with the same loop. liboqs 0.16.0 was built from source as a release build, with its optimized x86_64 code for ML-KEM turned on.

The raw numbers are in [results.json](https://github.com/Zikithezikit/pykyber/blob/main/performance-tests/results.json), and the start of [benchmark.py](https://github.com/Zikithezikit/pykyber/blob/main/performance-tests/benchmark.py) says how to measure on your machine.
