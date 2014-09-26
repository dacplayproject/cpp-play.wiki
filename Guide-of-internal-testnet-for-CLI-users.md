* Git clone from the repository

```
git clone https://github.com/bitsuperlab/bitshares_play.git
git checkout play
git submodule init
git submodule update
```

* Compile the binary from source according to the instructions
https://github.com/bitsuperlab/bitshares_play/blob/master/BUILD_UBUNTU.md

* run client in $BUILD_DIR/program/client as

```
./bitshares_client --data-dir=test
```

* Create a local account, e.g. run command as

```
wallet_account_create test123
```

* Import private keys, or from wallet data, e.g.

```
wallet_import_bitcoin
wallet_filename: /Users/Test/Downloads/wallet.dat
passphrase:
account_name: test123
Successfully imported 100 keys from wallet.dat
Backing up wallet...
Wallet automatically backed up to: ...
```

* Show account balance commands:

```
wallet_account_balance
```

* Register account

```
wallet_account_register test123 test123
```
 
* Using Play Shares to buy chips and play sample game dice:

```
help wallet_market_buy_chips
help wallet_market_sell_chips
help wallet_play_dice
```