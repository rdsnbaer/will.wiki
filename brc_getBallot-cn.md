### brc_getBallot : 查询地址指定区块高度的可投票数

* 请求
```
{"jsonrpc":"2.0","method":"brc_getBallot","params":["e79fead329b69540142fabd881099c04424cc49f", "1814"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBallot","params":["e79fead329b69540142fabd881099c04424cc49f", "1814"],"id":1}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 要查询的地址
         > 数组下表0: 区块高度
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x2"
}
```

* 参数说明
```
result : 当前地址拥有的可投票数
```