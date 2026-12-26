`Kyber512`, `Kyber768` and `Kyber1024` are round-3 Kyber, the draft that became ML-KEM. They still work and give the same bytes as PyKyber 1.0.5, but they're deprecated. New code should use ML-KEM.

This page is about that switch. For what changed between versions of PyKyber, see [Upgrading](Upgrading).

## In the code

The classes work the same way, so mostly the name changes:

```python
import pykyber

# Before
alice = pykyber.Kyber768()
bob = pykyber.Kyber768.encapsulate(alice.public_key)
assert alice.decapsulate(bob.ciphertext) == bob.shared_secret

# After
alice = pykyber.ML_KEM_768()
bob = pykyber.ML_KEM_768.encapsulate(alice.public_key)
assert alice.decapsulate(bob.ciphertext) == bob.shared_secret
```

| Kyber | ML-KEM |
| --- | --- |
| `Kyber512` | `ML_KEM_512` |
| `Kyber768` | `ML_KEM_768` |
| `Kyber1024` | `ML_KEM_1024` |

The size constants, `from_keys`, the hex, Base64 and dictionary helpers and unpacking stay the same.

## Switch both sides together

![Alice still uses Kyber768 and Bob already uses ML_KEM_768. The sizes of the public key and the ciphertext fit, so no step gives an error. At the end the two have different secrets.](https://raw.githubusercontent.com/wiki/Zikithezikit/pykyber/images/mix-up.png)

- Kyber and ML-KEM don't work together, and keys can't be converted. If you can't switch both sides at once, let them agree on the algorithm first.
- Store the class name next to every key and ciphertext, because the sizes are the same in both families.
- Make new keys, also where you have a stored seed. The same 64 bytes give unrelated keys in the two families.
- Everything that you derived from a Kyber secret has to be made again.

PyKyber notices a mix-up as long as you pass its objects. It can't when you pass bytes:

```python
import pykyber

old = pykyber.Kyber768()
try:
    pykyber.ML_KEM_768.encapsulate(old)
except pykyber.AlgorithmMismatchError as error:
    print(error)

result = pykyber.ML_KEM_768.encapsulate(old.public_key)  # no error
assert old.decapsulate(result.ciphertext) != result.shared_secret
```

## What ML-KEM checks

`encapsulate` refuses a public key that isn't valid, `decapsulate` a damaged secret key, and `from_keys` two keys that don't belong together. Each has its own [error](API-reference#errors), and all of them are a `KyberError`, so `except pykyber.KyberError` keeps working.

A key pair also has its `seed` now. It's as secret as the secret key.

## Finding the old calls

Search for the names. This finds every use of the classes:

```bash
grep -rnE "Kyber(512|768|1024)" --include="*.py" .
```

If you call the old private functions, such as `pykyber._encapsulate_768`, search for them too. They give no warning.

The first use of a class in a process also gives a `KyberDeprecationWarning`. Python shows it only if the call is in the script you started. To see it from a library too:

```bash
python -W default::DeprecationWarning your_script.py
```

To stop at that call, turn the warning into an error with `warnings.simplefilter("error", pykyber.KyberDeprecationWarning)`. The warning comes only once per process, so later calls go through. Fix the first one and run again.
