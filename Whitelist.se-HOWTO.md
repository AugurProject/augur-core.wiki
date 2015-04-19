Code [here](https://github.com/tinybike/augur-serpent/blob/master/serpent/data%20and%20api%20files/whitelist.se)

***

whitelist.se provides four functions: **addAddress**, **replaceAddress**, **check**, and **checkaddr**.
<br>
<br>

`def addAddress(address1, address2):`<br>
**addAddress** takes two arguments. The first is the address of the contract that is using this whitelist, and the second is an address to add to it's whitelist. The output is a string. <br>
<br>
`def replaceAddress(address1, address2, address3):`<br>
**replaceAddress** takes 3 arguments. The first is the address of the contract that is using this whitelist, and the second is an address in it's whitelist, and the third is an address to "replace" it with (i.e. removes an address from the set and adds a new one.)<br>
<br>
`def check(address):` <br>
**check** takes one argument, an address. This function is called by a contract when it wants to see if the given address is in it's whitelist.<br>
<br>
`def checkaddr(address1, address2):`<br>
**checkaddr** takes two arguments. The first is the address of the contract who's whitelist we intend to check, and the second is the address we are checking for in the whitelist, (i.e. is address2 in addresss1's whitelist?)<br>