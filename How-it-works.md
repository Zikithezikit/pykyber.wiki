ML-KEM is a KEM, a key encapsulation mechanism. One side makes a key pair. The other side takes the public key and gets two things out of it: a secret, and a ciphertext that carries this secret to the owner of the key pair.

![Alice makes a key pair and sends the public key, 1184 bytes. Bob makes a secret and a ciphertext, 1088 bytes. Alice opens the ciphertext with her secret key. Both have the same 32 bytes.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/exchange.png)

The secret is 32 bytes that look random, ready to be the key of a cipher. ML-KEM itself doesn't encrypt your data, which is what [HPKE](#hpke) is for. It also doesn't prove who the other side is. For that you need a public key that you already trust, or a signature.

The next three drawings follow FIPS 203 with the numbers of ML-KEM-768. `G` is SHA3-512, `H` is SHA3-256 and `J` is SHAKE256, as in the standard.

## Making a key pair

![From a random seed, G makes rho and sigma. rho is expanded to the public matrix A, sigma to the small secret numbers s and e. t is A times s plus e. The public key is t and rho, the secret key is s, the public key, its hash and z.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/keygen.png)

A polynomial is a list of 256 numbers from 0 to 3328 here. `A` has 3 by 3 of them, and `s`, `e` and `t` have 3 each.

`t = A s + e` is what protects the secret key. Everybody knows `t` and `A`. Without `e`, these would be plain linear equations, and `s` would be easy to find. With the small random `e` added, nobody knows how to solve them, not even with a quantum computer. The problem is called module learning with errors.

The same seed always gives the same keys. So the 64 bytes of the seed are all you need to store.

## Making the secret

![After the checks of the public key, Bob picks a random message m. G makes the shared secret K and r from m and the hash of the public key. With r he encrypts m to u and v, which are rounded and packed into the ciphertext.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/encapsulate.png)

Bob hides a random message `m` in the ciphertext, and only the secret key gets it out again. The shared secret is made from `m` and the public key.

## Getting it back

![Alice decrypts the ciphertext to m', makes K' and r' from it, and encrypts m' again. If that gives the same ciphertext, K' is the shared secret. If not, she gets another secret made from z and the ciphertext, and no error.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/decapsulate.png)

Alice decrypts `m` and then repeats what Bob did. If she arrives at the ciphertext she was sent, the secret is right. If not, the ciphertext was changed or made for another key, and she gets a different secret that looks just as random. There is no error on purpose, because an error could tell an attacker something about the key.

## A hybrid

A hybrid runs ML-KEM together with an elliptic-curve key exchange such as X25519, which has been in use for many years. The two secrets are hashed into one. It can't be worked out as long as one of the two is unknown, so a break of ML-KEM alone, or of the curve alone, isn't enough.

![The ML-KEM secret, the X25519 secret, Bob's X25519 key, Alice's X25519 key and a label go into SHA3-256, which gives one shared secret of 32 bytes.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/hybrid.png)

`ML_KEM_768_P256` and `ML_KEM_1024_P384` do the same with a key exchange on P-256 or P-384 and a label of their own.

## The TLS 1.3 handshake

![The client sends a key share of 1216 bytes in its ClientHello, and the server answers with one of 1120 bytes in its ServerHello. Both put the 64-byte secret into the TLS key schedule. Then the server proves who it is, and both sides send Finished.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/tls-handshake.png)

The `TLS_` classes do the blue steps. The two secrets aren't hashed into one here. They go into the key schedule side by side, as RFC 10024 says, and the key schedule hashes them together with the handshake.

## HPKE

![Alice sends her public key once. Bob sets up a sender context and sends enc, 1088 bytes. Then each message is sealed by Bob and opened by Alice in the same order. Both can export the same secret without sending anything.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/hpke-flow.png)

HPKE (RFC 9180) puts a cipher on top of the KEM. One key exchange is enough for many messages. The keys come from the shared secret like this:

![HKDF makes a key, a base nonce and an exporter secret from the shared secret, the info and the suite. The nonce of a message is the base nonce XOR the message number. The cipher encrypts with the key and this nonce.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/hpke-keys.png)

A nonce is a number that goes into the cipher together with the key, and must never be used for two messages. HPKE makes the nonce of a message from the number of the message. That's why messages have to be opened in the order they were sealed, and why a sender's context must not be [copied to another process](API-reference#threads-and-processes).

## What was different in Kyber

| Step | Kyber, round 3 | ML-KEM |
| --- | --- | --- |
| Key pair | `G(d)` | `G(d, k)` |
| Random message | Hashed before it's used | Used as it is |
| Shared secret | SHAKE256 of `K` and the hash of the ciphertext | `K` itself |
| Wrong ciphertext | SHAKE256 of `z` and the hash of the ciphertext | `J(z, ciphertext)` |

The sizes are the same and the results aren't, so the two don't work together. See [Moving from Kyber](Migration).
