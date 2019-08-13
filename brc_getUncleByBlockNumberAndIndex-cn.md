### brc_getUncleByBlockNumberAndIndex : 查询有指定编号的块内具有指定索引序号的叔伯

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getUncleByBlockNumberAndIndex","params":["2442","0x0"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getUncleByBlockNumberAndIndex","params":["latest","0x0"]}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 真实区块高度，字符串"earliest"、"latest" 或"pending",默认latest
         > 数组下表1: 叔伯在块内的索引序号
```
* 返回结果,请参考[brc_getBlockByHash](https://github.com/BaerChain/cpp-lsac/wiki/brc_getBlockByHash-cn)
* 注意：叔伯块内不包含交易。