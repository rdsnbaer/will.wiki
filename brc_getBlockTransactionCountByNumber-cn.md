### brc_getBlockTransactionCountByNumber : 查询指定块内的交易数量

* 请求
```
{"jsonrpc":"2.0","method":"brc_getBlockTransactionCountByNumber","params":["latest"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getBlockTransactionCountByNumber","params":["latest"],"id":1}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,真实区块高度，默认"latest",可选字符串"earliest"、或"pending"
```

* 返回结果
```
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0xf"
}
```

* 参数说明
```
result :  指定块内的交易数量
```