### brc_getUncleByBlockHashAndIndex : 查询具有指定哈希的块具有指定索引位置的叔伯

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_getUncleByBlockHashAndIndex","params":["0x0dbd3d6e360de85eee761e0acbef878d28dfdc33f4c2a7b443bb75304b65ee95","0x0"]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getUncleByBlockHashAndIndex","params":["0x0dbd3d6e360de85eee761e0acbef878d28dfdc33f4c2a7b443bb75304b65ee95","0x0"]}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,数组结构
         > 数组下表0: 32字节 - 块哈希
         > 数组下表1: 叔伯索引位置
```

* 返回结果,请参考[brc_getBlockByHash](https://github.com/BaerChain/cpp-lsac/wiki/brc_getBlockByHash-cn)

* 注意：叔伯块中不包含交易