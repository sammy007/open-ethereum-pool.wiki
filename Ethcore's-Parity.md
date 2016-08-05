### Using Parity

At this moment https://github.com/ethcore/parity is only supported for mining, there are some bugs and issues with payouts. Patches are on the way and after `1.3` release of parity very likely it will be possible to use it for unlocking and payouts. Use parity for mining and geth for unlocking and payouts for now.

Update: with latest `master` of parity feel free to use `parity` branch of pool for unlocker and payouts.

Make sure you run:

```
parity --pruning fast --no-dapps --no-signer --unlock "0x0123..." --password ~/pass.txt
```

Your account password required to unlock it must be in `~/pass.txt`. The `--no-signer` option is mandatory especially if you use same node for mining.

### Classic

Parity support classic chain out of the box.

To enable it you have to add `--chain=classic` option.