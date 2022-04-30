
https://t.me/toncontests/4

Following the instructions available at:
https://ton.org/docs/#/howto/mining

in a Ubuntu 21.10 (fixing as documented at https://github.com/vtamara/ton/wiki/Compiling-in-Ubuntu-21.10):

As explained at:
<https://github.com/ton-blockchain/mytonctrl#installation-ubuntu>
it is necessary to install mytonctrl as the root user:
```
su root -c 'bash install.sh -m <mode>'
```

This mode of installation will leave:
* Database of mytonctrl at `/home/$USER/.local/share/mytonctrl/mytonctrl.db`
* Database of toncore at `/home/$USER/.local/share/mytoncore/mytoncore.db'` or for user root `/usr/bin/toncore/toncore.db`
* Wallets at `/home/$USER/.local/share/mytoncore/wallets/` with good mode:
```
-rw------- 1 vtamara vtamara  36 abr 30 12:06 wallet_001.addr
-rw------- 1 vtamara vtamara  32 abr 30 12:06 wallet_001.pk
-rw------- 1 vtamara vtamara 256 abr 30 12:06 wallet_001-query.boc
```

