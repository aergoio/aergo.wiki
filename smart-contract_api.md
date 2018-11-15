# Overview
aergo smart contract uses Lua, a lightweight scripting language, as a smart contract language.
The following is an example of a simple coin stack smart contract written in Lua that stores key-value values ​​in a block-chain state store and reads the values.
```lua
-- Storing key-values ​​in the state store
function set(key, value)
    system.setItem(key, value);
end
​
-- Returns the value corresponding to the key in the state store
function get(key)
    return system.getItem(key);
end
​
-- Output the hash value of the current block. The output is printed on the server log.
function printBlock()
    system.print(system.getBlockhash());
end

-- Functions to be called for contract declare as abi
abi_register(set, get, printBlock)
```
To read and write data on a block chain within a contract, you must use a system package. In the above example, smart contract  provides the function to access the key-value repository through the setItem and getItem functions of the system package and store the data permanently. In addition, a simple debug message can be output to the log file of the node via the print function.

## system package
This packages provides blockchain information and store/get state
### getSender()
This function returns current contract transaction caller address
### getBlockheight() 
This function returns the block number that contains the current contract transaction.
### getTxhash()
This function returns the id of the current contract transaction.
### getTimestamp()
This function returns the creation start time of the block that contains current contract transaction.
### getContractID()
This function returns the current contract address.
### getAmounts(key)
This function returns remaining balances of the key (address)
### setItem(key, value) 
This function sets the value corresponding to key to the storage belonging to current contract
* restriction
  * key type string only
  * value type available : number, string, table
### getItem(key)
This function returns the value corresponding to key in storage belonging to current contract
* If there is no value corresponding to key, it returns nil.
## contract package
This packages provides contract operation
### send(address, amount)
This function transfers the coins in this contract by address and amount
### call(address, function_name, args...)
The call function returns the result of the function of the contract being executed in the state of the corresponding address.
* In addition, can call the value function to send a coin.
```lua
contract.call("Amh4S9pZgoJpxdCoMGg6SXEpAstTaTQNfQdZFsE26NpkqPwmaWod", "inc", '[1]')
contract.call.value(10)("Amh4S9pZgoJpxdCoMGg6SXEpAstTaTQNfQdZFsE26NpkqPwmaWod", "inc", '[2]')
```
### delegatecall(address, function_name, args...)
The delegatecall function returns the result of the function of the calling process, executed in the state in the current address.

## Built-in Functions
Lua provides the language itself as a useful function and basic package. It provides useful functions such as string management functions, so you can easily create smart contracts using these functions. Please refer to the Lua Reference Manual for detailed syntax, explanation, basic built-in functions and packages.

Since Lua Smart Contract is performed in Blockchain, OS related functions including input / output are not provided for stability and security.

Here is a list of the main functions that are not available.
```
print, dofile, loadfile, module
```
Here is a list of the default packages that are not available.
```
coroutine, io, os, debug
```
The string, math, and table packages are available. However, you can not use the random, randomseed functions in the math package.