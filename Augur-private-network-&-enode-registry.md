Augur private network
---------------------

In a effort to maintain a stable enviornment for development and testing of Augur, we are using a private chain on the Ethereum network.  This is accessed by adding the following additional geth startup paramaters (`.augur` is the suggested data directory name, but you can call it anything!  It just can't be the same data directory you use for the main Ethereum network):
```
geth --networkid 1010101 --protocolversion 59  --datadir "~/.augur" --bootnodes "enode://4014c7fa323dafbb1ada241b74ce16099efde03f994728a55b9ff09a9a80664920045993978de85cb7f6c2ac7e9218694554433f586c1290a8b8faa186ce072c@97.125.111.149:30303 enode://035b7845dfa0c0980112abdfdf4dc11087f56b77e10d2831f186ca12bc00f5b9327c427d03d9cd8106db01488905fb2200b5706f9e41c5d75885057691d9997c@[::]:30303" --shh --rpc --rpccorsdomain "http://localhost:8080" --unlock primary
```

Augur node registry
-------------------

Below is a list of enodes we are running on our private network.  Use these to bootstrap into the private Augur  network.

user|enode
----|-----
[tinybike (anchor)](https://github.com/tinybike) | enode://587aa127c580e61a26a74ab101bb15d03e121a720401f77647d41045eae88709b01136e30aba56d1feddff757d4a333f68b9a749acd6852f20ba16ef6e19855a@[::]:30303
[tinybike](https://github.com/tinybike) | enode://4014c7fa323dafbb1ada241b74ce16099efde03f994728a55b9ff09a9a80664920045993978de85cb7f6c2ac7e9218694554433f586c1290a8b8faa186ce072c@97.125.111.149:30303
[joeykrug](https://github.com/joeykrug) | enode://12bcaeb91de58d9c48a0383cc77f7c01decf30c7da6967408f31dc793e08b14e2b470536ebe501a4f527e98e84c7f5431755eae5e0f4ba2556539ab9faa77318@76.14.85.30:30304
[scottzer0](https://github.com/scottzer0) (deckard) | enode://b8092b9c390c40463f152bfb5e16837b435255db0780594bc473811e31c05ea0994c4cb435f2ce93eef59786477d445a558b2d8519e6afb614918ae0924ff727@24.4.140.216:30303
[scottzer0](https://github.com/scottzer0) (pris) | enode://e30a4cd1ec5ca4dbd19c40785d7d61363b44110cb20f27a21c5009ec20f68548b1d0705ba4483cb889cf835e0774db4df0f062054b412b0e17dae063c875939e@[::]:30303
[scottzer0](https://github.com/scottzer0) (valis) | enode://421e3c654f6d18559b4624eafa00d8976f7e91113c6d549c9782de0552c25300ab2e127d45e134c63ffd7c7fe1da0a0f421dbeb87ed227abf6d660dd630c315e@24.4.140.216:30303
[ChrisCalderon](https://github.com/ChrisCalderon) | enode://2c3bf2515ab634f66cea590f1ee8c7d9a5750681b6cb60cd8d24aa28719ac7d8c7f05f68680726331ae7dd55719382ce89ad203ba0f3841693a9d20129053f04@76.14.85.30:30303