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

