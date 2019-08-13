## 投票(vote)交易查询接口
### brc_getElector : 查询候选人集合及其得票情况

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["latest"]}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，默认"latest",可选字符串"earliest"、或"pending"
```

* 返回结果
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": {
	"electors": [{
	"address": "0xe79fead329b69540142fabd881099c04424cc49f",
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

* 参数说明
```
address 　: 候选人地址
vote_num　: 候选人得票数
```