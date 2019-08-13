## 提交转账交易
* 请求
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
> 注：在所有交易前必须先解锁转出账户

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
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
## 被签名交易json说明
### 关于投票(vote)
* 请求Json文件(vote_data.json)
```json
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":1,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
				"m_vote_type":5,
				"m_vote_numbers":"1"
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}
```
* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params参数说明
```
from     : 投票账户地址(随m_vote_type改变)
to       : 固定地址，不能更改
value    : 默认为0
data     : 投票交易数据，数组结构
           > type           : 类型固定为1，表示投票
           > m_from         : 投票账户地址
           > m_to           : 被投票账户地址
           > m_vote_type    : (1)投票交易类型(1：买票 2:卖票 5：投票 6：取消投票)
                              (2)本例类型为5，如选择1、2、6则m_from和m_to地址为同一地址
                              (3)注意：投票操作前需要进行(1:买票操作)；被投票的地址需要成为竞选人
           > m_vote_numbers : 票数
chainId  : 链ID,必须和链创世chainId相同
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : from地址的私钥     
```
> 备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作


### 关于转账交易json文件
#### 方式1：请求Json文件(transfer1_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	   }

```

#### 方式2：请求Json文件(transfer2_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"042610e447c94ff0824b7aa89fab123930edc805",
		"value":"0x8",
		"data":[],
		"chainId":"1",
		"nonce":"0x1",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}


```
#### 方式3：请求Json文件(transfer3_data.json),批量转账,本次为包含2个转账数据,data中最多不能超过50个转账数据
```
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"e79fead329b69540142fabd881099c04424cc49f",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x10000"
			},
			{
				"type":2,
				"m_from":"e79fead329b69540142fabd881099c04424cc49f",
				"m_to":"eee227766ba28fa6abc9ec8fea0c56188bbd54c5",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x10000"
			}
		],
		"chainId":"1",
		"nonce":"0xf",
		"gas":"0x138080",
		"gasPrice":"0x5"
	}
```

```
备注 ： > 当to填其他地址，且data不为空时，默认to为调用的合约地址，且将from中
	转出value(value如果也有值)的值到to中，一般禁止此种操作
       > 如果value有数值,data里面也有数据,转账则以data数据的转账为准
```

* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)

* params参数说明
```
from     : 转出账户地址
to       : 固定地址，不能更改
value    : 默认为0
data     : 转账交易数据，数组结构,如果为转账方式2,则传空
           > type                  : 类型固定为2，表示转账交易
           > m_from                : 发起转账的地址，跟交易发起者地址相同
           > m_to                  : 接受转账的地址
           > m_transcation_type    : 默认为1，表示转账
           > m_transcation_numbers : 转账的数量,默认为16进制
chainId  : 链ID, 必须和链创世chainId相同
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : from地址的私钥 
```

* 说明 : 对于转账操作,精度为8位精度,即如果需要转1个BRC,m_transcation_numbers的值需要填:100000000



### 关于交易所
#### 挂单交易，请求Json文件(pending_data.json)

```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":3,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_type":1,
				"m_token_type":1,
				"m_buy_type":1,
				"m_num":"0x989680",
				"m_price":"0x989680"
			}
		],
		"chainId":"1",
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}
```
* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params参数说明
```
from     ：挂单地址
to       ：固定地址，不能更改
data     : 挂单详细数据 
           > type         : 类型固定为3，表示挂单交易
           > m_from       : 挂单地址
           > m_type       : 买卖类型(1 : 卖，2 : 买)
                            注：当m_type为1时，m_price必须为0
           > m_token_type : 币种类型(1 : cookie)
           > m_buy_type   : 价格类型(0 : 市价, 1 : 限价) 
                            注 : (1)当m_buy_type为1时，m_num和m_price不能为0
                                 (2)当m_buy_type为0时，m_num为0，m_pirce不为为0
                                 (3)以市价挂单时(即m_buy_type为0时)，交易池中需要有能将其戳和成功的对应的单，否则，校检不能通过，导致不能挂单
           > m_num        : 买、卖的数量(cookie) (数量为8位精度，即1颗Cookie为100000000;可传入最小值为10000,表示0.0001颗Cookie;此时规定m_num的值必须以4个0结尾)
           > m_price      : 当m_buy_type为1时，为买、卖每个cookie的单价（单价为8位精度，即单价1为100000000;可传入最小值为10000,表示单价的0.0001;此时规定m_price的值必须以4个0结尾）
                            当m_buy_type为0时，为买、卖cookie的总价（总价为8位精度，发起交易时为100000000,即传入的最小值为100000000;此时规定此时规定m_price的值必须以8个0结尾）
value    : 默认为0
chainId  : 链ID, 必须和链创世chainId相同
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : 挂单地址私钥
```
```
备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，
	且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作
```
#### 撤单交易, 请求Json文件(cancel_data.json)

```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":4,
		         "m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```
* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params参数说明
```
from     ：撤单地址
to       ：固定地址，不能更改
data     : 撤单数据 
           > type   : 类型固定为4，表示撤单交易
           > m_hash : 被撤销单的hash值，通过hash值找到所挂的单，然后撤销挂单
value    : 默认为0
chainId  : 链ID, 必须和链创世chainId相同
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys     : 撤单地址私钥
```
> 备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作

* 到此前，批量转账、批量挂单、批量撤单的功能正在纳入评估，在以后的开发中会逐步实现这些功能



## 收益分红领取
### 关于分红收益(receivingIncome)
* 请求Json文件(receiving_data.json)
```json
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x0",
		"data":[
			{
				"type":8,
				"m_incomeType":1
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}
```
* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params参数说明
```
from     : 投票账户地址(随m_vote_type改变)
to       : 固定地址，不能更改
value    : 默认为0
data     : 投票交易数据，数组结构
           > type           : 类型固定为1，表示投票
           > m_from         : 投票账户地址
           > m_incomeType   : 收益类型（1、区块打包手续费分红领取 2、撮合系统手续费分红领取） 
chainId  : 链ID,必须和链创世chainId相同
nonce    : nonce值,每次执行后+1
gas      : 为交易执行提供的 gas 整数
gasPrice : 用于每一个支付 gas 的 gasPrice 整数
keys        

```

## 投票交易、转账交易、挂单交易、撤单交易执行指令及查询
### 投票交易
* 执行指令示例：
> 根据实际情况分别执行：(1：买票 2:卖票 5：投票 6：取消投票)
> 指令示例：
```
./cmdWallet -j ./vote_data.json -s 10.0.6.122:33050
```
#### 若执行1：买10票
* 查询指令
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffce",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0xa",
	"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x0",
        "vote":null
    }
}
```
> "ballot":"0xa",表示票数为10，买票成功；如果没有进行买票操作，则为0

#### 若执行2：卖出1票
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffd3",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb2e899b80",
        "ballot":"0x9",
	"cookieinsummury": "0x0",
        "nonce":"0x2",
        "poll":"0x0",
        "vote":null
    }
}
```
> "ballot":"0x9",表示票数为9，卖出1票

#### 若执行5：投票5票
* 查询指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffd3",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb274e6940",
        "ballot":"0x4",
	"cookieinsummury": "0x0",
        "nonce":"0x3",
        "poll":"0x0",
        "vote":[
        {
            "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
            "vote_num":"0x5"
        }
        ]
    }
}
```
> 地址"Address":"0x6e8c3d142894db1e06a026497f6b506c49069908" 给

> 地址 "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec" 

> 投票5票:"vote_num":"0x5"
* 查询0xe523e7c59a0725afd08bc9751c89eed6f8e16dec得票情况
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1dfc3c700884a60c4000000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x5",
        "vote":null
    }
}
```
> 可以看到地址0xe523e7c59a0725afd08bc9751c89eed6f8e16dec已得到5票投票："poll":"0x5"

#### 若执行6：取消投票1票
* 查询指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1dfc3c700884a60c4000000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x4",
        "vote":null
    }
}
```
> 此时地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的得票数为4票："poll":"0x4"，表明投票人撤销了1张投票


### 转账交易
#### 转账示例
* 转账前查询
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["e523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.0.41:36100
```
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["042610e447c94ff0824b7aa89fab123930edc805","-1"]}' 10.0.0.41:36100
```
* 查询结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1f711def073e900000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88ddd94000",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x0",
        "poll":"0x0",
        "vote":null
    }
}
```
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0x042610e447c94ff0824b7aa89fab123930edc805",
        "BRC":"0x1f711def073e900000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88ddd94000",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x0",
        "poll":"0x0",
        "vote":null
    }
}
```
> 地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的BRC数量为"BRC":"0x1f711def073e900000"

> 地址：0x042610e447c94ff0824b7aa89fab123930edc805的BRC数量为"BRC":"0x1f711def073e900000"

#### 测试转账1BRC
* 执行指令示例(3种方法指令相同)
```
../cmdWallet -j ./1_transfer_data.json -s 10.0.0.41:36100
```
* 查询结果
```
{"id":1,"jsonrpc":"2.0","result":"0x3d55b1004e779b7533aaa6c06835538ff1ad9b0701f5531a322f9903acea1b08"}
```
> 表示转账成功

#### 查询转账结果
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1f711def073e8fffff",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88d6ffb5c0",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x0",
        "vote":null
    }
}
```
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":
    {
        "Address":"0x042610e447c94ff0824b7aa89fab123930edc805",
        "BRC":"0x1f711def073e900001",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88ddd94000",
        "ballot":"0x0",
	"cookieinsummury": "0x0",
        "nonce":"0x0",
        "poll":"0x0",
        "vote":null
    }
}
```

> 地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的BRC数量为"BRC":"0x1f711def073e8fffff",减少1BRC,

> 地址：0x042610e447c94ff0824b7aa89fab123930edc805的BRC数量为"BRC":"0x1f711def073e900001",增加1BRC,

> 表明转账成功

### 关于交易所挂单说明
* 相关说明和指令请参照

[Editing BaerChain撮合系统RPC接口](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain撮合系统RPC接口/_edit)



### 关于投票交易、转账交易、挂单交易、撤单交易的data数据如何封装和序列化
* 可参考如下代码
> wallet.cpp

```
bytes packed_operation_data(const std::vector<std::shared_ptr<operation>> &op) {
    if (!op.size()) {
        return bytes();
    }
    RLPStream rlp;
    std::vector<bytes> _v;
    for (auto &p : op) {
        // rlp.append(p->serialize());
        _v.push_back(p->serialize());
    }
    rlp.appendVector<bytes>(_v);
    return rlp.out();
}
```

> transcation_operation.h
```
namespace transationTool
{
#define SERIALIZE_MACRO(r, data, elem) data.append(elem);
#define OPERATION_SERIALIZE(MEMBERS)                             \
    virtual bytes serialize()  const                                  \
    {                                                            \
        RLPStream stream(BOOST_PP_SEQ_SIZE(MEMBERS));            \
        BOOST_PP_SEQ_FOR_EACH(SERIALIZE_MACRO, stream, MEMBERS); \
        return stream.out();                                     \
    }
#define UNSERIALIZE_MACRO(r, data, i, elem) \
    elem = data[i].convert<decltype(elem)>(RLP::LaissezFaire);
#define OPERATION_UNSERIALIZE(CALSS, MEMBERS)                    \
    CALSS(const bytes& Data)                                     \
    {                                                            \
        RLP rlp(Data);                                           \
        BOOST_PP_SEQ_FOR_EACH_I(UNSERIALIZE_MACRO, rlp, MEMBERS) \
    }

enum op_type : uint8_t
{
    null = 0,
    vote = 1,
    brcTranscation = 2,
    pendingOrder = 3,
    cancelPendingOrder = 4,
    deployContract =5,
    executeContract =6,
    changeMiner = 7,
    receivingincome = 8
};
struct operation
{
    virtual ~operation() {}
    static op_type get_type(const bytes& data)
    {
        try
        {
            RLP rlp(data);
            return (op_type)rlp[0].toInt<uint8_t>();
        }
        catch (const boost::exception& e)
        {
            // TODO throw exception or log message
            std::cout << "exception get type" << std::endl;
            return null;
        }
    }

    virtual bytes serialize() const{ return bytes(); }
};
struct vote_operation : public operation
{
    Address m_from;
    Address m_to;
    size_t m_vote_numbers = 0;
    uint8_t m_type = null;
    uint8_t m_vote_type = 0;
    vote_operation(
        op_type type, const Address& from, const Address& to, uint8_t vote_type, size_t vote_num)
      : m_type(type), m_from(from), m_to(to), m_vote_type(vote_type), m_vote_numbers(vote_num)
    {}
    /// unserialize from data
    /// \param Data
    OPERATION_UNSERIALIZE(vote_operation, (m_type)(m_from)(m_to)(m_vote_type)(m_vote_numbers))

    /// bytes serialize this struct
    /// \return  bytes
    OPERATION_SERIALIZE((m_type)(m_from)(m_to)(m_vote_type)(m_vote_numbers))

    virtual ~vote_operation() {}
};

struct transcation_operation : public operation
{
    uint8_t m_type = null;
    Address m_from;
    Address m_to;
    uint8_t m_Transcation_type = 0;
    u256 m_Transcation_numbers = 0;
    transcation_operation(op_type type, const Address& from, const Address& to,
        uint8_t transcation_type, u256 transcation_num)
      : m_type(type),
        m_from(from),
        m_to(to),
        m_Transcation_type(transcation_type),
        m_Transcation_numbers(transcation_num)
    {}
    /// unserialize from data
    /// \param Data
    OPERATION_UNSERIALIZE(
        transcation_operation, (m_type)(m_from)(m_to)(m_Transcation_type)(m_Transcation_numbers))

    /// bytes serialize this struct
    /// \return  bytes
    OPERATION_SERIALIZE((m_type)(m_from)(m_to)(m_Transcation_type)(m_Transcation_numbers))
};

struct pendingorder_opearaion : public operation
{
    uint8_t m_type = null;
    Address m_from;
    u256 m_Pendingorder_num = 0;
    u256 m_Pendingorder_price = 0;
    ex::order_type m_Pendingorder_type = ex::order_type::null_type;
    ex::order_token_type m_Pendingorder_Token_type = ex::order_token_type::BRC;
    ex::order_buy_type m_Pendingorder_buy_type = ex::order_buy_type::all_price;
    pendingorder_opearaion(){}
    pendingorder_opearaion(
        op_type type, const Address& from, ex::order_type pendingorder_type, ex::order_token_type _pendingorder_token_type,
        ex::order_buy_type _pendingorder_buy_type, u256 pendingorder_num, u256 pendingorder_price)
      : m_type(type),
        m_from(from),
        m_Pendingorder_type(pendingorder_type),
        m_Pendingorder_Token_type(_pendingorder_token_type),
        m_Pendingorder_buy_type(_pendingorder_buy_type),
        m_Pendingorder_num(pendingorder_num),
        m_Pendingorder_price(pendingorder_price)
    {}

//	OPERATION_UNSERIALIZE(pendingorder_opearaion, (m_type)(m_from)(m_Pendingorder_type)(m_Pendingorder_Token_type)(m_Pendingorder_buy_type)(m_Pendingorder_num)(m_Pendingorder_price))
    pendingorder_opearaion(const bytes& Data){
        RLP rlp(Data);
        m_type = rlp[0].convert<uint8_t>(RLP::LaissezFaire);
        m_from = rlp[1].convert<Address>(RLP::LaissezFaire);
        m_Pendingorder_type = (ex::order_type)rlp[2].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_Token_type = (ex::order_token_type)rlp[3].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_buy_type = (ex::order_buy_type)rlp[4].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_num = rlp[5].convert<u256>(RLP::LaissezFaire);
        m_Pendingorder_price = rlp[6].convert<u256>(RLP::LaissezFaire);
    }


//	OPERATION_SERIALIZE((m_type)(m_from)(m_Pendingorder_type)(m_Pendingorder_Token_type)(m_Pendingorder_buy_type)(m_Pendingorder_num)(m_Pendingorder_price))
    virtual bytes serialize()  const{
        RLPStream stream(7);
        stream.append((uint8_t)m_type);
        stream.append(m_from);
        stream.append((uint8_t)m_Pendingorder_type);
        stream.append((uint8_t)m_Pendingorder_Token_type);
        stream.append((uint8_t)m_Pendingorder_buy_type);
        stream.append(m_Pendingorder_num);
        stream.append(m_Pendingorder_price);
        return stream.out();
    }
};

struct cancelPendingorder_operation : public operation
{
    h256 m_hash;
    uint8_t m_type = 4;
    uint8_t m_cancelType = 3;

    cancelPendingorder_operation(){}
    cancelPendingorder_operation(uint8_t type, uint8_t cancel_type,h256 _hash):m_type(type), m_cancelType(cancel_type), m_hash(_hash)
    {}

    OPERATION_UNSERIALIZE(cancelPendingorder_operation, (m_type)(m_cancelType)(m_hash))

    OPERATION_SERIALIZE((m_type)(m_cancelType)(m_hash))
};
}

struct receivingincome_operation : public operation
{
    uint8_t m_type;
    uint8_t m_receivingType;   //1.Receive block fee redemption  2.Receive a matching system fee
    Address m_from;
    receivingincome_operation(){}
    receivingincome_operation(op_type _type, uint8_t _receivingType, Address _from) : m_type(_type), m_receivingType(_receivingType),m_from(_from)
    {}

    OPERATION_UNSERIALIZE(receivingincome_operation, (m_type)(m_receivingType)(m_from))

    OPERATION_SERIALIZE((m_type)(m_receivingType)(m_from))

};

```