## 合约部署与执行

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%88%E7%BA%A6)

<h6 id='mulu'> </h6>

### [目录]()
#### [1 部署合约](#mulu1)
* [1.1 部署合约Json文件](#mulu1)
* [1.2 参数说明](#mulu2)
#### [2 执行合约](#mulu3)
* [1.1 执行合约json文件](#mulu3)
* [1.2 参数说明](#mulu4)
#### [3 部署合约和执行合约方法](#mulu5)
* [3.1 部署合约方法](#mulu5)
   * [3.1.1 执行钱包](#mulu6)
   * [3.1.2 查询部署合约结果](#mulu7)
* [3.2 执行合约方法](#mulu8)
   * [3.2.1 查询函数执行结果](#mulu9)
   * [3.2.2 查询普通函数执行结果](#mulu10)
#### [4 附，ABI 编码规则](#mulu11)


<h6 id='mulu1'> </h6>

#### 1. ERC20合约部署  [返回目录](#mulu)
* 1.1 ERC20合约准备
   * 备注：本合约主要用于参考指导，实际发行ERC20代币合约，请以实际数据为准
> 1). 安全库合约请参考[SafeMath.sol](https://github.com/BaerChain/cpp-lsac/wiki/SafeMath)

> 2). ERC20合约请参考[ERC20.sol](https://github.com/BaerChain/cpp-lsac/wiki/ERC20)

> 3). 测试发行代币合约请参考[TestToken.sol](https://github.com/BaerChain/cpp-lsac/wiki/TestToken)

* 1.2 获取合约二进制文件和ABI接口
   * 由于在线编辑器的可视性和可调试性，在这里介绍其方法
   * 可在在线编辑器[remix](http://remix.ethereum.org)，编译得到ABI接口和合约的二进制代码
   * 注意：在编译TestToken的时候，需要在部署合约的时候传入，你的代币名称、符号、精度、以及发行代币的数量,具体请查看上述合约ERC20.sol及TestToken.sol的功能及描述，本测试币输入为：
   ```
   _name : TestERC20Token
   _symbol : TET
   _decimals : 8
   _titalSupply : 20000
   ```
   * 编译部署得到的[ABI](https://github.com/BaerChain/cpp-lsac/wiki/ABI),二进制文件[Bytecode](https://github.com/BaerChain/cpp-lsac/wiki/Bytecode)

* 1.3 部署合约
   * 部署合约TestToken.sol, json文件为[deContract.json]()   
   * 编译目录下执行 获取cmdWallet 执行文件
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```
   * 执行指令，部署合约
   ```
   ./cmdWallet -j deContract.json -s 127.0.0.1:8081
   ```
   * 返回结果
   ```
   {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0xb3c42fd5f4f01b74761138b97d7f15ce1c02324c78a240e87ded377f039aa271"
   }
   ```
   * 根据返回hash,查询合约地址
   ```
   curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xb3c42fd5f4f01b74761138b97d7f15ce1c02324c78a240e87ded377f039aa271"],"id":1}' http://127.0.0.1:8081
   ```
   * 返回结果
   ```
   {
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0xe7097ef6d724c9c413c85d2433554327c31246c986244a28ca0abb0d47c959fb",
        "blockNumber": 5204259,
        "contractAddress": "0x57cc425c2918b2403da98c318fa0d303e337938c",
        "cumulativeGasUsed": "0xcf08",
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",
        "gasUsed": "0xcf08",
        "logs": [],
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x0000000000000000000000000000000000000000",
        "transactionHash": "0xb3c42fd5f4f01b74761138b97d7f15ce1c02324c78a240e87ded377f039aa271",
        "transactionIndex": 0
    }
}
   ```
   > "contractAddress": "0x57cc425c2918b2403da98c318fa0d303e337938c"，可得到合约地址。

#### 2. 执行合约
* 执行合约的json文件为[exContract.json]()
* 编译目录下执行 获取cmdWallet 执行文件
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```
* 执行指令，部署合约
```
./cmdWallet -j exContract.json -s 127.0.0.1:8081
```
* 返回结果
```
{
   "id": 1,
   "jsonrpc": "2.0",
   "result": "0xebefd82e3d5400040b78eba0a08661121bbe37e1d2317405a25377d831193e40"
}
```
* 根据返回hash,查询合约地址
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xebefd82e3d5400040b78eba0a08661121bbe37e1d2317405a25377d831193e40"],"id":1}' http://127.0.0.1:8081
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0x8de17248b5ddb44cdef1e552dafc1edf082fe4d50b871bfbde57923f6f8fd7c0",
        "blockNumber": 5205706,
        "contractAddress": "0x2d14361979dbe08cab00e14c8e376270de477665",
        "cumulativeGasUsed": "0x5998",
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",
        "gasUsed": "0x5998",
        "logs": [],
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x57cc425c2918b2403da98c318fa0d303e337938c",
        "transactionHash": "0xebefd82e3d5400040b78eba0a08661121bbe37e1d2317405a25377d831193e40",
        "transactionIndex": 0
    }
}
```
> "status": "1",  status为0表示执行失败，为1表示执行成功
