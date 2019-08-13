### brc_coinbase : 查询客户端的coinbase地址

* 请求
```
'{"jsonrpc":"2.0","method":"brc_coinbase","params":[],"id":17}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_coinbase","params":[],"id":17}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表，默认为空
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x880bb80005873e49e7a6bb126d3c74315688fd36"
}
```

* 参数说明
```
result :  20 bytes - 当前coinbase地址
```