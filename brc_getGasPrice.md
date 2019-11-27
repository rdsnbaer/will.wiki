
### brc_getGasPrice : 查询当前节点最低gas price的值,如果在该节点的交易低于这个值,交易将会失败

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
    "result": "0xc"
}
```

* 参数说明
```
result : 最小单位的当前gas价格
```
