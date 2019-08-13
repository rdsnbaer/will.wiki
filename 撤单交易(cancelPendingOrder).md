#### 撤单交易(cancelPendingOrder)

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