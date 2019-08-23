## 关于转账交易(brcTranscation)

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 转账方式1](#mulu1) 
#### [2. 转账方式2](#mulu2)
#### [3. 转账方式3](#mulu3)
   * [参数说明](#mulu4)
#### [4. 转账过程示例](#mulu5)
   * [4.1 转账前查询](#mulu5)
   * [4.2 测试转账1最小单位BRC](#mulu6)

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

#### 3. 转账方式3   [返回目录](#mulu)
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


<h6 id='mulu5'> </h6>

#### 4. 转账过程示例  [返回目录](#mulu)
* 4.1 转账前查询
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


<h6 id='mulu6'> </h6>

* 4.2 测试转账1最小单位BRC   [返回目录](#mulu)

   * 执行指令示例(3种方法指令相同)
   ```
   ../cmdWallet -j ./1_transfer_data.json -s 10.0.0.41:36100
   ```
   * cmdWallet 执行文件获取
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```

* 返回结果hash
```
{"id":1,"jsonrpc":"2.0","result":"0x3d55b1004e779b7533aaa6c06835538ff1ad9b0701f5531a322f9903acea1b08"}
```
> 表示转账成功

* 查询转账结果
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

> 地址：0xe523e7c59a0725afd08bc9751c89eed6f8e16dec的BRC数量为"BRC":"0x1f711def073e8fffff",减少1最小单位BRC,

> 地址：0x042610e447c94ff0824b7aa89fab123930edc805的BRC数量为"BRC":"0x1f711def073e900001",增加1最小单位BRC,

> 表明转账成功





















