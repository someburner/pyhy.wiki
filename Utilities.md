pyhy provides a few high-level helpers to aid in developing/debugging.

## Hex conversions

* `hexify(hexstr)`: Convert `hexstr` to a `bytes` object, suitable for input to `hydro_` methods. 
* `unhexify(binarr)`: Convert `binarr` to a hexadecimal string, suitable for printing. This should go without saying, but only do so for testing.

**Example**: To write in a public key, you could load a public key like this:

```py
# ... hydro_sign, update, ....

your_pk_hex = '7e36d864be0145ded2912ceb05c0e66257e8db78e5eb0dd880345c842e7e1d1b'
success = ss.final_verify(sig, unhexify(your_pk_hex))
```
