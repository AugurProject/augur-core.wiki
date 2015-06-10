Augur private network
---------------------

In a effort to maintain a stable enviornment for development and testing of Augur, we are using a private chain on the ethereum network.  This is accessed by adding the following additional geth startup paramaters:

`--networkid 1010101 --protocolversion 71  --datadir "/some/different/data/dir" --bootnodes "...see below..."`

Augur node registry
-------------------

Below is a list of enodes we are running on our private network.  Use these to bootstrap into the private, Augur ethereum network.

user|enode
----|-----
[tinybike](https://github.com/tinybike) | enode://2bd88c5e9d27eb06b299c6895b2417ef926707860862040569fb8833fe10ff6c719c84d5c26d63b8f988c0798f74d3803cdbe37480f5854390e26ebcdb9293a0@[::]:30303
[joeykrug](https://github.com/joeykrug) | enode://cc3130681a43a4e8b1237ddc70f71e7f7344719a2c2d8d786501ff272ed100c0390fa8db1c14dca3bea5fcf964bb8bcc5ff47d7c6873b826aa7677efb9efed50@76.14.85.30:30303
[scottzer0](https://github.com/scottzer0) (deckard) | enode://b8092b9c390c40463f152bfb5e16837b435255db0780594bc473811e31c05ea0994c4cb435f2ce93eef59786477d445a558b2d8519e6afb614918ae0924ff727@24.4.140.216:30303
[scottzer0](https://github.com/scottzer0) (pris) | enode://e30a4cd1ec5ca4dbd19c40785d7d61363b44110cb20f27a21c5009ec20f68548b1d0705ba4483cb889cf835e0774db4df0f062054b412b0e17dae063c875939e@[::]:30303
[ChrisCalderon](https://github.com/ChrisCalderon) | enode://2c3bf2515ab634f66cea590f1ee8c7d9a5750681b6cb60cd8d24aa28719ac7d8c7f05f68680726331ae7dd55719382ce89ad203ba0f3841693a9d20129053f04@76.14.85.30:30303