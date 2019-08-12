#### 挂单交易(pendingOrder)

```json
{
	"from":"e79fead329b69540142fabd881099c04424cc49f",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	    {
		"type":3,
		"m_from":"e79fead329b69540142fabd881099c04424cc49f",
		"m_type":2,
		"m_token_type":1,
		"m_buy_type":0,
  		"m_num":"0x0",
		"m_price":"0x5f5e100"
	     }
	  ],
	"chainId":"0x1",
	"nonce":"0x0",
	"gas":"0x9c40",
	"gasPrice":"0x5"
}
```
* [可查看代码进行json组装](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params参数说明
```
from     ：类型为string,挂单交易(pendingOrder)发起地址
to       ：类型为string,固定地址，不能更改
value    : 类型为string,默认为"0x0"
data     : 类型为string,挂单详细数据 
           > type         : 类型为int,固定为3，表示挂单交易(pendingOrder)
           > m_from       : 类型为string,挂单交易(pendingOrder)发起地址,与from相同
           > m_type       : 类型为int (1 : 卖，2 : 买)                           
           > m_token_type : 类型为int,币种(1 : cookie)
           > m_buy_type   : 类型为int,价格类型(0 : 市价, 1 : 限价) 
                            注 : (1)当m_buy_type为1时，m_num和m_price不能为0
                                 (2)当m_buy_type为0时，m_num为0，m_pirce不为为0
                                 (3)以市价挂单时(即m_buy_type为0时)，交易池中需要有能将其戳和成功的对应的单，否则，校检不能通过，导致不能挂单
           > m_num        : 类型为string,16进制,买、卖的数量(cookie) (数量为8位精度，即1颗Cookie为100000000;可传入最小值为10000,表示0.0001颗Cookie;此时规定m_num的值转换为10进制时必须以4个0结尾)
           > m_price      : 类型为string,16进制,当m_buy_type为1时，为买、卖每个cookie的单价（单价为8位精度，即单价1为100000000;可传入最小值为10000,表示单价的0.0001;此时规定m_price的值转换为10进制时必须以4个0结尾）
                            当m_buy_type为0时，为买、卖cookie的总价（总价为8位精度，发起交易时为100000000,即传入的最小值为100000000;此时规定此时规定m_price的值转换为10进制时必须以8个0结尾）

chainId  : 类型为string,16进制,链ID, 必须和链创世chainId相同
nonce    : 类型为string,16进制,nonce值,每次执行后+1
gas      : 类型为string,16进制,为交易执行提供的 gas 整数
gasPrice : 类型为string,16进制,用于每一个支付 gas 的 gasPrice 整数
```
* 说明

```
备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，
	且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作

#### 挂单交易(pendingOrder)测试
* 1. 以市价买cookie
```
{
	"from":"e79fead329b69540142fabd881099c04424cc49f",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0",
	"data":[
	    {
		"type":3,
		"m_from":"e79fead329b69540142fabd881099c04424cc49f",
		"m_type":2,       (2表示买)
		"m_token_type":1, (1表示cookie)
		"m_buy_type":0,   (0表示市价)
		"m_num":"0x0",      ()
		"m_price":"0x5f5e100"
	     }
	 ],
	"chainId":"0x1",
	"nonce":"0x2",
	"gas":"0x9c40",
	"gasPrice":"0x5"
}
```
