## 自动兑换Cookie的转账交易

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()


#### 1. 转账前查询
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

#### 2. 自动兑换Cookie的转账交易说明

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
 	    "m_autoExNum":"0x2540be400",
 	    "m_transferNum":"0x5f5e100",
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

* 参数说明
```
from     : 类型为string，交易发起地址
to       : 类型为string，固定地址，不能更改
value    : 类型为string，16进制，默认为0x0
data     : 自动兑换cookie转账交易数据，数组结构
           > type                  : 类型为int，交易识别号，固定为9，表示自动兑换cookie的转账交易
           > m_autoExType          : 类型为int，自动兑换cookie的类型
                                     > m_autoExType为1时，表示交易发起地址指定自己用BRC兑换cookie，且交易手续费用由自己花费
                                     > m_autoExType为2时，表示交易发起地址指定被转账地址用BRC兑换cookie，且交易手续费用由被转账地址花费
           > m_autoExNum           : 类型为string，16进制，表示转账BRC的数量
           > m_transferNum         : 类型为string，16进制，用于兑换cookie的BRC数量
           > m_from                : 类型为string，发起交易的地址，即上述from地址
           > m_to                  : 类型为string，接受转账的地址
chainId  : 类型为string，16进制，链ID， 必须和链创世chainId相同
nonce    : 类型为string，16进制，nonce值,每次执行后+1
gas      : 类型为string，16进制，为交易执行提供的 gas 整数
gasPrice : 类型为string，16进制，用于每一个支付 gas 的 gasPrice 整数
keys     ：交易发起地址私钥
```

