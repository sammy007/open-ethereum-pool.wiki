### Using Parity

Only parity 1.3+ supported.

Make sure you run:

```
parity --pruning fast --no-dapps --no-signer --unlock "0x0123..." --password ~/pass.txt
```

Your account password required to unlock it must be in `~/pass.txt`. The `--no-signer` option is mandatory especially if you use same node for mining.

### Classic

Parity support classic chain out of the box.

To enable it you have to add `--chain=classic` option.