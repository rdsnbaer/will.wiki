
### brc_getGasPrice : 查询当前节点最低的gas price值,如果在该节点的交易单价低于这个值,交易将会失败

* 请求
```
{"jsonrpc":"2.0","method":"brc_getGasPrice","params":[],"id":17}
```
* 指令示例
```
 curl -d '{"jsonrpc":"2.0","method":"brc_getGasPrice","params":[],"id":17}' http://127.0.0.1:8111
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
    "result": {
        "minGasPrice": "0x5"
    }
}
```

* 参数说明
```
minGasPrice : 当前节点需求的gas最低价格
```
