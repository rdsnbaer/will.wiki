### brc_getUncleCountByBlockHash : 使用哈希指定块查询该块的叔伯数量

* 请求
```
{"jsonrpc":"2.0","method":"brc_getUncleCountByBlockHash","params":["0xff532cc5b85e45505c8e85ea29ef58265725a2aebba786bf44424b47a93c24ba"],"id":1}
```
* 指令示例
```
curl -d '{"jsonrpc":"2.0","method":"brc_getUncleCountByBlockHash","params":["0xff532cc5b85e45505c8e85ea29ef58265725a2aebba786bf44424b47a93c24ba"],"id":1}' http://10.0.5.40:8111
```

* 参数说明
```
method : 方法名
params : 参数列表,32字节，块哈希
```
* 返回结果
```
{
　　"id": 1,
　　"jsonrpc": "2.0",
　　"result": "0x0"
}
```

* 参数说明
```
result : 返回指定块的叔伯数量
```