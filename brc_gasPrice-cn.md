### brc_gasPrice : 查询当前的gas价格

* 请求
```
{"jsonrpc":"2.0","method":"brc_gasPrice","params":[],"id":17}
```
* 指令示例
```
 curl -d '{"jsonrpc":"2.0","method":"brc_gasPrice","params":[],"id":17}' http://10.0.5.40:8111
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