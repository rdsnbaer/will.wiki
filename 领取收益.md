## 领取收益(get_received)

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 请求json文件](#mulu1)
#### [2. 领取收益说明](#mulu2)

<h6 id='mulu1'> </h6>

#### 1. 请求json文件   [返回目录](#mulu)
* get_received.json文件说明
   * 备注: 查询能获取的出块收益请点击[brc_getQueryBlockReward](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-RPC%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3#rpc9)
   * 备注: 查询能获取的撮合系统收益请点击[brc_getQueryExchangeReward](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-RPC%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3#rpc10)
```json
{
	"source":[
	{
		"from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x0",
		"data":[
			{
				"type":8,
				"m_receivingType":1,
				"m_from":"0x042610e447c94ff0824b7aa89fab123930edc805"
			}
		],
		"chainId":"0x0",
		"nonce":"0x0",
		"gas":"0x13808",
		"gasPrice":"0x5"
	}
	],
	"keys":[
		"8kZJMg3BfpkD6yzWh84N2ACPZaqWSZof1G23YQ7PD3u6"
	]
}

```


* params参数说明
```
from     : 类型string,发起领取收益的地址
to       : 类型string,固定地址，不能更改
value    : 类型string,默认为"0x0"
data     : 领取收益的数据 
           > type            : 类型为int,固定为8，表示领取收益
           > m_receivingType : 类型为int, 1:表示领取出块收益, 2:表示领取撮合系统的收益 
           > m_from          : 类型string,发起领取收益的地址

chainId  : 类型string,链ID,16进制 必须和链创世chainId相同
nonce    : 类型string,16进制,nonce值,每次执行后+1
gas      : 类型string,16进制,为交易执行提供的 gas 整数
gasPrice : 类型string,16进制,用于每一个支付 gas 的 gasPrice 整数
```
> 备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作


<h6 id='mulu2'> </h6>

#### 2. 领取收益说明   [返回目录](#mulu)
* 说明
   * 收益条件: 只有给出块人投了有效票数, 并且块有交易产生,就会得到相应的收益

* 编译目录下执行 获取cmdWallet 执行文件(本例使用离线钱包说明)
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```

* 2.1 出块收益领取
   * 上述json文件字段m_receivingType的值为1,即 "m_receivingType":1
   * 执行指令
     ```
     ./cmdWallet -j 1-changeMiner.json -s 39.104.206.147:8866
     ```
   * 返回结果
     ```
     {"id":1,"jsonrpc":"2.0","result":"0x0ebcbba36d33cc1b2168591d03267662845f7db9a1d7656cc6e6f65719131bc6"}
     ```
* 2.2 撮合收益同出块收益,只是上述json文件字段m_receivingType的值为2,即 "m_receivingType":2
     
   























