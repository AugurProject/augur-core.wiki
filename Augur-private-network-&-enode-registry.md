Augur private network
---------------------

In a effort to maintain a stable environment for development and testing of Augur, we have a private chain on the Ethereum network.  The following geth parameters are used to access it (be sure to use an alternative data directory in order to preserve the normal, test net blockchain and data).  See below for a registry of peer enodes maintained.
```
geth --networkid 1010101 --genesisnonce 1010101 --datadir ~/.ethereum_augur --bootnodes "" --shh --rpc --rpccorsdomain "http://localhost:8080 http://client.augur.net" --unlock primary console
```

Augur node registry
-------------------

Below is a list of enodes we are running on our private network.  Use these to bootstrap into the private, Augur, Ethereum network with `--bootnodes [ space-seperated enodes ]`.

user|enode
----|-----
[tinybike](https://github.com/tinybike) (anchor) | ?
[tinybike](https://github.com/tinybike) | ?
[scottzer0](https://github.com/scottzer0) (pris) | enode://e30a4cd1ec5ca4dbd19c40785d7d61363b44110cb20f27a21c5009ec20f68548b1d0705ba4483cb889cf835e0774db4df0f062054b412b0e17dae063c875939e@[::]:30303
[scottzer0](https://github.com/scottzer0) (valis) | enode://421e3c654f6d18559b4624eafa00d8976f7e91113c6d549c9782de0552c25300ab2e127d45e134c63ffd7c7fe1da0a0f421dbeb87ed227abf6d660dd630c315e@24.4.140.216:30303
[ChrisCalderon](https://github.com/ChrisCalderon) | ?