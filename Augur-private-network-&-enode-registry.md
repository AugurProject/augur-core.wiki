Augur private network
---------------------

In a effort to maintain a stable environment for development and testing of Augur, we have a private chain on the Ethereum network.  The following geth parameters are used to access it (be sure to use an alternative data directory in order to preserve the normal, test net blockchain and data).  See below for a registry of peer enodes maintained.
```
geth --networkid 1010101 --genesisnonce 1010101 --datadir ~/.ethereum_augur --shh --rpc --rpccorsdomain "http://localhost:8080 http://client.augur.net" --unlock primary --bootnodes "enode://035b7845dfa0c0980112abdfdf4dc11087f56b77e10d2831f186ca12bc00f5b9327c427d03d9cd8106db01488905fb2200b5706f9e41c5d75885057691d9997c@[::]:30303 enode://4014c7fa323dafbb1ada241b74ce16099efde03f994728a55b9ff09a9a80664920045993978de85cb7f6c2ac7e9218694554433f586c1290a8b8faa186ce072c@[::]:30303 enode://587aa127c580e61a26a74ab101bb15d03e121a720401f77647d41045eae88709b01136e30aba56d1feddff757d4a333f68b9a749acd6852f20ba16ef6e19855a@[::]:30303 enode://e30a4cd1ec5ca4dbd19c40785d7d61363b44110cb20f27a21c5009ec20f68548b1d0705ba4483cb889cf835e0774db4df0f062054b412b0e17dae063c875939e@[::]:30303 enode://421e3c654f6d18559b4624eafa00d8976f7e91113c6d549c9782de0552c25300ab2e127d45e134c63ffd7c7fe1da0a0f421dbeb87ed227abf6d660dd630c315e@24.4.140.216:30303 enode://21f857e6a74af94c47671bbd380bef3b88c246933cfa0a7f17902bc62e66ac9e98ba57130043aa155779e6c8e70957d291fc74cf1a320c8ac262af228a101206@73.189.126.112:30303
enode://5c57ef3ab80d609a72e6e89bbe3982e0db4a81bbfbfdeb886349bd829f46c4b757580598f0ed65c99c82c522b4623280f9a15c722b67817fe0c810ab8397fd8f@[::]:30303" console
```

enode registry
-------------------

Below is a list of enodes we are running on our private network.  Use these to bootstrap into the private, Augur, Ethereum network with `--bootnodes [ space-seperated enodes ]`.

user|enode
----|-----
[tinybike](https://github.com/tinybike) (demo) | enode://035b7845dfa0c0980112abdfdf4dc11087f56b77e10d2831f186ca12bc00f5b9327c427d03d9cd8106db01488905fb2200b5706f9e41c5d75885057691d9997c@[::]:30303
[tinybike](https://github.com/tinybike) (vent) | enode://4014c7fa323dafbb1ada241b74ce16099efde03f994728a55b9ff09a9a80664920045993978de85cb7f6c2ac7e9218694554433f586c1290a8b8faa186ce072c@[::]:30303
[tinybike](https://github.com/tinybike) (anchor) | enode://587aa127c580e61a26a74ab101bb15d03e121a720401f77647d41045eae88709b01136e30aba56d1feddff757d4a333f68b9a749acd6852f20ba16ef6e19855a@[::]:30303
[tinybike](https://github.com/tinybike) (nerve) | enode://5c57ef3ab80d609a72e6e89bbe3982e0db4a81bbfbfdeb886349bd829f46c4b757580598f0ed65c99c82c522b4623280f9a15c722b67817fe0c810ab8397fd8f@[::]:30303
[scottzer0](https://github.com/scottzer0) (pris) | enode://e30a4cd1ec5ca4dbd19c40785d7d61363b44110cb20f27a21c5009ec20f68548b1d0705ba4483cb889cf835e0774db4df0f062054b412b0e17dae063c875939e@24.4.140.216:30303
[scottzer0](https://github.com/scottzer0) (valis) | enode://421e3c654f6d18559b4624eafa00d8976f7e91113c6d549c9782de0552c25300ab2e127d45e134c63ffd7c7fe1da0a0f421dbeb87ed227abf6d660dd630c315e@[::]:30303
[ChrisCalderon](https://github.com/ChrisCalderon) | ?
[carver](https://github.com/carver) | enode://21f857e6a74af94c47671bbd380bef3b88c246933cfa0a7f17902bc62e66ac9e98ba57130043aa155779e6c8e70957d291fc74cf1a320c8ac262af228a101206@73.189.126.112:30303