0. add whitelist functions to contracts (already done for all currently needed)
1. compile and load data and api contracts onto chain (hint: use Chris's load_contract.py script)
2. add the data and api addresses to the extern sections of other function contracts
3  setup whitelists & add the function contract addresses to the data & api contract whitelists

 ### Add contract to chain if not using Chris's script

Adding contract to Geth chain guide:

var evm = '0x...';
var coinbase = eth.coinbase
var gas_amount = a big number
var address = eth.sendTransaction({from: coinbase, gas: gas_amount, code: evm});
var desc = serpent mk_full_signature file.se;
var Contract = web3.eth.contract(desc);
contract = new Contract(address);
contract.call({"from": coinbase}).faucet().toNumber();
eth.getCode(address);