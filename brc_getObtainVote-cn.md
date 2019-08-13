## 投票(vote)交易查询接口
### brc_getObtainVote : 查询指定候选人得票数

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getObtainVote","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getObtainVote","params":["0x6e8c3d142894db1e06a026497f6b506c49069908","latest"]}' http://10.0.6.122:33050
```

* 参数说明
```
method : 方法名
params : 参数列表,真实区块高度，默认"latest",可选字符串"earliest"、或"pending"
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

* 参数说明
```
addrsss     : 查询地址
obtain_vote : 该地址总得票数 
```