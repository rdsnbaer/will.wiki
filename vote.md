## Vote Transaction

##### [Return the home directory](https://github.com/BaerChain/cpp-lsac/wiki)
##### [Return the parent directory](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%84%E7%B1%BB%E4%BA%A4%E6%98%93%E4%BA%A4%E6%98%93%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [Directory]()
#### [1. Request Json file describution](#mulu1)
#### [2. Voting transaction statement](#mulu2)
#### [3. Voting transaction process describution](#mulu3)
   * [3.1 buy tickets](#mulu4) 
   * [3.2 sell tickets](#mulu5)
   * [3.3 vote tickets](#mulu6)
   * [3.4 cancel vote tickets](#mulu7)
#### [4. Vote process query dshu](#mulu8)
   * [4.1 Query canditate set](#mulu8)
   * [4.2 Query the specific situlation of voting](#mulu9)
   * [4.3 Query the number of votes obtained by candidates](#mulu10)
   * [4.4 Query voting count](#mulu11)

   
<h6 id='mulu1'> </h6>

#### 1. Request Json file describution(vote_data.json)
```json
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x0",
		"data":[
		{
			"type":1,
			"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
			"m_to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
			"m_vote_type":5,
			"m_vote_numbers":"0xa"
		}
		],
		"chainId":"0x1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}
```
* [Viewable code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
* params describution
```
from     : Type string, vote transaction initiation address
to       : Type string, fixed address, cannot be changed
value    : Type stirng, default to "0x0"
data     : voting transaction data, array structure
           > type           : Type int, transaction indentification number, type fixed to 1, representing vote transactions
           > m_from         : Type string, vote transaction initiation address,  same as "from" address
           > m_to           : Type string, address to accept vote transaction
           > m_vote_type    : Type 为int,Note:
           		      (1)Optinol values(1:buy tickets  2:sell tickets  5：voting tickets  6：cancel voting tickets)
                              (2) The case type is 5, expressed as a designated address vote
                              (3) Note: Before voting operation, it is necessary(1:buy tickets) to ensure that you have tickets to vote
                              (4) Note: The address fo m_from and to should be the same when buying and seling tickets
           > m_vote_numbers : Type string, number of tickets
           		      Note: The number of tickets is transferred in hexadecimal system, that is , if you buy 10 tickets, you need to pass "0xa"
chainId  : 
nonce    : 类型为string,16进制,nonce值,每次执行后+1
gas      : 类型为string,16进制,为交易执行提供的 gas 整数
gasPrice : 类型为string,16进制,用于每一个支付 gas 的 gasPrice 整数  
```
* 备注：当to填其他地址，且data不为空时，默认to为调用的合约地址，且将from中转出value(value如果也有值)的值到to中，一般禁止此种操作

  
<h6 id='mulu2'> </h6>

#### 2. vote投票交易说明	[返回目录](#mulu)

* 各用户可以通过花费BRC去购买选票,但只有在候选人集合中的地址才能被投票

* 查询候选人集合
   * 指令
	  ```
	  curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}' http://10.0.6.122:33050
	  ```
   * 返回结果,如下,表明此时有6个候选人可以被投票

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
			"vote_num": "0x0"
			}]
		}
		  }
	  ```

<h6 id='mulu3'> </h6> 

#### 3. vote交易过程讲解	[返回目录](#mulu)

* 根据实际情况分别执行：(1：买票,  2:卖票,  5：投票 , 6：取消投票)

  * 指令

    ```
    ./cmdWallet -j ./vote_data.json -s 10.0.6.122:33050
    ```
   * cmdWallet 执行文件获取
   ```
   cd cpp-lsac/build : 进入目录
   cmake ..          : 执行指令
   make              : 执行指令   
   cd cpp-lsac/build/wallet/cmdWallet : 此目录下可找到刚才编译好的cmdWallet执行文件
   ```

<h6 id='mulu4'> </h6>

> ##### 3.1 买票
>   * 若执行1：买10票
>
>   * 可用brc_getBalance接口查询买票后自己拥有的票数,以下均为可以此接口
>   ```
>   curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","latest"]}' 10.0.6.122:33050
>```
>   * 查询结果
>```
>   {
>   	"id": 22,
>   	"jsonrpc": "2.0",
>   	"result": {
>   	    "Address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
>   	    "BRC": "0xa4d87b3d34e00",
>   	    "FBRC": "0x0",
>    	    "FBalance": "0x2710",
>   	    "balance": "0xa4d88ddd452c0",
>   	    "ballot": "0xa", 	(表示自己拥有的票数,此时为10票,如果无票,则为"0x0")
>     	    "cookieinsummury": "0x0",
>   	    "nonce": "0x2",
>   	    "poll": "0x0",("0x0"表示得票数为0票)
>   	    "vote": null
>   	}
>   }
>   ```
>  <h6 id='mulu5'> </h6> 
> 
> ##### 3.2 卖票	
>   * 若执行2: 卖出1票
>   
>   * 查询结果
>   ```
>   {
>   	"id": 22,
>   	"jsonrpc": "2.0",
>   	"result": {
>   	    "Address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
>	    "BRC": "0x997a1b0ac38df",
> 	    "FBRC": "0x0",
>	    "FBalance": "0x0",
> 	    "balance": "0xa4d88ddcdc3ec",
> 	    "ballot": "0x9",(表示自己拥有的票数,此时为9票,表明卖出了1票)
> 	    "cookieinsummury": "0x0",
> 	    "nonce": "0x3",
> 	    "poll": "0x0",("0x0"表示得票数为0票)
> 	    "vote": null
>	}
> 
> ```
>  <h6 id='mulu6'> </h6>
>
> ##### 3.3 投票	
>   * 5：投票3票
>   * 若执行5: 投票3票
>
>   * 本次测试中0x6e8c3d142894db1e06a026497f6b506c49069908为候选人地址,本次测试自己给自己投票
> 
>   * 查询结果
> 	```
> 	{
> 		"id": 22,
> 	 	"jsonrpc": "2.0",
> 		"result": {
> 		    "Address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
> 		    "BRC": "0x997a1b0ac38df",
> 	  	"FBRC": "0x0",
> 		    "FBalance": "0x0",
> 		    "balance": "0xa4d88ddcb885c",
> 		    "ballot": "0x6",(表示自己拥有的票数,此时为6票,表明投出3票)
> 		    "cookieinsummury": "0x0",
> 		    "nonce": "0x4",
> 		    "poll": "0x3",(得票数,此时为3票,表明被投票3票)	
> 		    "vote":[{
> 			"Address": "0x6e8c3d142894db1e06a026497f6b506c49069908", (投票地址)
> 			"vote_num": "0x3" (该地址投的票数)
>		    }]
> 		}
> 	}
> 	```
> 	
>  <h6 id='mulu7'> </h6>
>
> ##### 3.4 撤消投票	[返回目录](#mulu)
>   * 若执行6,取消1票
>   * 查询结果
> 	```
> 	{
> 		"id": 22,
> 	 	"jsonrpc": "2.0",
> 		"result": {
> 		    "Address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
> 		    "BRC": "0x997a1b0ac38df",
> 		    "FBRC": "0x0",
> 		    "FBalance": "0x0",
> 		    "balance": "0xa4d88ddc352a4",
> 		    "ballot": "0x7",(表示自己拥有的票数,此时为7票,表明撤回1票)
> 		    "cookieinsummury": "0x0",
> 		    "nonce": "0x8",
> 		    "poll": "0x2",(得票数,此时为2票,表明被投票2票)
>		    "vote": [{	  (记录哪些地址给自己投的票数)
> 			"Address": "0x6e8c3d142894db1e06a026497f6b506c49069908",(投票地址)
>			"vote_num": "0x2" (该地址投的票数)
> 		     }]
>		}
> 	}
> 	```
> 

<h6 id='mulu8'> </h6>

#### 4. vote过程查询说明	[返回目录](#mulu)

#### 4.1 查询候选人集合
* 指令
   * 通过上述操作后,再次查询候选人集合,查看变化
  ```
  curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}' http://10.0.6.122:33050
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
  
<h6 id='mulu9'> </h6>

#### 4.2 查询投票具体情况	[返回目录](#mulu)

* 指令
   * 查询某地址的投票具体情况
  ```
  curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getVoted","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}' http://10.0.6.122:33050
  ```

* 返回结果

  ```
  {
  	"id": 9,
  	"jsonrpc": "2.0",
  	"result": {
  		"total_voted_num": "0x3",
  		"vote": [{
  			"address": "0x6e8c3d142894db1e06a026497f6b506c49069908",
  			"voted_num": "0x2"
  		}, {
  			"address": "0xdb1874c67cf3628690c795f0553e0e2904b02ffd",
  			"voted_num": "0x1"
  		}]
  	}
  }
  ```

  * 说明 : 地址0x6e8c3d142894db1e06a026497f6b506c49069908给自己(0x6e8c3d142894db1e06a026497f6b506c49069908)投了2票, 给地址0xdb1874c67cf3628690c795f0553e0e2904b02ffd投了1票


<h6 id='mulu10'> </h6>

#### 4.3 查询候选人得票数	[返回目录](#mulu)

* 指令
   * 查询指定候选人得票数
  ```
  curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getObtainVote","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}' http://10.0.6.122:33050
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

  * 说明 : 地址0x6e8c3d142894db1e06a026497f6b506c49069908此时总得票数为2票


<h6 id='mulu11'> </h6>

#### 4.4 查询地址拥有的可投票数 [返回目录](#mulu)

* 指令
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBallot","params":["0x6e8c3d142894db1e06a026497f6b506c49069908", "latest"],"id":1}' http://10.0.6.122:33050
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x7" (表明该地址现在拥有7票)
}
```