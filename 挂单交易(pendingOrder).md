## PendingOrder Transaction(pendingOrder)
##### [Return to the home page directory](https://github.com/BaerChain/cpp-lsac/wiki)
##### [Return to the parent directory](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [Directory]()
#### [1. Request json file description](#mulu1)
#### [2. Description of pendingOrder process](#mulu2)
   * [2.1 Confirmed balance](#mulu3)
   * [2.2 Market price buy cookie](#mulu4)
   * [2.3 Fixed price buy cookie](#mulu5)
   * [2.4 Fixed price sell cookie](#mulu6)
   * [2.5 Market price sell cookie](#mulu7)


<h6 id='mulu1'> </h6>

### 1. Request json file description   [Return directory](#mulu)
* pendingOrder.json file description
```json
{
	"from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	    {
		"type":3,
		"m_from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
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
* [Viewable code for JSON assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
*  parameter description
   * Note: Note: When to fills in other addresses and data is not empty, the default to is the contract address to be invoked, and the value of value (value if it has value) transferred from the to to is generally prohibited. 
```
from     : Type string, pending order initiation address
to       : Type string, fixed address, cannot be changed
value    : Type string, default to "0x0
data     : Type string, hanging list details
           > type         : Type int, fixed to 3, represents pending orde
           > m_from       : Type string, pending order initiation address, same as from
           > m_type       : Type int (1 : sell，2 : buy)                           
           > m_token_type : Type int, currency(1 : cookie)
           > m_buy_type   : Type int, peice(0 : allPrice, 1 : onlyPrice) 
                            注 : (1)When m_buy_type is 1，m_num和m_price cannot be 0
                                 (2)When m_type is 2 and m_buy_type is 0，then m_num is 0 and m_pirce cannot be 0
				 (3)When m_type is 1 and m_buy_type is 0，then m_num cannot be 0 and m_pirce is 0
                                 (4)When m_buy_typeis 0, int the trading pool, it is necessary to have the corresponding sheet which can make is succeed, Otherwise, the checking can not pass and the order can not be succeed
           > m_num        : 类型为string,16进制,买、卖的数量(cookie) (数量为8位精度，即1颗Cookie为100000000;可传入最小值为10000,表示0.0001颗Cookie;此时规定m_num的值转换为10进制时必须以4个0结尾)
           > m_price      : 类型为string,16进制,当m_buy_type为1时，为买、卖每个cookie的单价（单价为8位精度，即单价1为100000000;可传入最小值为10000,表示单价的0.0001;此时规定m_price的值转换为10进制时必须以4个0结尾）
                            当m_buy_type为0时，为买、卖cookie的总价（总价为8位精度，发起交易时为100000000为1个cookie, 可传入的最小值为10000,表示0.0001个cookie;
							此时规定此时规定m_price的值转换为10进制时必须以4个0结尾,注意当挂单地址没有cookie时,挂的单买的cookie成交后不足以支付gas费用,则挂单不成功）

chainId  : 类型为string,16进制,链ID, 必须和链创世chainId相同
nonce    : 类型为string,16进制,nonce值,每次执行后+1
gas      : 类型为string,16进制,为交易执行提供的 gas 整数
gasPrice : 类型为string,16进制,用于每一个支付 gas 的 gasPrice 整数
```

<h6 id='mulu2'> </h6>   
   
### 2. 挂单交易(pendingOrder)过程说明   [返回目录](#mulu)

<h6 id='mulu3'> </h6>

#### 2.1 确认余额    [返回目录](#mulu)

* 说明: 查询地址余额,确认余额是否能够进行挂单交易
    * 地址d0e89b32875f5a1d68ecbfb3995263adc3439bea以市价买cookie
	
* 指令
	```
	curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["d0e89b32875f5a1d68ecbfb3995263adc3439bea","latest"]}'  10.0.5.40:8111
	```
* 返回结果
	```
	{
		"id": 9,
		"jsonrpc": "2.0",
		"result": {
			"Address": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
			"BRC": "0x2e90edd000",(转为10进制为200000000000,因为为8为精度,所以有2000个BRC)
			"FBRC": "0x0",
			"FBalance": "0x0",
			"balance": "0x0", (可以看见cookie为0)
			"ballot": "0x0",
			"cookieinsummury": "0x0",
			"nonce": "0x0",
			"poll": "0x0",
			"vote": null
		}
	}
	```
* 备注: 当前没有cookie的时候,可以用 市价买cookie 的方式挂单买cookie,挂单撮合成功后会自动扣出消耗的gas


<h6 id='mulu4'> </h6> 

#### 2.2 市价买cookie  [返回目录](#mulu)
   * 执行指令示例(4种方式指令相同)
   ```
   ../cmdWallet -j ./pendingOrder.json -s 10.0.0.41:36100
   ```
   * cmdWallet 执行文件获取
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```

   * 地址d0e89b32875f5a1d68ecbfb3995263adc3439bea以市价买cookie
```
{
	"from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0",
	"data":[
	    {
		"type":3,
		"m_from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"m_type":2,           (2表示买)
		"m_token_type":1,     (1表示cookie)
		"m_buy_type":0,       (0表示市价)
  		"m_num":"0x0",        (此时默认为0)
		"m_price":"0x5f5e100" (此时m_price表示用于买cookie的BRC总数,转为10进制为100000000,
                                        因8位精度,可得当前用1个BRC市价去买cookie)
	     }
	 ],
	"chainId":"0x1",
	"nonce":"0x2",
	"gas":"0x9c40",
	"gasPrice":"0x5"
}
```
* 查询当前地址余额情况得
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
	"Address": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
	"BRC": "0x2e8af7ef00",  (转为10进制为199900000000,因为为8为精度,所以为1999个BRC,因为上面用了1个BRC去买cookie)
	"FBRC": "0x0",
	"FBalance": "0x0",
	"balance": "0x5f29450", (表示cookie的数量,转为10进制为99783760,因为为8为精度,所以扣除gas费用后,
                                 此时得到0.9978376个cookie,当然由于市价的不同,得到的cookie数量会不同,
                                 具体以实际为准,本次用于测试,以帮助大家了解)
	"ballot": "0x0",
 	"cookieinsummury": "0x0",
	"nonce": "0x1",
	"poll": "0x0",
	"vote": null
     }
}
```
* 此时,我们有足够的BRC和cookie了,那么再测试限价买cookie

<h6 id='mulu5'> </h6> 

#### 2.3 限价买cookie  [返回目录](#mulu)
   * 地址d0e89b32875f5a1d68ecbfb3995263adc3439bea以限价买cookie
```
{
    "from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
    "to":"0x00000000000000000000000000000000766f7465",
    "value":"0x0",
    "data":[
	{
		"type":3,
		"m_from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"m_type":2,           (2表示买)
		"m_token_type":1,     (1表示cookie)
		"m_buy_type":1,       (1表示限价)
		"m_num":"0x5f5e100",  (转换为10进制得100000000,8位精度为1,即表示买1个cookie)
		"m_price":"0x5f5e100" (转换为10进制得100000000,8位精度为1,此时表示买cookie的单价是1个BRC)
                                    > (1)可知此时是限价用BRC去买cookie,买cookie的个数是1个,单价是1个BRC,那么数量乘以单价
                                         即1 * 1 = 1,说明此时我想花费1个BRC去买1个cookie
                                    > (2)如果我想买100个cookie单价仍然是1个BRC,那么数量乘以单价,
                                         即100 * 1 = 100,说明此时我想花费100个BRC去买100个cookie
                                    > (3)如果卖盘有对应的单,则会撮合交易成功,我得到我想要的cookie,别人得到需要的BRC,
                                         当然,具体以实际需求为主,本测试便于于帮助大家理解  
 	}
	],
    "chainId":"0x1",
    "nonce":"0x2",
    "gas":"0x13880",
    "gasPrice":"0x5"
}
```
* 查询余额(brc_getBalance)
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"BRC": "0x2e85020e00", (转换为10进制为199800000000,因8位精度,可知现在有1998个BRC)
		"FBRC": "0x0",
		"FBalance": "0x0",
		"balance": "0xbe52490",(转换为10进制为199566480,因8位精度,可知现在有1.99566480个cookie,
                                        表明刚才限价买了1个cookie)
		"ballot": "0x0",
		"cookieinsummury": "0x0",
		"nonce": "0x2",
		"poll": "0x0",
		"vote": null
	}
}
```

<h6 id='mulu6'> </h6> 

#### 2.4 限价卖cookie    [返回目录](#mulu)
   * 地址d0e89b32875f5a1d68ecbfb3995263adc3439bea以限价卖cookie
```
{
	"from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0x0",
	"data":[
	    {
		"type":3,
		"m_from":"d0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"m_type":1,           (1表示卖)
		"m_token_type":1,     (1表示cookie)
		"m_buy_type":1,       (1表示限价)
		"m_num":"0x5f5e100",  (转换为10进制得100000000,8位精度为1,此时表示卖掉1个cookie)
		"m_price":"0x5f5e100" (转换为10进制得100000000,8位精度为1,此时表示卖掉1个cookie的单价为1个BRC)
	    }
	],
	"chainId":"0x1",
	"nonce":"0x2",
	"gas":"0x13880",
	"gasPrice":"0x5"
}
```
* 查询余额得
```
{
	"id": 9,
	"jsonrpc": "2.0",
	"result": {
		"Address": "0xd0e89b32875f5a1d68ecbfb3995263adc3439bea",
		"BRC": "0x2e85020e00", (转换为10进制为199800000000,因8位精度,可知现在有1998个BRC)
		"FBRC": "0x0",
		"FBalance": "0x5f5e100",(转换为10进制得100000000,8位精度为1,FBalance表示此时冻结了1个cookie,因为刚才测试
                                         挂单限价去卖了1个cookie,但并没有被交易,还在卖盘上,所以这个cookie被冻结直到交易成功
                                         或者自己撤单)
		"balance": "0x5ecb620",(转换为10进制得99399200,8位精度为0.993992个cookie,因为刚才有1个cookie拿去卖了,由上述可知)
		"ballot": "0x0",
 		"cookieinsummury": "0x0",
		"nonce": "0x3",
		"poll": "0x0",
		"vote": null
	}
}
```

<h6 id='mulu7'> </h6> 

#### 2.5 市价卖cookie    [返回目录](#mulu)
   * 以市价卖cookie时,如果此时买盘没有对应的买单,则挂单不成功
```
{
	"from":"cccc7a30bf688c060524dfd759fe2627ed3387bc",
	"to":"0x00000000000000000000000000000000766f7465",
	"value":"0",
	"data":[
		{
			"type":3,
			"m_from":"cccc7a30bf688c060524dfd759fe2627ed3387bc",
			"m_type":1,          (1表示卖)
			"m_token_type":1,    (1表示cookie)
			"m_buy_type":0,      (0表示市价)
			"m_num":"0x5f5e100", (转换为10进制得100000000,8位精度为1,此时表示卖掉1个cookie)
			"m_price":"0"
		}
	],
	"chainId":"0x1",
	"nonce":"0x2",
	"gas":"0x9c40",
	"gasPrice":"0x5"
}
```
> 备注: 如果此时以市价卖cookie时,如果此时买盘没有对应的买单,则会显示校检不过,没有对应的单,如下:
```
{
	"error": {
		"code": 0,
		"data": null,
		"message": "verifyPendingorder failed :There is no order for the corresponding order pool!"
	},
	"id": 1,
	"jsonrpc": "2.0"
}
```

#### 更多撮合挂单交易(pendingOrder)查询接口请查看[BaerChain撮合系统RPC接口](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain%E6%92%AE%E5%90%88%E7%B3%BB%E7%BB%9FRPC%E6%8E%A5%E5%8F%A3)





