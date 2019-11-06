<h6 id='mulu'> </h6>

## ERC20代币合约部署与执行

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%88%E7%BA%A6)

### [目录]()
#### [1 ERC20代币合约部署](#mulu1)
* [1.1 ERC20代币合约准备](#mulu1)
* [1.2 获取合约二进制文件和ABI接口](#mulu2)
* [1.3 部署合约](#mulu3)

#### [2. 执行合约](#mulu4)
#### [3. brc_call方法介绍](#mulu5)

<h6 id='mulu1'> </h6>

#### 1. ERC20合约部署  [返回目录](#mulu)
* 1.1 ERC20合约准备
   * 备注：本合约主要用于参考指导，实际发行ERC20代币合约，请以实际数据为准
> 1). 安全库合约请参考[SafeMath.sol](https://github.com/BaerChain/cpp-lsac/wiki/SafeMath)

> 2). ERC20合约请参考[ERC20.sol](https://github.com/BaerChain/cpp-lsac/wiki/ERC20)

> 3). 测试发行代币合约请参考[TestToken.sol](https://github.com/BaerChain/cpp-lsac/wiki/TestToken)

<h6 id='mulu2'> </h6>

* 1.2 获取合约二进制文件和ABI接口   [返回目录](#mulu)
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

<h6 id='mulu3'> </h6>

* 1.3 部署合约   [返回目录](#mulu)
   * 部署合约TestToken.sol, json文件为[deContract.json](https://github.com/BaerChain/cpp-lsac/wiki/deContract) 
   * 将上述得到的合约二进制文件"contract":""字段，如deContract.json文件所示
   * deContract.json参数说明
     ```
     from     : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
     to       : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
     value    : 数值,默认为0
     data     : 数组结构
           > type     : 数值为5表示部署合约，数值为6表示调用合约
           > contract : 方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
     chainId  : 链ID，需和创世chainId一致
     nonce    : 每次部署和执行合约后需要+1
     gas      : 为交易执行提供的 gas 整数
     gasPrice : 用于每一个支付 gas 的 gasPrice 整数
     keys     : 交易签名的私钥，即部署合约时为部署合约者私钥，调用合约时为调用合约者私钥
     ```  
   * 编译目录下执行 获取cmdWallet 执行文件
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```
   * 执行指令，部署合约   [返回目录](#mulu)
   ```
   ./cmdWallet -j deContract.json -s 127.0.0.1:8081
   ```
   * 返回结果
   ```
   {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"
   }
   ```
   * 根据返回hash,查询合约地址
   ```
   curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66"],"id":1}' http://127.0.0.1:8081
   ```
   * 返回结果   [返回目录](#mulu)
```
 {
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0xe74f729f1b70243bc5c690d80bd79804f6c4ff7f6a48180ba68e391f3822c1ee",
        "blockNumber": 5211561,
        "contractAddress": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
        "cumulativeGasUsed": "0x190eba",
        "from": "0x84db59804e311bdb6806cce6f82c4038b60456a1",
        "gasUsed": "0x190eba",
        "logs": [],
        "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x0000000000000000000000000000000000000000",
        "transactionHash": "0x4b1ea38a5ec21fde14cbf61fd92a7febf50589a8acdf6b455ecae75166962d66",
        "transactionIndex": 0
    }
}
```
   * "contractAddress": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10"，可得到合约地址。


<h6 id='mulu4'> </h6>

#### 2. 执行合约   [返回目录](#mulu)
* 执行合约的json文件为[exContract.json](https://github.com/BaerChain/cpp-lsac/wiki/exContract)
   * 将上述得到的合约地址放入exContract.json文件的to字段
   * exContract.json参数说明
     ```
     from     : [40个字节] 部署合约时为合约部署者地址，执行合约时为调用合约者的地址
     to       : [40个字节] 部署合约时填0或者空，执行合约时为合约地址
     value    : 数值,默认为0
     data     : 数组结构
           > type     : 数值为5表示部署合约，数值为6表示调用合约
           > contract : 方法签名和编码参数的哈希值，即部署合约和执行合约时的input的内容
     chainId  : 链ID，需和创世chainId一致
     nonce    : 每次部署和执行合约后需要+1
     gas      : 为交易执行提供的 gas 整数
     gasPrice : 用于每一个支付 gas 的 gasPrice 整数 
     ```
* 编译目录下执行 获取cmdWallet 执行文件
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```
* 执行合约
   * 本次测试transfer转账函数（转账最小单位1000给地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec）
```
./cmdWallet -j exContract.json -s 127.0.0.1:8081
```
* 返回结果
```
{
   "id": 1,
   "jsonrpc": "2.0",
   "result": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"
}
```
* 根据返回hash,查询合约地址   [返回目录](#mulu)
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c"],"id":1}' http://127.0.0.1:8081
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blockHash": "0x9b9a0387e912bf1b56250473be2c22544f872f7b722d7a92daae599214d1c79a",
        "blockNumber": 5211838,
        "contractAddress": "0xf74444fd4868b6334ec5341cdc4ed8a1a247e6e3",
        "cumulativeGasUsed": "0xc8af",
        "from": "0x84db59804e311bdb6806cce6f82c4038b60456a1",
        "gasUsed": "0xc8af",
        "logs": [
            {
                "address": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
                "blockHash": "0x9b9a0387e912bf1b56250473be2c22544f872f7b722d7a92daae599214d1c79a",
                "blockNumber": 5211838,
                "data": "0x00000000000000000000000000000000000000000000000000000000000003e8",
                "logIndex": 0,
                "polarity": false,
                "topics": [
                    "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
                    "0x000000000000000000000000e79fead329b69540142fabd881099c04424cc49f",
                    "0x000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec"
                ],
                "transactionHash": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c",
                "transactionIndex": 0,
                "type": "mined"
            }
        ],
        "logsBloom": "0x00000000000000000000000001800000000000000000000000000000000000000200000200000000000000000000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000008200000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000000000000000000000102000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
        "status": "1",
        "to": "0x709fb7a8e70b09bff61f7b0688f33de718ef6a10",
        "transactionHash": "0xdf4307f0fc67ba8f04c6c0153a4610c2c636e1f472359e8931a6994043a4306c",
        "transactionIndex": 0
    }
}
```
> 由返回结果可以看到执行转账transfer成功的logs


<h6 id='mulu5'> </h6>

#### 3. brc_call方法介绍   [返回目录](#mulu)
* brc_call主要用于查询合约不上链功能的函数，如查询余额等
* 请求
```
{"jsonrpc":"2.0","method":"brc_call","params":[{"from":"0x84db59804e311bdb6806cce6f82c4038b60456a1","to":"0x709fb7a8e70b09bff61f7b0688f33de718ef6a10","data":"0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec"}
```
* 指令
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_call","params":[{"from":"0x84db59804e311bdb6806cce6f82c4038b60456a1","to":"0x709fb7a8e70b09bff61f7b0688f33de718ef6a10","data":"0x70a08231000000000000000000000000e523e7c59a0725afd08bc9751c89eed6f8e16dec"}, "latest"],"id":1}' http://127.0.0.1:8081
```
* 参数说明
```
from : 执行合约功能的发起地址
to   : 合约地址
data : 函数及其参数的序列化数据，本例为查询地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec余额的序列化数据
```
* 返回结果
```
{
   "id": 1,
   "jsonrpc": "2.0",
   "result": "0x00000000000000000000000000000000000000000000000000000000000003e8"
}
```

