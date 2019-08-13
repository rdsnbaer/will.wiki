### brc_newBlockFilter : 在节点中创建一个过滤器，以便当新块生成时进行通知

* 请求
```
{"jsonrpc":"2.0","id":9,"method":"brc_newBlockFilter","params":[]}
```

* 指令示例
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_newBlockFilter","params":[]}' http://10.0.5.40:8111
```

* 参数:无

* 返回结果
```
{
    "id": 9,
    "jsonrpc": "2.0",
    "result": "0x1"
}
```
> 备注 : 要检查状态是否变化， 请调用brc_getFilterChanges。
* 参数说明
```

```