## 关于转账交易(brcTranscation)

<h6 id='mulu'> </h6>

### 目录
   * [1. 转账方式1](#mulu1) 
   * [2. 转账方式2](#mulu2)
   * [3. 转账方式3](#mulu3)
      * [参数说明](#mulu4)

<h6 id='mulu1'> </h6>

#### 1. 转账方式1   
   * 请求Json文件(transfer1_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x0",
		"data":[
		    {
			"type":2,
			"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
			"m_transcation_type":1,
			"m_transcation_numbers":"0x5f5e100"
		    }
		],
		"chainId":"0x1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	   }

```

<h6 id='mulu2'> </h6>

#### 2. 转账方式2    [返回目录](#mulu)
   * 请求Json文件(transfer2_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"042610e447c94ff0824b7aa89fab123930edc805",
		"value":"0x5f5e100",
		"data":[],
		"chainId":"0x1",
		"nonce":"0x1",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}


```

<h6 id='mulu3'> </h6>

#### 转账方式3   [返回目录](#mulu)
   * 请求Json文件(transfer3_data.json),批量转账,本次为包含2个转账数据,data中最多不能超过50个转账数据
```
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x0",
		"data":[
		    {
			"type":2,
			"m_from":"cccc7a30bf688c060524dfd759fe2627ed3387bc",
			"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
			"m_transcation_type":1,
			"m_transcation_numbers":"0x5f5e100"
		    },
		    {
			"type":2,
			"m_from":"cccc7a30bf688c060524dfd759fe2627ed3387bc",
			"m_to":"eee227766ba28fa6abc9ec8fea0c56188bbd54c5",
			"m_transcation_type":1,
			"m_transcation_numbers":"0x5f5e100"
		    }
		],
		"chainId":"0x1",
		"nonce":"0x2",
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

<h6 id='mulu4'> </h6>

* params参数说明    [返回目录](#mulu)
```
from     : 类型为string,brcTranscation交易发起地址
to       : 类型为string,固定地址，不能更改
value    : 类型为string,16进制,当为转账方式1和3时为"0x0",为方式2转账时,为转账的BRC数量
data     : 转账交易数据，数组结构,如果为转账方式2,则传空
           > type                  : 类型为int,交易识别号,固定为2，表示brcTranscation转账交易
           > m_from                : 类型为string,发起转账的地址，跟交易发起者地址相同
           > m_to                  : 类型为string,接受转账的地址
           > m_transcation_type    : 类型为int, 固定为1
           > m_transcation_numbers : 类型为string,16进制,转账的数量,默认为16进制
chainId  : 类型为string,16进制,链ID, 必须和链创世chainId相同
nonce    : 类型为string,16进制,nonce值,每次执行后+1
gas      : 类型为string,16进制,为交易执行提供的 gas 整数
gasPrice : 类型为string,16进制,用于每一个支付 gas 的 gasPrice 整数
```

* 说明 : 对于转账操作,精度为8位精度,即如果需要转1个BRC,则为100000000,转为16进制为:0x5f5e100,即m_transcation_numbers的值需要填:"0x5f5e100"


