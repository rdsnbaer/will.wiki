### brc_protocolVersion : 返回当前Baer链协议的版本

* 请求
```
{"jsonrpc":"2.0","method":"brc_protocolVersion","params":[],"id":17}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_protocolVersion","params":[],"id":17}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名，如：brc_blockNumber
params : 参数列表，默认为空
```

* 返回结果
```
{
    "id": 17,
    "jsonrpc": "2.0",
    "result": "0x3f"
}
```

* 参数说明
```
result : 当前Baer链协议的版本
```