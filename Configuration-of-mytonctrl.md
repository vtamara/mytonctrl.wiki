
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
* Database of mytonctrl at `/home/vtamara/.local/share/mytonctrl/mytonctrl.db`
* Database of toncore at `/usr/bin/toncore/toncore.db`
