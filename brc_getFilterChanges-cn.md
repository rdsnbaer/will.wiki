### brc_getFilterChanges : 轮询指定的过滤器，并返回自上次轮询之后新生成的日志数组

* 请求
```
{"jsonrpc":"2.0","method":"brc_getFilterChanges","params":["0x1"],"id":1}
```

* 指令示例
```
curl  -X  POST  --data  '{"jsonrpc":"2.0","method":"brc_getFilterChanges","params":["0x1"],"id":1}'  http://10.0.5.40:8111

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
    "result": ["0xb8a87d47f9557470370be070763897f9f9fd5f318f219b6bd0be66ea539ac106"]
}
```