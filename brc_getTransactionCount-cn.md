### brc_getTransactionCount : 返回指定地址发生的交易数量

* 请求
```
{"jsonrpc":"2.0","method":"brc_getTransactionCount","params":["e79fead329b69540142fabd881099c04424cc49f", "latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getTransactionCount","params":["e79fead329b69540142fabd881099c04424cc49f", "latest"],"id":1}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 要查询的地址
         > 数组下表1: 真实区块高度,默认latest,可选"earliest"或"pending"
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0x9"
}
```

* 参数说明
```
result : 指定地址发生的交易数量
```