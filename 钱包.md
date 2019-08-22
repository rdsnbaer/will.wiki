## 在线钱包

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 在线钱包编译启动](#mulu1)
* [1.1 编译项目](#mulu1)
* [1.2 启动在线钱包](#mulu2)
#### [2 签名交易(sign_transaction)](#mulu3)
   * [2.1 请求sign_transaction 数据](#mulu3)
   * [2.2 指令示例](#mulu4)
   * [2.3 请求参数说明](#mulu5)
   * [2.4 接口响应](#mulu6)
   * [2.5 响应说明](#mulu7)
#### [3. 签名交易(sign_transaction_send)](#mulu8)
   * [3.1 请求sign_transaction_send 数据](#mulu8)
   * [3.2 指令示例](#mulu9)
   * [3.3 请求参数说明](#mulu10)
   * [3.4 接口响应](#mulu11)
   * [3.5 返回参数说明](#mulu12)
#### [4. 申请生成地址和私钥(new_address)](#mulu13)
   * [4.1 指令示例](#mulu14)
   * [4.2 返回结果](#mulu15)

<h6 id='mulu1'> </h6>

#### 1. 在线钱包编译启动 [返回目录](#mulu)
* 1.1 编译项目
   * 在编译目录wall/http_wallet下，找到找到httpWallet可执行程序，查看帮助。
```
./httpWallet -h
```
   * 参数说明
```
command line :
  -h [ --help ]         show help message.
  -p [ --port ] arg     http listen port.
  -s [ --send ] arg     get the http ip and port, use this option will auto to send rawTransation to http host...
```
> --port              在线钱包http监听端口。默认值为8088。
> --send            [可选]钱包在签名交易后，将交易发送到改地址的链。如果没有该参数者不会将参数签名交易发出

------------

<h6 id='mulu2'> </h6>

#### 1.2 启动在线钱包   [返回目录](#mulu)
```
./httpWallet -p 8081 -s http://39.104.206.147:8127
```
 启动完成后程序等待http请求

------------

<h6 id='mulu3'> </h6>

#### 2 使用在线钱包sign_transaction   [返回目录](#mulu)
* 本指令只签名不上链
##### 2.1 请求sign_transaction数据   
* 请求
   * 交易签名 返回交易hash 和 交易签名数据，如果有错误这返回响应错误提示
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"method": "sign_transaction",
	"params": {
	    "param": {
		"source": [{
		  "from": "cccc7a30bf688c060524dfd759fe2627ed3387bc",
		  "to": "0x00000000000000000000000000000000766f7465",
		  "value": "0x0",
		  "data": [{
			"type": 2,
			"m_from": "cccc7a30bf688c060524dfd759fe2627ed3387bc",
			"m_to": "d0e89b32875f5a1d68ecbfb3995263adc3439bea",
			"m_transcation_type": 1,
			"m_transcation_numbers": "0x5f5e100"
		  }],
		  "chainId": "0x1",
		  "nonce": "0x18",
		  "gas": "0x138080",
		  "gasPrice": "0x5"
	  }],
	  "keys": ["AupMRj8bvnTwL5No6aE2LKR8hEa2KUZqGwrYMJAXSYuc"]
	  }
    }
}
```

<h6 id='mulu4'> </h6>

##### 2.2 指令示例   [返回目录](#mulu)
```
curl -d '{"jsonrpc":"2.0","id":1,"method":"sign_transaction","params":{ "param":{"source":[{"from":"cccc7a30bf688c060524dfd759fe2627ed3387bc","to":"0x00000000000000000000000000000000766f7465","value":"0x0","data":[{"type":2,"m_from":"cccc7a30bf688c060524dfd759fe2627ed3387bc","m_to":"d0e89b32875f5a1d68ecbfb3995263adc3439bea","m_transcation_type":1,"m_transcation_numbers":"0x5f5e100"}],"chainId":"0x1","nonce":"0x18","gas":"0x138080","gasPrice":"0x5"}],"keys":["AupMRj8bvnTwL5No6aE2LKR8hEa2KUZqGwrYMJAXSYuc"]}}}' http://10.0.5.40:8081
```  
备注: 注意需要在最外围的{}花括号加上'', 请查看指令的具体使用

<h6 id='mulu5'> </h6>

##### 2.3 请求参数说明 [返回目录](#mulu)

请求为jsonrpc标准格式，其中：
* method            接口名 sign_transaction
* params            交易 json数据，此处使用的是: [转账交易(brcTranscation)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93(brcTranscation))可查看详细数据说明,
					如果要执行其他交易可用其他: [投票交易(vote)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93(vote)),[挂单交易(pendingOrder)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93(pendingOrder))


<h6 id='mulu6'> </h6>

##### 2.4 接口响应   [返回目录](#mulu)
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
    "hash": "0x581d17a13b5662846947e2bfcaa080cd1cb3a595df287f5db4b44920c76b04bf",
	"isSend": false,
	"rlp": "0xf8941805831380809400000000000000000000000000000000766f746580b4f3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca0026a043725f6ba923e56e3651e4ed1ee53b7f2b7a32a653b3b6a749567a48a7df0f5da03c9041274bb23f636b9f8502825e9ea277f037afec3948ce269c4b1316263417"
  }
}
```
<h6 id='mulu7'> </h6>

##### 2.5 响应说明  [返回目录](#mulu)
> 响应结果为标准jsonrpc格式。接口调用结果在字段"result"中
* (1). 接口调用成功
    * hash    :   交易hash
    * rlp     :   交易rlp数据
    * isSend  :   是否发送至链,默认返回false,本接口实现数据签名,但不上链

* (2). 接口调用失败
    * 接口方法名错误
```
{
    "error": {
        "code": -32601,
        "message": "METHOD_NOT_FOUND: The method being requested is not available on this server"
    },
    "id": 1,
    "jsonrpc": "2.0"
}
```
   * (3). 接口参数错误
```
{
    "error": {
        "code": -32602,
        "message": "INVALID_PARAMS: Invalid method parameters (invalid name and/or type) recognised"
    },
    "id": 1,
    "jsonrpc": "2.0"
}
```
* (4) 交易json数据错误
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "error": "the data_json is error"
    }
}
```

<h6 id='mulu8'> </h6>

#### 3. 签名交易并发送(sign_transaction_send) [返回目录](#mulu)
* 本指令即签名又上链
* 3.1 请求sign_transaction_send数据
```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "sign_transaction_send",
  "params": {
   "param": {
	 "source": [{
	   "from": "cccc7a30bf688c060524dfd759fe2627ed3387bc",
	   "to": "0x00000000000000000000000000000000766f7465",
	   "value": "0",
	   "data": [{
		 "type": 2,
		 "m_from": "cccc7a30bf688c060524dfd759fe2627ed3387bc",
		 "m_to": "d0e89b32875f5a1d68ecbfb3995263adc3439bea",
		 "m_transcation_type": 1,
		 "m_transcation_numbers": "0x5f5e100"
		}],
	  "chainId": "0x1",
	  "nonce": "0x0",
	  "gas": "0x138080",
	  "gasPrice": "0x5"
	}],
	"keys": ["AupMRj8bvnTwL5No6aE2LKR8hEa2KUZqGwrYMJAXSYuc"]
   }
  }
}
```

<h6 id='mulu9'> </h6>

* 3.2 指令示例  [返回目录](#mulu)
```
curl -d '{"jsonrpc":"2.0","id":1,"method":"sign_transaction_send","params":{ "param":{"source":[{"from":"cccc7a30bf688c060524dfd759fe2627ed3387bc","to":"0x00000000000000000000000000000000766f7465","value":"0","data":[{"type":2,"m_from":"cccc7a30bf688c060524dfd759fe2627ed3387bc","m_to":"d0e89b32875f5a1d68ecbfb3995263adc3439bea","m_transcation_type":1,"m_transcation_numbers":"0x5f5e100"}],"chainId":"0x1","nonce":"0x0","gas":"0x138080","gasPrice":"0x5"}],"keys":["AupMRj8bvnTwL5No6aE2LKR8hEa2KUZqGwrYMJAXSYuc"]}}}' http://10.0.5.40:8081
```
备注: 注意需要在最外围的{}花括号加上'', 请查看指令的具体使用

<h6 id='mulu10'> </h6>

* 3.3请求参数说明  [返回目录](#mulu)
   * 请求为jsonrpc标准格式，其中：
   * method            接口名 sign_transaction_send
   * params            交易 json数据，本次使用: [转账交易(brcTranscation)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E8%BD%AC%E8%B4%A6%E4%BA%A4%E6%98%93(brcTranscation))可查看详细数据说明,如果要执行其他交易可用其他: [投票交易(vote)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8A%95%E7%A5%A8%E4%BA%A4%E6%98%93(vote)),[挂单交易(pendingOrder)](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E6%8C%82%E5%8D%95%E4%BA%A4%E6%98%93(pendingOrder))

<h6 id='mulu11'> </h6>

* 3.4 接口响应  [返回目录](#mulu)
```
{
  "id": 1,
  "jsonrpc": "2.0",
  "result": {
	"hash": "0x1bf48beac1498752d0b90466e6c237887c7f4caa20a91714b935ae174806f8d1",
	"rlp": "0xf8968005831380809400000000000000000000000000000000766f7465820100b4f3b2f10294cccc7a30bf688c060524dfd759fe2627ed3387bc94d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca0025a077abdfc6f0b4730fc1b5833dae5ed145732c9b45b96116960629463145c33feea01415dcff697067ca59bbd0ce65b29266d8da027bcb1829d627d17e816da66cbe",
	"sendRet": {
	"id": 1,
	"jsonrpc": "2.0",
	"result": "0x1bf48beac1498752d0b90466e6c237887c7f4caa20a91714b935ae174806f8d1"
	}
  }
}
```
<h6 id='mulu12'> </h6>

* 3.5 返回参数说明   [返回目录](#mulu)
* (1). 接口调用成功
   * hash    :   交易hsah
   * rlp     :   交易rlp数据
   * sendRet :   交易成功的返回值(交易hash)

* (2). 接口调用失败   
   * 接口方法名错误     :        与sign_transaction接口失败相同
   * 接口参数错误       :            与sign_transaction接口失败相同
   * 交易json 数据错误  :       与sign_transaction接口失败相同
   * 签名成功且发送成功但交易失败(交易nonce错误), 具体错误原因如下返回的"error"字段

        ```
        {
            "id": 1,
            "jsonrpc": "2.0",
            "result": {
                "hash": "0xc65590930708d5d74678cce71a658dabe8b4253512b17ed977797e76299e22a8",
                "rlp": "0xf8960405831380809400000000000000000000000000000000766f7465820100b4f3b2f10294000000000000000000000000000000000000000094d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca0025a01d2c3bd9f4e6b51fa1d48427905e84d18740d9b85a0ccc9245c0ac3d14a53723a010c59dbed79a648781dc09c5dc020d1525abed5682bb880e841291f506952de5",
                "sendRet": {
                    "error": {
                        "code": 0,
                        "data": null,
                        "message": "Invalid transaction nonce.the sender Nonce error"
                    },
                    "id": 1,
                    "jsonrpc": "2.0"
                }
            }
        }
        ```

* (3) httpWallet 启动参数 --send参数错误，无法将交易发送至链
   ```
   {
       "id": 1,
       "jsonrpc": "2.0",
       "result": {
           "error": "send field check the send_url",
           "hash": "0xc65590930708d5d74678cce71a658dabe8b4253512b17ed977797e76299e22a8",
           "rlp": "0xf8960405831380809400000000000000000000000000000000766f7465820100b4f3b2f10294000000000000000000000000000000000000000094d0e89b32875f5a1d68ecbfb3995263adc3439bea01843b9aca0025a01d2c3bd9f4e6b51fa1d48427905e84d18740d9b85a0ccc9245c0ac3d14a53723a010c59dbed79a648781dc09c5dc020d1525abed5682bb880e841291f506952de5"
       }
   }
   ```

<h6 id='mulu13'> </h6>
   
#### 4. 申请生成地址和私钥(new_address) [返回目录](#mulu)
* 请求
```
{"jsonrpc":"2.0","method":"new_address","params":["2"],"id":1}
```

<h6 id='mulu14'> </h6>

* 4.1 指令示例 [返回目录](#mulu)
```
curl -d '{"jsonrpc":"2.0","method":"new_address","params":["2"],"id":1}' http://10.0.5.40:8111
```
* 参数说明
```
method : 方法名
params : 类型string,表示生成地址的数量,本例为2个,具请看返回结果
```

<h6 id='mulu15'> </h6>

* 4.2 返回结果  [返回目录](#mulu)
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
	"result": [{
	    "address": "6d9b912d847d146ab00eed2d8e23b1846d2567d4",
	    "pri-key-base58": "4nQVPAddSi67pNGWJwEo4gbuegn7m8ySXEfBVix8exEk",
	    "pri-key-bigInt": "3834c1b5a0f75c83ac5a4350af437df828da7d4c3e8a36bd3b69b6292fdcbeb1",
	    "pub-key": "206a7c04c5d5b06481e758fc559556e990944a6bc09690b95cf740c75f8797b684819aa084d09dd5758f0a75628abb773f2b95355a4ab557725289d49375c43f"
	},
	{
	    "address": "8a9f0ccae769f1b83858cd04d4ae8b0a988a32c0",
	    "pri-key-base58": "5idSd8sCeP2nqF4TkTiLSpkSSbQAc95zJeo6V8iopPCF",
	    "pri-key-bigInt": "4618c40693bd1fb8bedfa66f63bc094cc70aff0db0880174cd8e8690d6726f3c",
	    "pub-key": "c59504eacb630cad69bda4eac556d4625368205f9886416a023b5145fb4e583fbe49b46fb136ad331111e10062f637613ea935f96c8dbb42181ee267b4ddfba8"
         }
     ]}
}
```
* 参数说明
```
address        : 生成的地址
pri-key-base58 : base58编码的私钥
pri-key-bigInt : bigInt编码的私钥
pub-key        : 公钥
```   

