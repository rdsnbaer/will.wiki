## 自动兑换Cookie的转账交易

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 自动兑换Cookie的转账交易说明](#mulu1)
* [转账json文件](#mulu1)
* [参数说明](#mulu2)
#### [2. 转账前查询](#mulu3)
#### [3. 自动兑换cookie的转账方式1](#mulu4)
* [m_autoExType为1的转账](#mulu4)
* [执行指令](#mulu5)
* [查询结果](#mulu6)
#### [4. 自动兑换cookie的转账方式2](#mulu7)
* [m_autoExType为2的转账](#mulu7)
* [执行指令](#mulu8)
* [查询结果](#mulu9)


<h6 id='mulu1'> </h6>

#### 1. 自动兑换Cookie的转账交易说明 [返回目录](#mulu)

* 转账json文件(transaction_auto.json)
```json
{
    "source":[
    {
        "from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	{
            "type":9,
 	    "m_autoExType":1,
 	    "m_autoExNum":"0x5f5e100",
 	    "m_transferNum":"0x2540be400",
	    "m_from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
	    "m_to":"0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f"
	}
	],
 	"chainId":"0x1",
	"nonce":"0x1",
	"gas":"0x13800",
  	"gasPrice":"0x5"
    }
    ],
    "keys":[
	"8DxYCrGwN95oiQwebaspHBRCxprWG3ZV1pNYLh37uBuq"
    ]
}
```

<h6 id='mulu2'> </h6>

* 参数说明 [返回目录](#mulu)
```
from     : 类型为string，交易发起地址
to       : 类型为string，固定地址，不能更改
value    : 类型为string，16进制，默认为0x0
data     : 自动兑换cookie转账交易数据，数组结构
           > type                  : 类型为int，交易识别号，固定为9，表示自动兑换cookie的转账交易
           > m_autoExType          : 类型为int，自动兑换cookie的类型
                                     > m_autoExType为1时，表示交易发起地址指定自己用BRC兑换cookie，且交易手续费用由自己花费
                                     > m_autoExType为2时，表示交易发起地址指定被转账地址用BRC兑换cookie，且交易手续费用由被转账地址花费
           > m_autoExNum           : 类型为string，16进制，用于兑换cookie的BRC数量
           > m_transferNum         : 类型为string，16进制，表示转账BRC的数量
           > m_from                : 类型为string，发起交易的地址，即上述from地址
           > m_to                  : 类型为string，接受转账的地址
chainId  : 类型为string，16进制，链ID， 必须和链创世chainId相同
nonce    : 类型为string，16进制，nonce值,每次执行后+1
gas      : 类型为string，16进制，为交易执行提供的 gas 整数
gasPrice : 类型为string，16进制，用于每一个支付 gas 的 gasPrice 整数
keys     ：交易发起地址私钥
```

<h6 id='mulu3'> </h6>

#### 2. 转账前查询   [返回目录](#mulu)
* 查询指令
   * 查询地址0x695193772208fb21b8cae0096ddea871d74e82cb余额情况
```
 curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0x695193772208fb21b8cae0096ddea871d74e82cb","latest"]}' http://127.0.0.1:8111
```

* 查询结果
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x695193772208fb21b8cae0096ddea871d74e82cb",
        "BRC": "0x174876e800",    => 转换为10进制，且8位精度可知该地址有1000个BRC   
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x0",         => 可知该地址无cookie
        "ballot": "0x0",
        "cookieinsummury": "0x0",
        "nonce": "0x0",
        "poll": "0x0",
        "vote": null
    }
}
```

<h6 id='mulu4'> </h6>

#### 3. 自动兑换cookie的转账方式1 [返回目录](#mulu)
* 即m_autoExType为1的转账
```
{
    "source":[
    {
	"from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	    {
		"type":9,
  		"m_autoExType":1,               => 类型为1，可知为交易发起地址用BRC兑换cookie,且由交易发起地址支付手续费用
		"m_autoExNum":"0x5f5e100",      => 转换为10进制，且8位精度可知交易发起地址用1个BRC去兑换cookie
		"m_transferNum":"0x2540be400",  => 转换为10进制，且8位精度可知为转账100个BRC
		"m_from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
		"m_to":"0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f"
	    }
	],
	"chainId":"0x1",
	"nonce":"0x1",
	"gas":"0x13800",
	"gasPrice":"0x5"
    }
    ],
    "keys":[
	"8DxYCrGwN95oiQwebaspHBRCxprWG3ZV1pNYLh37uBuq"
    ]
}
```
> 备注：地址0x695193772208fb21b8cae0096ddea871d74e82cb向地址0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f转账

<h6 id='mulu5'> </h6>

* 执行指令 [返回目录](#mulu)
```
./cmdWallet -j ./transaction_auto.json -s 127.0.0.1:8111
```
* cmdWallet 执行文件获取
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```

<h6 id='mulu6'> </h6>

* 查询结果 [返回目录](#mulu)
   * 使用brc_getBalance接口查询
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x695193772208fb21b8cae0096ddea871d74e82cb", => 交易发起地址
        "BRC": "0x14ee752300",      => 转换为10进制，且8位精度可得,该交易发起地址现有899个BRC,由刚才的转账可知转账用了100个BRC,兑换cookie用了1个BRC，所以BRC数量由最初的1000个，交易后为现在的899个
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x5f1afb8",     => 转换为10进制，且8位精度可得，该交易发起地址现有0.9972524个cookie(扣除手续费后)
        "ballot": "0x0",
        "cookieinsummury": "0x0",
        "nonce": "0x1",
        "poll": "0x0",
        "vote": null
    }
}
```
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f",   => 被转账地址
        "BRC": "0x2540be400",      => 转换为10进制，且8位精度可得，被转账地址现有100个BRC，由上述转账情况可知数量吻合
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x0",          => 现有cookie为0，由上述转账情况可知数量吻合
        "ballot": "0x0",
        "cookieinsummury": "0x0",
        "nonce": "0x0",
        "poll": "0x0",
        "vote": null
    }
}
```

<h6 id='mulu7'> </h6>

#### 4. 自动兑换cookie的转账方式2 [返回目录](#mulu)
* 即m_autoExType为2的转账
```
{
    "source":[
    {
	"from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	{
	    "type":9,
 	    "m_autoExType":2,               => 类型为2，可知为交易发起地址指定被转账地址用BRC兑换cookie,且由被转账地址支付手续费用
 	    "m_autoExNum":"0x5f5e100",      => 转换为10进制，且8位精度可知指定被转账地址用1个BRC去兑换cookie
 	    "m_transferNum":"0x2540be400",  => 转换为10进制，且8位精度可知为转账100个BRC
	    "m_from":"0x695193772208fb21b8cae0096ddea871d74e82cb",
	    "m_to":"0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f"
	}
	],
 	    "chainId":"0x1",
	    "nonce":"0x1",
	    "gas":"0x13800",
 	    "gasPrice":"0x5"
    }
    ],
    "keys":[
	"8DxYCrGwN95oiQwebaspHBRCxprWG3ZV1pNYLh37uBuq"
    ]
}
```
> 备注：地址0x695193772208fb21b8cae0096ddea871d74e82cb向地址0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f转账

<h6 id='mulu8'> </h6>

* 执行指令  [返回目录](#mulu)
```
./cmdWallet -j ./transaction_auto.json -s 127.0.0.1:8111
```
* cmdWallet 执行文件获取
```
cd cpp-lsac/build : 进入目录
cmake ..          : 执行指令
make              : 执行指令   
cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
```

<h6 id='mulu9'> </h6>

* 查询结果  [返回目录](#mulu)
   * 使用brc_getBalance接口查询
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x695193772208fb21b8cae0096ddea871d74e82cb", => 交易发起地址
        "BRC": "0x129a693f00",       => 转换为10进制，且8位精度可得，交易发起地址现有799个BRC，因为刚才转账100个BRC,所以交易后由之前的899个BRC变为现在的799个BRC
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x5f1afb8",      => 转换为10进制，且8位精度可得，该交易发起地址现有0.9972524个cookie，数量不变
        "ballot": "0x0",
        "cookieinsummury": "0x0",
        "nonce": "0x2",
        "poll": "0x0",
        "vote": null
    }
}
```

```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
        "Address": "0x74ad8b5c9ef47a8cc01cb1cf7da7510b54e8318f",   => 被转账地址
        "BRC": "0x4a221e700",      => 转换为10进制，且8位精度可得，被转账地址现有199个BRC，因为交易地址虽然再次转账100个BRC被
                                      被转账地址，但是也指定其花费1个BRC去兑换cookie，所以被转账地址现有199个BRC
        "FBRC": "0x0",
        "FBalance": "0x0",
        "balance": "0x5f1afb8",    => 转换为10进制，且8位精度可得，被转账地址现有0.9972524个cookie(支付交易手续费用后)
        "ballot": "0x0",
        "cookieinsummury": "0x0",
        "nonce": "0x0",
        "poll": "0x0",
        "vote": null
    }
}
```

* 备注：以上交易数据均为测试数据，实际情况及手续费用请以实际为准