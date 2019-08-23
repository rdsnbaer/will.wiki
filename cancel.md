## On cancelPendingOrder

##### [Reutn to the home page directory](https://github.com/BaerChain/cpp-lsac/wiki)
##### [return to the parent directory](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [Directory]()
#### [1. Request json file](#mulu1)
#### [2. Procedure description of cancelOrder](#mulu2)

<h6 id='mulu1'> </h6>

#### 1. Request json file   [Return directory](#mulu)
* cancenlOrder.json file describution
```json

{
	"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
		{
	 	"type":4,
		"cancelType":3
	         "m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
		}
	],
	"chainId":"0x1",
	"nonce":"0x0",
	"gas":"0x13880",
	"gasPrice":"0x5"
}

```
* [viewable code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params describution
```
from     ：Type string, cancel orderaddress
to       ：Type string, fixed address, cannot be change
data     : cancel order data 
           > type       : Type int, fixed to 4, means cancel order
           > cancelType : Type int, fixed to 3, defalult value
           > m_hash     : Type string, the hash value of the cancel order, find the order though the hash value, and then revokes the order of lading
value    : Type string, default "0x0"
chainId  : Type string, chain ID, hexadecimal, must be the same as chain genesis chianid
nonce    : Type string, hexadecimal, nonce value, +1 after each success execution
gas      : Type string, hexadecimal,  gas integer provided for transaction execution
gasPrice : Type string, hexadecimal, gasPrice integer for each gas payment
```
> Note: When to fills in other addresses and data is not empty, the default to is the contract address to be invoked, and the value of value (value if it has value) transferred from the to to is generally prohibited.


<h6 id='mulu2'> </h6>

#### 2.  Procedure description of cancelOrder  [Return directory](#mulu)
* Confirm hash for cancel order, such as: 0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238
   * command
   ```
   ../cmdWallet -j ./cancenlOrder.json -s 10.0.0.41:36100
   ```
   * cmdWallet execution file acquisition
   ```
   cd cpp-lsac/build : enter the directory
   cmake ..          : command
   make              : command   
   cd cpp-lsac/build/wallet/cmdWallet : In this directory, you can find the cmdWallet execution file that you just compiled.
   ```
   * results
   ```
   {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x0c3e46070929a63b566387be31614dca5449e6136f864c98b5b3e933217f61d2"
   }
   ```





























