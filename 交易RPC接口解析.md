## BaerChain RPC接口文档

<h6 id='mulu'> </h6>

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)


投票|撮合|区块信息      
|:--|:--|:--
[brc_getBallot](#rpc1)|[brc_getPendingOrderPool](#rpc5)|[brc_blockNumber](#rpc14)
[brc_getElector](#rpc2)|[brc_getPendingOrderPoolForAddr](#rpc6)|[brc_chainId](#rpc15)
[brc_getObtainVote](#rpc3)|[brc_getSuccessPendingOrder](#rpc7)|[brc_protocolVersion](#rpc16)
[brc_getVoted](#rpc4)|[brc_getSuccessPendingOrderForAddr](#rpc8)|[brc_gasPrice](#rpc17)
账户交易|交易数据查询解析|区块信息 
[brc_getQueryBlockReward](#rpc9)|[brc_getAnalysisData](#rpc20)|[brc_coinbase](#rpc18)
[brc_getQueryExchangeReward](#rpc10)|[brc_inspectTransaction](#rpc21)|[brc_getBlockByHash](#rpc19)
[brc_getBalance](#rpc11)|[brc_getBlockDetialByHash](#rpc22)|[brc_getBlockByNumber](#rpc27)
[brc_sendRawTransaction](#rpc12)|[brc_getBlockDetialByNumber](#rpc23)|[brc_getBlockTransactionCountByNumber](#rpc28)
[brc_getTransactionReceipt](#rpc13)|[brc_getTransactionDetialByBlockHashAndIndex](#rpc24)|[brc_getTransactionByBlockHashAndIndex](#rpc29)
[brc_getTransactionByHash](#rpc31)|[brc_getTransactionDetialByBlockNumberAndIndex](#rpc25)|[brc_getTransactionByBlockNumberAndIndex](#rpc30)
[brc_getTransactionCount](#rpc32)|[brc_getTransactionDetialByHash](#rpc26)|[brc_getUncleCountByBlockHash](#rpc33)
| |[brc_call](#rpc36)|
| |[brc_estimateGasUsed](#rpc37)|


<h6 id='rpc1'> </h6>

### brc_getBallot : 查询地址的可投票数 [返回目录](#mulu)


* 请求
```
{"jsonrpc":"2.0","method":"brc_getBallot","params":["cccc7a30bf688c060524dfd759fe2627ed3387bc", "latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBallot","params":["cccc7a30bf688c060524dfd759fe2627ed3387bc", "latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 要查询的地址
         > 数组下表1: 区块高度,默认为latest
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x2"
}
```

* 参数说明
```
result : 当前地址拥有的可投票数
```


<h6 id='rpc2'> </h6>

### brc_getElector : 查询候选人集合及其得票情况     [返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，默认"latest"
```

* 返回结果
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
	"electors": [{
	"address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
 	"vote_num": "0x0"
    }, {
        "address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
        "vote_num": "0x0"
     }, {
         "address": "0xc3eb4d16a99e0a04de3242729a759a45809d2628",
	 "vote_num": "0x0"
     }, {
         "address": "0x02b3d7c2f9f53f5bbcb3794da5282566f5632b46",
  	 "vote_num": "0x0"
     }, {
	 "address": "0xd15c70cb560cea42995c9f52858778aa8b08c1c1",
	 "vote_num": "0x0"
     }, {
	 "address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
	 "vote_num": "0x2" (可以看到此时改地址已得2票)
     }]
   }
}
```

* 参数说明
```
address 　: 候选人地址
vote_num　: 候选人得票数
```

<h6 id='rpc3'> </h6>

### brc_getObtainVote : 查询指定候选人得票数		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getObtainVote","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getObtainVote","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,默认为"latest"
```

* 返回结果
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
	"addrsss": "0x6e8c3d142894db1e06a026497f6b506c49069908",
	"obtain_vote": "0x2"
    }
}
```

* 参数说明
```
addrsss     : 查询地址
obtain_vote : 该地址总得票数 
```


<h6 id='rpc4'> </h6>

### brc_getVoted : 查询指定账号的投票情况		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getVoted","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名，如：brc_getVoted
params : 数组结构，参数列表 
         > 数组下标0 : 账户地址
         > 数组下标1 : 默认传latest,表示最新区块
```

* 返回结果
```json
{
  "id": 9,
  "jsonrpc": "2.0",
  "result": {
    "total_voted_num": "0x2",
    "vote": [{
      "address": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
      "voted_num": "0x2"
    }]
  }
}
```
* 参数说明
```
result          : json-object array, 地址对应票数
total_voted_num : 总投出票数
vote            : 投票数组，显示给哪些地址投票信息
                  > address   : 被投票的地址 
                  > voted_num : 被投票的数量
```


<h6 id='rpc5'> </h6>

### brc_getPendingOrderPool : 获取交易池中存在的订单		[返回目录](#mulu)
*	请求

```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "FUEL", "10","latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPool","params":["sell", "FUEL", "10","latest"],"id":1}' http://127.0.0.1:8111
```


* 参数说明
```
method : [必填] 方法名，如：brc_getPendingOrderPool
params : [必填] 参数列表，数组结构
         > 数组下标0 ： 买、卖类型，buy表示买、sell表示卖(本例为"sell")
         > 数组下标1 ： 币种类型，FUEL(Cookie)
         > 数组下标2 ： 数据量，默认为10
         > 数组下标3 ： 区块高度,默认传latest,表示最新区块
```

* 返回结果
```json
{
"id":1,
"jsonrpc":"2.0",
"result":[{
	"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"Hash":"0xe8e0b418bc0c5c999accbf63849ac40b10f5aced8cee8bc3a86c8d5174327c1e",
	"create_time":"0x16afe84eb48",
	"order_token_type":"FUEL",
	"order_type":"sell",
	"price":"200000000",
	"source_amount":"100000000000",
	"token_amount":"100000000000"},
     {
	"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
	"Hash":"0xe8e0b418bc0c5c999accbf63849ac40b10f5aced8cee8bc3a86c8d5174327c1e",
	"create_time":"0x16afe84eb48",
	"order_token_type":"FUEL",
	"order_type":"sell",
	"price":"200000000",
	"source_amount":"10000000000",
	"token_amount":"100000000000"
}]
}
```
* 返回参数说明
```
result           : json-object array交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
create_time      : 交易发起的时间戳
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型，buy表示买，sell表示卖
price            : 单价 (8位精度，如：单价为2，那么则输入200000000)
source_amount    : 总共挂出数量（8位精度，如：卖2个Cookie，则是200000000）
token_amount     : 未成交的数量（8位精度，如：未成交数量为1.8个，则是180000000）
```


<h6 id='rpc6'> </h6>

### brc_getPendingOrderPoolForAddr : 获取指定地址的撮合交易		[返回目录](#mulu)

*	请求：
```
{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "10", "latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getPendingOrderPoolForAddr","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec", "10", "latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : [必填]，方法名，如：brc_getPendingOrderPoolForAddr
params : [必填]，参数列表，数组结构
         > 数组下标0 ：发起交易地址，如：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec
         > 数组下标1 ：数据量，默认为10
         > 数组下标2 ：区块高度，(可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```
*	返回结果
```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"},
           {
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6f4d0684e25cb76930ae5965b627e56b0c4a030231b83a7f6b1b8e21e48e5819",
		"create_time":"0x16afe6f1d40",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000",
		"source_amount":"10000000000",
		"token_amount":"10000000000"
}]
}
```
* 参数说明
```
result           : json-object array,交易数组
Address          : 挂单地址
Hash             : 等待撮合的交易hash
create_time      : 交易发起的时间戳
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型，buy表示买，sell表示卖
price            : 单价(8位精度，如：单价为1，那么则输入100000000)
source_amount    : 总共挂出数量（8位精度，如：卖1个Cookie，则是100000000）
token_amount     : 未成交的数量 (8位精度，如：未成交数量为0.8个，则是80000000）
```



<h6 id='rpc7'> </h6>

### brc_getSuccessPendingOrder : 获取已经成功的撮合交易		[返回目录](#mulu)
* 备注: 本接口暂未开放, 以下示例仅供参考
*	请求：
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}
```

*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrder","params":["100", "latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名，如：brc_getSuccessPendingOrder 
params : 数组结构，参数列表
         > 数组下标0 : 交易量,默认为100
         > 数组下标1 : 区块高度,(可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```

*	返回结果
```json
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Acceptor":"0x00000000000000000000000000000000766f7465",
		"AcceptorHash":"0x0000000000000000000000000000000000000000000000000000000000000001",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x97098f7b39cfda4c97b1d2feac29d6a338ab712760c9dca5e55fea889ab14156",
		"amount":"1000000000",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"buy",
		"price":"100000000"},
           {
		"Acceptor":"0x00000000000000000000000000000000766f7465",
		"AcceptorHash":"0x0000000000000000000000000000000000000000000000000000000000000001",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x97098f7b39cfda4c97b1d2feac29d6a338ab712760c9dca5e55fea889ab14156",
		"amount":"1000000000",
		"create_time":"0x16af74b89e0",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"buy",
		"price":"100000000"
	}]
}
```

* 参数说明
```
result           : json-object array,交易数组
Acceptor         : 接受撮合交易的地址
Address          : 发起挂单撮合的地址
AcceptorHash     : 被撮合地址的交易的hash
Hash             : 发起撮合交易地址的hash
amount           : 代币的数量(8位精度)
create_time      : 撮合交易发起的时间戳
order_buy_type   : 限价only_price、市价all_price
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型 buy表示买，sell表示卖
price            : 单价（8位精度）
```

<h6 id='rpc8'> </h6>

### brc_getSuccessPendingOrderForAddr : 获取指定地址已经撮合成功的交易		[返回目录](#mulu)
* 本接口暂未开放,以下示例仅供参考
*	请求
```
{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0xffe917db507e44e0a050227708f6af7ecf21790c", "1562312503000", "1562312603000", "30", "latest"],"id":1}
```
*	指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getSuccessPendingOrderForAddr","params":["0x41ff923c81d7a47f262f9fca7359014cdc19c7f7", "1562312503000", "1562312603000", "30", "latest"],"id":1}' http://127.0.0.1:8111
```
*	参数说明
```
method : [必填]，方法名，如：brc_getSuccessPendingOrderForAddr
params : [必填]，参数例表，数组结构
		 > 数组下标0 : 要查询的地址
		 > 数组下标1 : 开始查询的时间(需要为十进制)
		 > 数组下标2 : 结束查询的世间(必须大于开始查询的时间,时间需要为十进制)
		 > 数组下标3 : 查询的撮合成功的交易数量(最大不能超过50条)
		 > 数组下标4 : 区块高度,默认传latest,表示最新区块 
```
*	返回结果
```
{
	"id":1,
	"jsonrpc":"2.0",
	"result":[{
		"Acceptor":"0x41ff923c81d7a47f262f9fca7359014cdc19c7f7",
		"AcceptorHash":"0x6e7cf0151803927f2b9f0934b2f6a667cf87b7c23d7a86317ccd6fe165b9097c",
		"Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"Hash":"0x6ec92e0214b0d1b8517dc909c737da0c73bc8fbb19df3accd2b71d96a1696daf",
		"amount":"1000000000",
		"create_time":"0x16bc114eed8",
		"order_buy_type":"only_price",
		"order_token_type":"FUEL",
		"order_type":"sell",
		"price":"100000000"
	}]
}
```

*	参数说明
```
result           : json-object array,交易数组
Acceptor	 : 接受撮合交易的地址
AcceptorHash	 : 被撮合地址的交易的hash
Address		 : 发起挂单撮合的地址
Hash		 : 发起撮合交易地址的hash
amount		 : 代币的数量(8位精度)
order_buy_type   : 限价only_price、市价all_price
order_token_type : 币种类型，FUEL(Cookie)
order_type       : 买卖类型 buy表示买，sell表示卖
price            : 单价(8位精度)
```


<h6 id='rpc9'> </h6>

### brc_getQueryBlockReward : 查询投票人地址及出块人地址的出块奖励		[返回目录](#mulu)
   * 备注 : 能得到出块奖励的地址分为2种: 一种是出块人地址,另一种时普通用户投了票且他投过票的地址在出块人之中
         
* 请求
```
{"jsonrpc":"2.0","method":"brc_getQueryBlockReward","params":["042610e447c94ff0824b7aa89fab123930edc805", "latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getQueryBlockReward","params":["042610e447c94ff0824b7aa89fab123930edc805", "latest"],"id":1}' http://127.0.0.1:8111

```

* 参数说明
```
method : 方法名
params : 参数列表,
         > 数组下标0 : 出块人地址
         > 数组下标1 : 区块高度,默认传latest,表示最新区块
```
* 返回结果
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
	 "CookieFeeIncome": "0x267cac"
  }
}
```
* 参数说明
```
BRC     : 出块人得到的BRC奖励数量,8位精度,16进制
Cookies : 出块人得到的Cookies奖励数量,8位精度,16进制
```


<h6 id='rpc10'> </h6>

### brc_getQueryExchangeReward : 查询出块人得到的撮合交易奖励		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getQueryExchangeReward","params":["042610e447c94ff0824b7aa89fab123930edc805", "latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getQueryExchangeReward","params":["042610e447c94ff0824b7aa89fab123930edc805", "latest"],"id":1}' http://127.0.0.1:8111

```

* 参数说明
```
method : 方法名
params : 参数列表,
         > 数组下标0 : 出块人地址
         > 数组下标1 : 区块高度,默认传latest,表示最新区块
```
* 返回结果
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
	 "queryExchangeReward": {
	 "BRC": "0x10df6",
	 "Cookies": "0x71960"
	 }
  }
}
```
* 参数说明
```
BRC     : 出块人得到的BRC奖励数量,8位精度,16进制
Cookies : 出块人得到的Cookies奖励数量,8位精度,16进制
```


<h6 id='rpc11'> </h6>

### brc_getBalance : 获取账户信息		[返回目录](#mulu)
* 请求：
```
{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params：["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":22,"method":"brc_getBalance","params":["0xffe917db507e44e0a050227708f6af7ecf21790c","latest"]}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名,如：brc_getBalance
params : 数组结构，参数列表
         > 数组下标0 : 账户地址，如：0xffe917db507e44e0a050227708f6af7ecf21790c
         > 数组下标1 : 区块高度（可传入值为:latest,earliest,pending),默认传latest,表示最新区块
```
* 返回结果1
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0xa4d88ddd94000",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88ddafb848",
		"ballot": "0x0",
		"cookieinsummury": "0x0",
		"nonce": "0x3",
		"poll": "0x0",
		"vote": null
	}
}
```
* 返回结果2
```
{
	"id": 22,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"BRC": "0xa0ddd70e38900",
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xa4d88dd7129ac",
		"ballot": "0x1869e",
		"cookieinsummury": "0x681654",
		"nonce": "0x18",
		"poll": "0x1",
		"vote": [{
			"Address": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"vote_num": "0x1"
		}, {
			"Address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
			"vote_num": "0x2"
		}]
	}
}
```

* 参数说明
```
Address     		: 账户地址，如：0x042610e447c94ff0824b7aa89fab123930edc805
BRC         		: 账户地址拥有的链币数量
FBRC        		: 账户地址被冻结的链币数量
FBalance    		: 账户地址被冻结的燃料币数量
balance     		: 账户地址拥有的燃料币数量
ballot      		: 账户地址可投出的票数
cookieinsummury		: 出块收益
poll        		: 地址如果是竞选地址，则是其他账户投给该账户的票数
nonce       		: 记录交易发送者的次数
vote        		: 投票情况
			> 为null表示没有被投票
			> 有数据,则记录给哪些地址投了票
				> Address	: 记录被投票者地址
				> vote_num  	: 记录给被投票者投的票数
```


<h6 id='rpc12'> </h6>

### brc_sendRawTransaction : 提交交易		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://127.0.0.1:8111
```
* 指令参数说明
```
"method" : [必填] 方法名，如：brc_sendRawTransaction
"params" : [必填] 参数列表，如：①
```

> ①签名交易的raw值,string类型，如下：
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```

* 返回示例
```json
{
    "id": 12,
	"jsonrpc": "2.0",
	"result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
* 返回参数说明
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" 交易hash
```


<h6 id="rpc13"> </h6>

### brc_getTransactionReceipt : 获取交易凭证		[返回目录](#mulu)
* 请求：
```
{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}
```

* 指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getTransactionReceipt","params":["0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954"],"id":1}' http://127.0.0.1:8111
```
* 参数说明
```
method : 方法名，如：brc_getTransactionReceipt
params : 数组结构，参数列表，默认为1个元素
         数组下标0 : 交易hash
```
* 返回结果
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"blockHash": "0xf65ad7f07d991a93ffd3e7f6d45fab3c0f6022b55c7dd53b5c615477ccbc88eb",
		"blockNumber": 1159,
		"contractAddress": "0xbb211c682d917ebf0383e8a3c2e6b4de148a645f",
		"cumulativeGasUsed": "0x5208",
		"from": "0xffe917db507e44e0a050227708f6af7ecf21790c",
		"gasUsed": "0x5208",
		"logs": [],
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"stateRoot": "0xa34fc2b8e86f5ae37d66c3cc775fe9fe0891a8a557c4d92dc32f7f20f3e0e131",
                "status": "1",
		"to": "0xffff19f5ada6a28821ce0ed74c605c8c086ceb35",
		"transactionHash": "0x1b80fdfa871bdb16c4e3a2c28f066984ea073724bfc848cffa510749c5eea954",
		"transactionIndex": 0
	}
}
```
* 参数说明
```
blockHash         : 交易所在块的哈希
blockNumber       : 交易所在块的编号
contractAddress   : 部署合约时为合约地址；否则为随机值
cumulativeGasUsed : 区块累计gas消耗
from              : 交易发送方地址
gasUsed           : gas消耗
logs              : 本次交易生成的日志对象数组
logsBloom         : bloom过滤器，轻客户端用来快速提取相关日志
stateRoot         : 交易状态根
status            : 交易状态 1表示成功 0表示失败
to                : 交易接收方地址，对于合约创建交易该值为0
transactionHash   : 交易哈希
transactionIndex  : 交易在块内的索引序号
```


<h6 id='rpc14'> </h6>

### brc_blockNumber : 获取区块高度		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_blockNumber","params":[],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名，如：brc_blockNumber
params : 参数列表，默认为空
```
* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x10e1"
}
```
* 参数说明
```
result : 当前区块高度
```


<h6 id='rpc15'> </h6>

### brc_chainId : 获取链ID		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":20,"method":"brc_chainId","params":[]}' http://127.0.0.1:8111
```
* 参数说明
```
method : 方法名, 如：brc_chainId
params : 数组结构，默认为空
```
* 返回示例
```json
{
	"id": 20,
	"jsonrpc": "2.0",
	"result": "0x23"
}
```
* 参数说明
```
result : 表示的链ID，十六进制
```


<h6 id='rpc16'> </h6>
	
### brc_protocolVersion : 返回当前Baer链协议的版本		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","method":"brc_protocolVersion","params":[],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_protocolVersion","params":[],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名，如：brc_blockNumber
params : 参数列表，默认为空
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x3f"
}
```

* 参数说明
```
result : 当前Baer链协议的版本
```

<h6 id='rpc17'> </h6>

### brc_gasPrice : 查询当前的gas价格		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","method":"brc_gasPrice","params":[],"id":17}
```
* 指令示例
```
 curl -d '{"jsonrpc":"2.0","method":"brc_gasPrice","params":[],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，默认为空
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0xc"
}
```

* 参数说明
```
result : 最小单位的当前gas价格
```




<h6 id='rpc18'> </h6>

### brc_coinbase : 查询客户端的coinbase地址		[返回目录](#mulu)

* 请求
```
'{"jsonrpc":"2.0","method":"brc_coinbase","params":[],"id":17}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_coinbase","params":[],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，默认为空
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x880bb80005873e49e7a6bb126d3c74315688fd36"
}
```

* 参数说明
```
result :  20 bytes - 当前coinbase地址
```


<h6 id='rpc19'> </h6>

### brc_getBlockByHash : 通过区块哈希查询区块		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByHash","params":["0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a",true],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名,如：brc_getBlockByHash
params : 数组结构，参数列表
         > 数组下标0：区块哈希，如：0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xa",
		"parentHash": "0x02e17ab283e1533df680a748938b38a79f955f58682130ebdc02ed8f00a66c22",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0xe535b3abd8ae1574ef4870587ca3cb6c29701659cdef214f5c51b385d55861ae7d45c8534485e6d49d93a8f0f857cd259a4f725b1eceb51de23f16b71201f25f00",
		"size": "0x48",
		"stateRoot": "0x4f9dd28259090b3946f9c94a39e6e1f04e46433b3b80943b5f752304d598b7b4",
		"timestamp": "0x16c811ee3c8",
		"totalDifficulty": "0xdc",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xc13c96ac7f6456cfc51a893db809b968b842be0a7f5cb1a6f099ec1a05c3afb1",
			"blockNumber": "0xa",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xfad645eb5c77dc8bed9ef51b88f8130b80b25c3884ab4f8b0f3afbb4770943cd",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x1",
			"r": "0xf11dcb619d626f5cc427a58a28835a88fb03505d33420e0c8e412fc30cba4890",
			"s": "0x503afee857237caf2cb7cd0da80c56a61725e5d6930ed91173f380c9062f8648",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x3263f9005b856915f42427ded1ede61eca74eff8ffa7248c94553d91bce77c7b",
		"uncles": []
	}
}

```

* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas   : 此交易实际消耗的燃料值
        > blockHash : 此交易所在区块的区块哈希
        > blockNum  : 此交易所在区块的区块高度
        > from      : 交易发起人
        > gas       : 此交易预期给定的燃料值
        > gasPrice  : 此交易实际燃料单价
        > hash      : 此交易的hash值
	> input     : 交易或合约的data序列化数据,请查看备注
        > nonce     : 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v         : 交易签名
        > r         : 交易签名
        > s         : 交易签名
        > to        : 固定地址
        > value     : 数值
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```
* 备注: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

<h6 id='rpc20'> </h6>

###  brc_getAnalysisData : 解析序列化数据		[返回目录](#mulu)
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getAnalysisData","params":["0xf864b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94042610e447c94ff0824b7aa89fab123930edc8050183010000b1f00294cccc7a30bf688c060524dfd759fe2627ed3387bc94eee227766ba28fa6abc9ec8fea0c56188bbd54c50183010000"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数,即需要解析的序列化数据,必须为已经确认的几种自定义交易的序列化数据如:1. vote; 2. brcTranscation; 3. pendingOrder; 4. cancelPendingOrder以及receivingincome,其余均视作无效数据
```
#### 返回结果,以下提供几种实例,具体返回以实际为准
* 返回结果1 如果单笔brcTranscation转账交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"transcation_numbers": "0x3b9aca00",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* 返回结果2 如果两笔brcTranscation转账交易,多笔则包含更多
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0x042610e447c94ff0824b7aa89fab123930edc805",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}, {
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xeee227766ba28fa6abc9ec8fea0c56188bbd54c5",
		"transcation_numbers": "0x10000",
		"transcation_type": "0x2",
		"type": "0x2"
	}]
}
```
* 如果是挂单pendingOrder交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"buy_type": "0x1",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"num": "0x2710",
		"pendingorder_type": "0x1",
		"price": "0x2710",
		"token_type": "0x1",
		"type": "0x3"
	}]
}
```

* 如果是撤单cancelOrder交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
        "cancelType": "0x3",				                                
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",
        "type":"0x4"  
	}]
}
```

* 如果是vote交易
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": [{
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"to": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"type": "0x1",
		"vote_numbers": "0xa",
		"vote_type": "0x1"
	}]
}
```
* 如果传入的数据的不正确(包括部署合约和执行合约均不解析),则会返回以下错误
```
{
	"error": {
		"code": 0,
		"data": null,
		"message": "Invalid data format!"
	},
	"id": 1,
	"jsonrpc": "2.0"
}
```


<h6 id='rpc21'> </h6>

### brc_inspectTransaction : 解析交易数据		[返回目录](#mulu)
* 请求
```
'{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}'
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_inspectTransaction","params":["0xf8968005831388009400000000000000000000000000000000766f746580b6f5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a00026a025558263644754242d8488873590512926b53039c8f10676a5454cf38558c783a0772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea"],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数,即需要解析的交易数据
```

* 返回结果
```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"data": "0xf5b4f30294cccc7a30bf688c060524dfd759fe2627ed3387bc94695193772208fb21b8cae0096ddea871d74e82cb018609184e72a000",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138800",
		"gasPrice": "0x5",
		"hash": "0x38c6313ce4bcb60e6b94f88f49ca3eae06ba4d265e9c5c396d43c8fbbbc26389",
		"nonce": "0x0",
		"r": "0x25558263644754242d8488873590512926b53039c8f10676a5454cf38558c783",
		"s": "0x772d6e9d8bc0084bf40d022adca0cde6adf4e3b6ee0c2d3667c59659ea187cea",
		"sighash": "0x7fe50e82c5281726f424851a4645e7b8dcce076a81f68df34ee45509e4405d09",
		"to": "0x00000000000000000000000000000000766f7465",
		"v": "0x1",
		"value": "0x0"
	}
}
```
* 参数说明
```
data 		: 序列化数据
from 		: 交易发起地址
gas  		: 此交易预期给定的燃料值
gasPrice 	: 此交易实际燃料单价
hash 		: 交易hash
nonce 		: 交易发起人的交易数量,每次发起一笔交易nonce+1
r 		: 交易签名
s 		: 交易签名
v 		: 交易签名
to 		: 固定地址
sighash 	: 签名hash
value 		: 数值
```


<h6 id='rpc22'> </h6>

### brc_getBlockDetialByHash : 通过区块哈希查询区块并解析交易数据		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockDetialByHash","params":["0xe8fb3338a779656aec4dcc580210fc9d57a8e11a3ec7e50c94aab20d08ffe8e7", true],"id":1}
```

* 指令示例
```
curl -X POST --data '{"jsonrpc":"2.0","method":"brc_getBlockDetialByHash","params":["0xe8fb3338a779656aec4dcc580210fc9d57a8e11a3ec7e50c94aab20d08ffe8e7", true],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名,如：brc_getBlockByHash
params : 数组结构，参数列表
         > 数组下标0：区块哈希，如：0x1a7a749eb4d83db06d1797726ba8357afd5d07f962f9631d8623e11389b1052a
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"author": "0xe79fead329b69540142fabd881099c04424cc49f",
		"extraData": "0xd68094302e392e322b2b39383963524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xe8fb3338a779656aec4dcc580210fc9d57a8e11a3ec7e50c94aab20d08ffe8e7",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0xe79fead329b69540142fabd881099c04424cc49f",
		"number": "0xc3",
		"parentHash": "0xb3b3a5ea47bbdf14f211becfabc1cb5ca20d4474cf0aafa1fedcf20ad7ccd35e",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0x2a818e493b06d0702ce265e359ff81c9370fb95841a19d7d8979d3e5f3ce3ff03bb3ceab789180bfdd174c970a8a2a966a1209c0b7fba5b7f2541c0e1ed45b9801",
		"size": "0x0",
		"stateRoot": "0x454c5967eb05a0b34811ad1e46fcef44008c04f6f4daf58ee915efba3a71d395",
		"timestamp": "0x16c91288aa8",
		"totalDifficulty": "0xf50",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xe8fb3338a779656aec4dcc580210fc9d57a8e11a3ec7e50c94aab20d08ffe8e7",
			"blockNumber": "0xc3",
			"from": "0xe79fead329b69540142fabd881099c04424cc49f",
			"gas": "0x138000",
			"gasPrice": "0x5",
			"hash": "0xe95af798afdc7bd34fdf6ce41448fc4338f244dfe028f12907d37b2e512eb94d",
			"input": "0xf3b2f10294e79fead329b69540142fabd881099c04424cc49f94b119c4dacf4b09fa44ab4ed8df9271acb50e69c901843b9aca00",
			"nonce": "0x3",
			"r": "0x215345a614cf329ada3dcc07156aac7b79f581a63aba6838932d077d6c6f7492",
			"s": "0x59423ccf87d51c925d84a016ea0b2ddb874b5ca960031b147b3e1683897450e3",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"txdata": [{
				"from": "0xe79fead329b69540142fabd881099c04424cc49f",
				"to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",
				"transcation_numbers": "0x3b9aca00",
				"transcation_type": "0x1",
				"type": "0x2"
			}],
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0xd0245f8cec1526febcfc2e2407ce1d6a7639b880122966944970a15e24e4b8d9",
		"uncles": []
	}
}

```

* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas   : 此交易实际消耗的燃料值
        > blockHash : 此交易所在区块的区块哈希
        > blockNum  : 此交易所在区块的区块高度
        > from      : 交易发起人
        > gas       : 此交易预期给定的燃料值
        > gasPrice  : 此交易实际燃料单价
        > hash      : 此交易的hash值
	> input	    : 交易或合约的data序列化数据,请查看备注
        > txdata    : 解析该笔交易的input数据,合约不解析,本例为由解析可知为转账交易,具体解析数据以实际返回为准,详细请查看备注2
        > nonce     : 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v         : 交易签名
        > r         : 交易签名
        > s         : 交易签名
        > to        : 固定地址
        > value     : 数值
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```

* 备注1: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

* 备注2: txdata解析的数据类型有    [返回目录](#mulu)
   * 1. 转账 请参考[转账交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
   ```
    "txdata": [{
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",   => 发起转账的地址
        "to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",     => 接受转账的地址
        "transcation_numbers": "0x3b9aca00",                    => 转账的数量
        "transcation_type": "0x1",                              => 默认值,固定为0x1
        "type": "0x2"                                           => 交易识别号,固定为0x2，表示brcTranscation转账交易
    }]
   ```
   * 2. 挂单 请参考[挂单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
   ```
    "txdata": [{
        "buy_type": "0x0",                                     => 价格类型, 0表示市价,1表示限价
        "from": "0xdb6124227e944f54f578b9544efbe5c98c928b02",  => 挂单交易(pendingOrder)发起地址
        "num": "0x0",                                          => 买、卖的数量
        "pendingorder_type": "0x2",                            => 买卖类型,1表示卖,2表示买
        "price": "0xa2fb405800",                               => 价格
        "token_type": "0x1",                                   => 币种,1表示cookie
        "type": "0x3"                                          => 交易识别号,固定为3，表示挂单交易(pendingOrder)
    }]
   ```
   * 3. 撤单 请参考[撤单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder#mulu)
   ```
    "txdata": [{
        "cancelType": "0x3",				                                => 默认值,固定为3
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",	=> 被撤销单的hash值
        "type":"0x4"   									=> 交易识别号, 固定为4，表示撤单交易
   }]
   ```
   * 4. vote投票  请参考[vote投票交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
   ```
   "txdata": [{	                                                        
        "type":"0x1",                                              => 交易识别号,类型固定为1,表示vote交易
        "from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",         => vote交易发起地址
        "to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",         => 接受vote交易的地址
        "vote_type":"0x5",                                         => 1：买票 2:卖票 5：投票 6：取消投票,本例为5表示投票
        "vote_numbers":"0xa"                                       => 票数
    }]
   ```

<h6 id='rpc23'> </h6>

### brc_getBlockDetialByNumber : 获取指定区块的信息及解析区块的交易数据		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockDetialByNumber","params":["1", true],"id":1}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockDetialByNumber","params":["1", true],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块高度，如：1,10进制
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"author": "0xe79fead329b69540142fabd881099c04424cc49f",
		"extraData": "0xd68094302e392e322b2b62356162524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f94",
		"hash": "0xa7ffe064c5b7e47d63e62d9e8aba67ba74fc2ea8d5e6ee3a88ae3d741953edf8",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0xe79fead329b69540142fabd881099c04424cc49f",
		"number": "0x1",
		"parentHash": "0x921882ecf97914b46674b32333e656766e9dbd313d09eaa208c9fd13e03029e9",
		"receiptsRoot": "0xdb5120eeb1b13c44d0ad6d20560f34c0e0768c97c72d8772b2d2eec542a64e98",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0x0639b87f3a7197786c3479b2a679dfc2d5bf49efbacb530725783cdf895166aa7f1dd263217d726d1dca22926d0ff5329347f49f73b18bf9eb9710f1706cf55f00",
		"size": "0x0",
		"stateRoot": "0x0d942ca88bad1f6b53583ecc796099a730fd28d63e01c15df76d1908e96ad0a5",
		"timestamp": "0x16c940475c0",
		"totalDifficulty": "0x28",
		"transactions": [{
			"baseGas": "0x5f94",
			"blockHash": "0xa7ffe064c5b7e47d63e62d9e8aba67ba74fc2ea8d5e6ee3a88ae3d741953edf8",
			"blockNumber": "0x1",
			"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"gas": "0x138000",
			"gasPrice": "0x5",
			"hash": "0xdcbc38562d012b70a30516924b479d1b374131422cacd8d350cbc99249b538a6",
			"input": "0xf2b1f00294e523e7c59a0725afd08bc9751c89eed6f8e16dec94b119c4dacf4b09fa44ab4ed8df9271acb50e69c901833b9aca",
			"nonce": "0x0",
			"r": "0xe063fb2410aa7ef14735ecba5070134f11ac78b5cd16ffa273dc3036468417ec",
			"s": "0x513561c56c5231de4c9b1bacc949032e8667da386c09caf894bff264831045fd",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"txdata": [{
				"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",
				"transcation_numbers": "0x3b9aca",
				"transcation_type": "0x1",
				"type": "0x2"
			}],
			"v": "0x0",
			"value": "0x0"
		}],
		"transactionsRoot": "0x00fb46951758c9dcd9e83efeea6e89af2c9b1bb9f56164f5caeecfc634887e1c",
		"uncles": []
	}
}

```



* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas	: 此交易实际消耗的燃料值
        > blockHash : 此交易所在区块的区块哈希
        > blockNum  : 此交易所在区块的区块高度
        > from		: 交易发起人
        > gas		: 此交易预期给定的燃料值
        > gasPrice	: 此交易实际燃料单价
        > hash		: 此交易的hash值
	> input		: 交易或合约的data序列化数据,请查看备注
        > nonce		: 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v 		: 交易签名
        > r 		: 交易签名
        > s 		: 交易签名
        > to 		: 固定地址
        > value 	: 交易数量,自定义交易时数量为0
transactionsRoot : 区块交易总哈希
        > txdata    : 解析该笔交易的input数据,合约不解析,本例为由解析可知为转账交易,具体解析数据以实际返回为准,详细请查看备注2
uncles           : 区块叔块
```

* 备注1: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

* 备注2: txdata解析的数据类型有    [返回目录](#mulu)
   * 1. 转账 请参考[转账交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
   ```
    "txdata": [{
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",   => 发起转账的地址
        "to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",     => 接受转账的地址
        "transcation_numbers": "0x3b9aca00",                    => 转账的数量
        "transcation_type": "0x1",                              => 默认值,固定为0x1
        "type": "0x2"                                           => 交易识别号,固定为0x2，表示brcTranscation转账交易
    }]
   ```
   * 2. 挂单 请参考[挂单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
   ```
    "txdata": [{
        "buy_type": "0x0",                                     => 价格类型, 0表示市价,1表示限价
        "from": "0xdb6124227e944f54f578b9544efbe5c98c928b02",  => 挂单交易(pendingOrder)发起地址
        "num": "0x0",                                          => 买、卖的数量
        "pendingorder_type": "0x2",                            => 买卖类型,1表示卖,2表示买
        "price": "0xa2fb405800",                               => 价格
        "token_type": "0x1",                                   => 币种,1表示cookie
        "type": "0x3"                                          => 交易识别号,固定为3，表示挂单交易(pendingOrder)
    }]
   ```
   * 3. 撤单 请参考[撤单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder#mulu)
   ```
    "txdata": [{
        "cancelType": "0x3",				                                => 默认值,固定为3
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",	=> 被撤销单的hash值
        "type":"0x4"   									=> 交易识别号, 固定为4，表示撤单交易
   }]
   ```
   * 4. vote投票  请参考[vote投票交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
   ```
   "txdata": [{	                                                        
        "type":"0x1",                                              => 交易识别号,类型固定为1,表示vote交易
        "from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",         => vote交易发起地址
        "to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",         => 接受vote交易的地址
        "vote_type":"0x5",                                         => 1：买票 2:卖票 5：投票 6：取消投票,本例为5表示投票
        "vote_numbers":"0xa"                                       => 票数
    }]
   ```

<h6 id='rpc24'> </h6>

### brc_getTransactionDetialByBlockHashAndIndex : 根据指定区块hash和索引查询并解析交易信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionDetialByBlockHashAndIndex","params":["0x33577d2f967249f67f06cfa6b1efcddc95d30d3d35f33805a1d55516f1fe41d1", "0x0"],"id":1}

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionDetialByBlockHashAndIndex","params":["0x33577d2f967249f67f06cfa6b1efcddc95d30d3d35f33805a1d55516f1fe41d1", "0x0"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块哈希
         > 数组下标1：指定区块中交易序号
```

* 返回结果
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x33577d2f967249f67f06cfa6b1efcddc95d30d3d35f33805a1d55516f1fe41d1",
		"blockNumber": "0x15b",
		"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"gas": "0x138000",
		"gasPrice": "0x5",
		"hash": "0x39ffd9856997ad057bcca0d52b1ca02166f386f6b7f7f82ed8e7c39711e0af4f",
		"input": "0xf3b2f10294e523e7c59a0725afd08bc9751c89eed6f8e16dec94b119c4dacf4b09fa44ab4ed8df9271acb50e69c901843b9aca00",
		"nonce": "0x0",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"txdata": [{
			"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",
			"transcation_numbers": "0x3b9aca00",
			"transcation_type": "0x1",
			"type": "0x2"
		}],
		"value": "0x0"
	}
}

```

* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的data序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
txdata           : 解析该笔交易的input数据,合约不解析,本例为由解析可知为转账交易,具体解析数据以实际返回为准,详细请查看备注2
value		 : 数值 
```
* 备注1: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

* 备注2: txdata解析的数据类型有    [返回目录](#mulu)
   * 1. 转账 请参考[转账交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
   ```
    "txdata": [{
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",   => 发起转账的地址
        "to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",     => 接受转账的地址
        "transcation_numbers": "0x3b9aca00",                    => 转账的数量
        "transcation_type": "0x1",                              => 默认值,固定为0x1
        "type": "0x2"                                           => 交易识别号,固定为0x2，表示brcTranscation转账交易
    }]
   ```
   * 2. 挂单 请参考[挂单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
   ```
    "txdata": [{
        "buy_type": "0x0",                                     => 价格类型, 0表示市价,1表示限价
        "from": "0xdb6124227e944f54f578b9544efbe5c98c928b02",  => 挂单交易(pendingOrder)发起地址
        "num": "0x0",                                          => 买、卖的数量
        "pendingorder_type": "0x2",                            => 买卖类型,1表示卖,2表示买
        "price": "0xa2fb405800",                               => 价格
        "token_type": "0x1",                                   => 币种,1表示cookie
        "type": "0x3"                                          => 交易识别号,固定为3，表示挂单交易(pendingOrder)
    }]
   ```
   * 3. 撤单 请参考[撤单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder#mulu)
   ```
    "txdata": [{
        "cancelType": "0x3",				                                => 默认值,固定为3
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",	=> 被撤销单的hash值
        "type":"0x4"   									=> 交易识别号, 固定为4，表示撤单交易
   }]
   ```
   * 4. vote投票  请参考[vote投票交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
   ```
   "txdata": [{	                                                        
        "type":"0x1",                                              => 交易识别号,类型固定为1,表示vote交易
        "from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",         => vote交易发起地址
        "to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",         => 接受vote交易的地址
        "vote_type":"0x5",                                         => 1：买票 2:卖票 5：投票 6：取消投票,本例为5表示投票
        "vote_numbers":"0xa"                                       => 票数
    }]
   ```

<h6 id='rpc25'> </h6>

### brc_getTransactionDetialByBlockNumberAndIndex : 根据指定区块高度和索引查询交易信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionDetialByBlockNumberAndIndex","params":["3", "0x0"],"id":1}

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionDetialByBlockNumberAndIndex","params":["3", "0x0"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块高度,10进制
         > 数组下标1：指定区块中交易序号,16进制
```

* 返回结果
```json
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f94",
		"blockHash": "0x0d0c2afa9a46dff627a7c42839fdb8677ea757bc8172c6a2f26ca651d8819325",
		"blockNumber": "0x3",
		"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"gas": "0x138000",
		"gasPrice": "0x5",
		"hash": "0xdcbc38562d012b70a30516924b479d1b374131422cacd8d350cbc99249b538a6",
		"input": "0xf2b1f00294e523e7c59a0725afd08bc9751c89eed6f8e16dec94b119c4dacf4b09fa44ab4ed8df9271acb50e69c901833b9aca",
		"nonce": "0x0",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"txdata": [{
			"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",
			"transcation_numbers": "0x3b9aca",
			"transcation_type": "0x1",
			"type": "0x2"
		}],
		"value": "0x0"
	}
}
```

* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的data序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
txdata           : 解析该笔交易的input数据,合约不解析,本例为由解析可知为转账交易,具体解析数据以实际返回为准,详细请查看备注2
value		 : 数值 
```
* 备注1: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

* 备注2: txdata解析的数据类型有    [返回目录](#mulu)
   * 1. 转账 请参考[转账交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
   ```
    "txdata": [{
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",   => 发起转账的地址
        "to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",     => 接受转账的地址
        "transcation_numbers": "0x3b9aca00",                    => 转账的数量
        "transcation_type": "0x1",                              => 默认值,固定为0x1
        "type": "0x2"                                           => 交易识别号,固定为0x2，表示brcTranscation转账交易
    }]
   ```
   * 2. 挂单 请参考[挂单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
   ```
    "txdata": [{
        "buy_type": "0x0",                                     => 价格类型, 0表示市价,1表示限价
        "from": "0xdb6124227e944f54f578b9544efbe5c98c928b02",  => 挂单交易(pendingOrder)发起地址
        "num": "0x0",                                          => 买、卖的数量
        "pendingorder_type": "0x2",                            => 买卖类型,1表示卖,2表示买
        "price": "0xa2fb405800",                               => 价格
        "token_type": "0x1",                                   => 币种,1表示cookie
        "type": "0x3"                                          => 交易识别号,固定为3，表示挂单交易(pendingOrder)
    }]
   ```
   * 3. 撤单 请参考[撤单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder#mulu)
   ```
    "txdata": [{
        "cancelType": "0x3",				                                => 默认值,固定为3
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",	=> 被撤销单的hash值
        "type":"0x4"   									=> 交易识别号, 固定为4，表示撤单交易
   }]
   ```
   * 4. vote投票  请参考[vote投票交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
   ```
   "txdata": [{	                                                        
        "type":"0x1",                                              => 交易识别号,类型固定为1,表示vote交易
        "from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",         => vote交易发起地址
        "to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",         => 接受vote交易的地址
        "vote_type":"0x5",                                         => 1：买票 2:卖票 5：投票 6：取消投票,本例为5表示投票
        "vote_numbers":"0xa"                                       => 票数
    }]
   ```
<h6 id='rpc26'> </h6>

### brc_getTransactionDetialByHash : 通过交易哈希查询交易信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionDetialByHash","params":["0x4fd969d4e8347aadc6e7ae05ff105ad03c54712e77ac7dc4b55618e4a1ad9fd1"],"id":1}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionDetialByHash","params":["0x4fd969d4e8347aadc6e7ae05ff105ad03c54712e77ac7dc4b55618e4a1ad9fd1"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：交易hash，默认只有一个参数
```

* 返回结果

```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x9ad6276f53e38edb34e909795ef36dae90630cbd2790d0bb7e6650cd5d846543",
		"blockNumber": "0x2a1",
		"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"gas": "0x138000",
		"gasPrice": "0x5",
		"hash": "0x4fd969d4e8347aadc6e7ae05ff105ad03c54712e77ac7dc4b55618e4a1ad9fd1",
		"input": "0xf3b2f10294e523e7c59a0725afd08bc9751c89eed6f8e16dec94b119c4dacf4b09fa44ab4ed8df9271acb50e69c901843b9aca00",
		"nonce": "0x2",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"txdata": [{
			"from": "0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",
			"transcation_numbers": "0x3b9aca00",
			"transcation_type": "0x1",
			"type": "0x2"
		}],
		"value": "0x0"
	}
}
```



* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的data序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
txdata           : 解析该笔交易的input数据,合约不解析,本例为由解析可知为转账交易,具体解析数据以实际返回为准,详细请查看备注2
value		 : 数值  
```

* 备注1: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空

* 备注2: txdata解析的数据类型有    [返回目录](#mulu)
   * 1. 转账 请参考[转账交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation)
   ```
    "txdata": [{
        "from": "0xe79fead329b69540142fabd881099c04424cc49f",   => 发起转账的地址
        "to": "0xb119c4dacf4b09fa44ab4ed8df9271acb50e69c9",     => 接受转账的地址
        "transcation_numbers": "0x3b9aca00",                    => 转账的数量
        "transcation_type": "0x1",                              => 默认值,固定为0x1
        "type": "0x2"                                           => 交易识别号,固定为0x2，表示brcTranscation转账交易
    }]
   ```
   * 2. 挂单 请参考[挂单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93-pendingOrder)
   ```
    "txdata": [{
        "buy_type": "0x0",                                     => 价格类型, 0表示市价,1表示限价
        "from": "0xdb6124227e944f54f578b9544efbe5c98c928b02",  => 挂单交易(pendingOrder)发起地址
        "num": "0x0",                                          => 买、卖的数量
        "pendingorder_type": "0x2",                            => 买卖类型,1表示卖,2表示买
        "price": "0xa2fb405800",                               => 价格
        "token_type": "0x1",                                   => 币种,1表示cookie
        "type": "0x3"                                          => 交易识别号,固定为3，表示挂单交易(pendingOrder)
    }]
   ```
   * 3. 撤单 请参考[撤单交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%92%A4%E5%8D%95%E4%BA%A4%E6%98%93-cancelPendingOrder#mulu)
   ```
    "txdata": [{
        "cancelType": "0x3",				                                => 默认值,固定为3
        "hash": "0x25beb155269a8bcf26e8ef13652f0d5aba21d8bb0ae5584656c54173406a4f17",	=> 被撤销单的hash值
        "type":"0x4"   									=> 交易识别号, 固定为4，表示撤单交易
   }]
   ```
   * 4. vote投票  请参考[vote投票交易](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93-vote)
   ```
   "txdata": [{	                                                        
        "type":"0x1",                                              => 交易识别号,类型固定为1,表示vote交易
        "from":"c6f73c3b14456434c7db388bcb4fd47377c0d738",         => vote交易发起地址
        "to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",         => 接受vote交易的地址
        "vote_type":"0x5",                                         => 1：买票 2:卖票 5：投票 6：取消投票,本例为5表示投票
        "vote_numbers":"0xa"                                       => 票数
    }]
   ```


<h6 id='rpc27'> </h6>

### brc_getBlockByNumber : 获取指定区块的信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockByNumber","params":["17", true],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名,如：brc_getBlockByNumber
params : 数组结构，参数列表
         > 数组下标0：区块高度，如：17,10进制
         > 数组下标1：指定返回参数是否包含交易信息，默认为：true
```

* 返回结果
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": {
		"author": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"extraData": "0xd68094302e392e302b2b32313163524c696e7578474e55",
		"gasLimit": "0x100000000",
		"gasUsed": "0x5f98",
		"hash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
		"logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
		"miner": "0x880bb80005873e49e7a6bb126d3c74315688fd36",
		"number": "0xbd",
		"parentHash": "0x30cc261ca32244bdaaa4b7ae4c918268c1b4fd72407fd92ce4948eb37a71f4fb",
		"receiptsRoot": "0x22c688cf462219b87d78ea5efeb8f7fe39a426b3ca35bfcfe489f3fa5f23f1d4",
		"sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
		"sign": "0x9cfe4a0ccc8542bf704597d5299f60dd27d69f002b508d2300cd90560b806248711b766ceb2cda237061b333edc763069d3e5d82c9a1ee2641257c00d0578f6401",
		"size": "0x4a",
		"stateRoot": "0xfae894e0477a92bd26c7e1b8bb75545b51e52e791d34dee7d7530d9c6419a2e8",
		"timestamp": "0x16c812f4718",
		"totalDifficulty": "0xed8",
		"transactions": [{
			"baseGas": "0x5f98",
			"blockHash": "0xcfa5fedfd8195abb2f1556f240f49a0769925016677cabf9ed1bde6457993503",
			"blockNumber": "0xbd",
			"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
			"gas": "0x138080",
			"gasPrice": "0x5",
			"hash": "0xdd550ae2b530f9388a2d552c9f6cf7a2ccbdb07eb4a0acb802347d4492c22ee9",
			"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
			"nonce": "0x2",
			"r": "0xa624b1abd0614cc73d7f8b223fa6dac5f2ff25b0df9c4cd901cc6d6c187b4137",
			"s": "0x445e4ec03aa41ad9a1693445b87fb29e99992bf082cede9de28baca5df6ef007",
			"to": "0x00000000000000000000000000000000766f7465",
			"transactionIndex": "0x0",
			"v": "0x1",
			"value": "0x0"
		}],
		"transactionsRoot": "0x0ec3678572758a83fa8437923e931e23dc3ef42f986dc265ecdbc56ee7681588",
		"uncles": []
	}
}

```



* 参数说明

```
author           : 出块地址
extraData        : 额外信息
gasLimit         : 区块定义的燃料上限
gasUsed          : 区块实际使用的燃料数量
hash             : hash值
logsBloom        : 布朗过滤器
miner            : 矿工地址
number           : 区块高度
parentHash       : 父区块哈希
receiptsRoot     : 收据哈希
sha3Uncles       : 叔块哈希
sign             : 区块签名
size             : 区块大小
stateRoot        : 状态哈希
timestamp        : 区块时间戳
totalDifficulty  : 区块总难度
transactions     : 区块包含交易
        > baseGas	: 此交易实际消耗的燃料值
        > blockHash     : 此交易所在区块的区块哈希
        > blockNum      : 此交易所在区块的区块高度
        > from		: 交易发起人
        > gas		: 此交易预期给定的燃料值
        > gasPrice	: 此交易实际燃料单价
        > hash		: 此交易的hash值
	> input		: 交易或合约的data序列化数据,请查看备注
        > nonce		: 交易发起人的交易数量,每次发起一笔交易nonce+1
        > v 		: 交易签名
        > r 		: 交易签名
        > s 		: 交易签名
        > to 		: 固定地址
        > value 	: 交易数量,自定义交易时数量为0
transactionsRoot : 区块交易总哈希
uncles           : 区块叔块
```
* 备注: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空


<h6 id='rpc28'> </h6>

### brc_getBlockTransactionCountByNumber : 查询指定块内的交易数量		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockTransactionCountByNumber","params":["latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockTransactionCountByNumber","params":["latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,真实区块高度，默认"latest",可选字符串"earliest"、或"pending"
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0xf"
}
```

* 参数说明
```
result :  指定块内的交易数量
```



<h6 id='rpc29'> </h6>

### brc_getTransactionByBlockHashAndIndex : 根据指定区块hash和索引查询交易信息		[返回目录](#mulu)
* 请求
```
'{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0x0"],"id":17}'

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockHashAndIndex","params":["0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7","0x0"],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块哈希
         > 数组下标1：指定区块中交易序号
```

* 返回结果
```json
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7",
		"blockNumber": "0x11d",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x43439f12c70fcd32e5a4e8d76429a105308ba8ced9b10b7acfea266361278539",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0x3",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}

```

* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的data序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
value		 : 数值 
```

* 备注: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空


<h6 id='rpc30'> </h6>

### brc_getTransactionByBlockNumberAndIndex : 根据指定区块高度和索引查询交易信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0x0"],"id":17}

```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByBlockNumberAndIndex","params":["947","0x0"],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 数组结构，参数列表
         > 数组下标0：区块高度,10进制
         > 数组下标1：指定区块中交易序号,16进制
```

* 返回结果
```json
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x30fe211d23791fc810abcc9997a76f5657b77c3d75d490feb72b871443f553f7",
		"blockNumber": "0x11d",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x43439f12c70fcd32e5a4e8d76429a105308ba8ced9b10b7acfea266361278539",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0x3",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```

* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的data序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
value		 : 数值 
```
* 备注: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空


<h6 id='rpc31'> </h6>

### brc_getTransactionByHash : 通过交易哈希查询交易信息		[返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionByHash","params":["0xab45b5f8b7fc89bcd01dc7b84e90f14286ceafe169245034e0cf456dffee3fe1"],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名，如：brc_getTransactionByHash
params : 数组结构，参数列表
         > 数组下标0：交易hash，默认只有一个参数
```

* 返回结果

```
{
	"id": 17,
	"jsonrpc": "2.0",
	"result": {
		"baseGas": "0x5f98",
		"blockHash": "0x542e115ef0336eeaf3c3d5ea2d1909ff8b51dd33c6703c91507cab00b13426da",
		"blockNumber": "0x339",
		"from": "0xcccc7a30bf688c060524dfd759fe2627ed3387bc",
		"gas": "0x138080",
		"gasPrice": "0x5",
		"hash": "0x3c6d96f5fc5cb978e04684532ab9fbdea6e1a8d49f688be31d66f192520e2443",
		"input": "0xf3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca00",
		"nonce": "0xd",
		"to": "0x00000000000000000000000000000000766f7465",
		"transactionIndex": "0x0",
		"value": "0x0"
	}
}
```



* 参数说明
```
baseGas		 : 此交易实际消耗的燃料值
blockHash        : 区块哈希
blockNumber      : 区块高度
from             : 交易发起人
gas		 : 此交易预期给定的燃料值
gasPrice	 : 此交易实际燃料单价
hash             : 交易哈希
input		 : 交易或合约的序列化数据,请查看备注
nonce            : 交易记录数
to               : 固定地址
transactionIndex : 区块中的交易序号
value		 : 数值  
```
* 备注: 以转账方式二进行的转账input为空,即: "input":"" , 由[转账方式二](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93-brcTranscation#mulu2) 可知,data的数据为空,所以此时input的数据也为空


<h6 id='rpc32'> </h6>

### brc_getTransactionCount : 返回指定地址发生的交易数量		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionCount","params":["cccc7a30bf688c060524dfd759fe2627ed3387bc", "latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionCount","params":["cccc7a30bf688c060524dfd759fe2627ed3387bc", "latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 要查询的地址
         > 数组下表1: 真实区块高度,默认latest
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x9"
}
```

* 参数说明
```
result : 指定地址发生的交易数量
```


<h6 id='rpc33'> </h6>

### brc_getUncleCountByBlockHash : 使用哈希指定块查询该块的叔伯数量		[返回目录](#mulu)

* 请求
```
{"jsonrpc":"2.0","method":"brc_getUncleCountByBlockHash","params":["0xff532cc5b85e45505c8e85ea29ef58265725a2aebba786bf44424b47a93c24ba"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getUncleCountByBlockHash","params":["0xff532cc5b85e45505c8e85ea29ef58265725a2aebba786bf44424b47a93c24ba"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,32字节，块哈希
```
* 返回结果
```
{
　　"id": 1,
　　"jsonrpc": "2.0",
　　"result": "0x0"
}
```

* 参数说明
```
result : 返回指定块的叔伯数量
```




<h6 id='rpc36'> </h6>

### brc_call : 合约相关数据查询		[返回目录](#mulu)

* 请求
```
{
    "jsonrpc": "2.0",
    "method": "brc_call",
    "params": [
        {
            "from": "e79fead329b69540142fabd881099c04424cc49f",
            "to": "0x6bb313a31fb23dd97d73d02217af51a515db2f41",
            "data": "0x18160ddd",
            "chainid":"0x1"
        },
        "latest"
    ],
    "id": 1
}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_call","params":[{"from":"0xe79fead329b69540142fabd881099c04424cc49f","to":"0x6bb313a31fb23dd97d73d02217af51a515db2f41","data":"0x18160ddd", "chainid":"0x1"}, "latest"],"id":1}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,32字节，块哈希
         > from    : 调用合约者地址
         > to      : 合约地址
         > data    : 要查询合约相应功能函数的签名
         > chainid : 链的chainId, 如: 测试网值为:0x1, 主网为:0xb
```
* 返回结果
```
{
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000974657374546f6b656e0000000000000000000000000000000000000000000000"
}
```

* 参数说明
```
result : 合约查询返回结果
```


<h6 id='rpc37'> </h6>



### brc_estimateGasUsed : 预估交易需要支付的gas数量  [返回目录](#mulu)
* 说明： 本接口预估交易需要支付的gas数量，然后你可用此数量乘以你给的gasPrice，就可以得到你需要支付的手续费用
* 请求
```
{"jsonrpc":"2.0","method":"brc_estimateGasUsed","params":[{"from":"","to":"","value":"","data":""}],"id":17}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_estimateGasUsed","params":[{"from":"0x695193772208fb21b8cae0096ddea871d74e82cb","to":"0x00000000000000000000000000000000766f7465","value":"0x0","data":"0xf1b0ef0294695193772208fb21b8cae0096ddea871d74e82cb94e79fead329b69540142fabd881099c04424cc49f018201df"}],"id":17}' http://127.0.0.1:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，[]中的数据为json格式
         > from  : 交易发起地址，或者为部署合约或者执行合约的地址
         > to    : (1) 一般交易为系统地址，固定为0x00000000000000000000000000000000766f7465；
		   		(2) 如果是部署合约，to为空或者0x0000000000000000000000000000000000000000；
		  		 (3) 如果是执行合约，to为合约的地址。
         > value : (1) 一般默认为0x0;
		  		 (2) 如果是data为空的转账、部署合约时有转账给合约、执行合约时有转账给合约，value为转账BRC的数量。
         > data  : 交易data的序列化数据
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "estimateGasUsed": "0x5f50"
    }
}
```

* 参数说明
```
estimateGasUsed : gas的预估支付数量
```


* 补充说明
> 如果是data为空的转账,如下指令
```
 curl -d '{"jsonrpc":"2.0","method":"brc_estimateGasUsed","params":[{"from":"0x695193772208fb21b8cae0096ddea871d74e82cb","to":"0xe79fead329b69540142fabd881099c04424cc49f","value":"0x5f5e100","data":""}],"id":17}' http://127.0.0.1:8111 
```

* 返回结果
```	
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": {
        "estimateGasUsed": "0x5208"
    }
}
```




