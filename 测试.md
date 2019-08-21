## BearChain 和测试网络的连接

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
#### [1. 文件准备](#mulu1)
* [1.1 genesis.json文件说明](#mulu2)
   * [参数说明](#mulu3)
* [1.2 config.json文件说明](#mulu4)
   * [参数说明](#mulu5)
* [1.3 brcd执行文件说明](#mulu6)
#### [2. 启动指令](#mulu7)


<h6 id='mulu1'> </h6>

### 1. 文件准备
* 测试网络的连接需要genesis.json, config.json 和 执行文件brcd,如下说明


<h6 id='mulu2'> </h6>

#### 1.1 genesis.json文件说明   [返回目录](#mulu)
   * (1) genesis.json 创世文件,主要是链的一些配置,以下给出的创世文件为现在测试网的创世文件,需要保持创世文件一致才能组网
```json
{
  "sealEngine":"SHDpos",
  "params": {
    "accountStartNonce": "0x00",
    "networkID": "0x0",
    "chainID": "0x1",
    "maximumExtraDataSize": "0x20",
    "tieBreakingGas": false,
    "minGasLimit": "0x1388",
    "maxGasLimit": "7fffffffffffffffffffff",
    "minimumDifficulty":"0x14",
    "dposEpochInterval": 0,
    "dposVarlitorInterval":1000,
    "dposBlockInterval": 1000
  },
  "genesis":{
    "nonce": "0x0000000000000042",
    "difficulty": "0x200",
    "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "author": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "extraData": "0x11bbe8db4e347b4e8c937c1c8370e4b5ed33adb3db69cbdb7a38e1e50b1b82fa",
    "gasLimit": "0x7ffffffffffffffffffff",
    "sign":"0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  },
  "accounts":{
    "000000000067656e657369735661726c69746f72":{
        "genesisVarlitor": [
            "4d51ba213bad0f7ed97d336b2c00dc76576aac98",
            "8870f2e94d485ae78e70269a730b34c30132d88d",
            "19472617f1b685dd89b05d4c9eadb742da966a3c",
            "687ec522068acf768a6d3d831c39fadb674b39da",
            "49d233b6815dc0970458036cd1b1f9b0aaeb1e4f",
            "239d5368178b761b4b2f167a908e9797620fb934",
            "adac92008f03107e11cec579b66a26b2b0f31686",
            "a105a2971e22df8678c1977e29ccc2b176acec9d",
            "bd0f16716a14a758b71386aee788aca8f5bbb263",
            "c815dc68af24de193269fef5901eaaf23919ccf1",
            "643dddd85490ab2027485db726f789b26ea15966",
            "b24219bfb32cc17cf85f0ee5cbead3d7907cd77d",
            "136383aeeaf7b061843c788d3b37b65ebb53fa6d",
            "35e90dff4f118e2bb724b046ce041fb0e1ccdd1e",
            "455081db530d645f6a9c8baffd1580e965216e81",
            "b7e8d387ea4783afa73fdbce7feb78636d827fe2",
            "a3e14e35079fe44267bdd94babbb50dc2a4fe448",
            "adc2ec205e626826ac2b3ccabf2c7595b1a2b941",
            "29ba89c1e7993542eb759a060749bf3269526ecd",
            "cd77a1540e2e93278a89e0ded3b027d7dd6935ef",
            "0c40635a7e0e12958d8ebd0e4e8dca846f48e293"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": [
            "42daa2ba4f1e521b0e36fc486aa67ff335071c11",
            "5be003232b41ae83e23801ef3794b30e5c19e27e",
            "910ab9bd72f1fc270e7793402936dcbd7aff604d",
            "cb2cb2608f63b123d8bd2ffe223ecaeff78d6ead",
            "783a36b30543ab1d372bc2e75785ddfaf0c6100e",
            "8f6b2ea48cdc75c7a242e3a9f28b6bd012e28d12",
            "ba1dde2d2ab18d671ac5978329306c64f1c9b9ce",
            "b55156b074f43358366cd35e37399518fc6e24ed",
            "f69db1cc9033f8b9aeae7475291f0aa38512109b",
            "5766268cde20efbb2e6749d098472c7a933cdc9e",
            "566c40c134f26c79e7237cdeac9e0b90a9b38f48",
            "a7f38b517edc7ad5fb0ead944c033d3862b48eea",
            "abd147e73176b1759a9e004f66ee24e46fc964f9",
            "a32d4138fe723c7107c2da315fd18c7f3d1ea20b",
            "997d7d94b715c37d599d6312dd5257fb652cd444",
            "b512b990a81d7d86131135688280e9a2a242a067",
            "db8afb72a65304e06862498f8b49650743965972",
            "9fd975135af939121e9a9261821e4a4cbd2565a1",
            "84bcca74c4bc1cb66cc57550fe2ee9d98f8da8c1",
            "1fe79dc07f1fb4be5e5c3a1cffd1cf3108ac0e35",
            "c36ebae8002b7ceeade7e20a17fffb8e062fe236",
            "c7c2b38460c41a89b885ac8d1a9dc4f4d9fddf2f",
            "913af8f6e9f60b2bce219c4719d9cc3320b9d564",
            "325914895aeacf420dc7774c9f29e2430f3e0c79",
            "ee3d85bc5dfc24968d845bbc7106b38029f53495",
            "1195b47186cd5da8423a32d802bdfd0a430dd7ff",
            "81e69e5f8a084d68c502a6cbb80441d546c1ed14",
            "e7733d4288baf97848b05ff5be7016fa5ec24c57",
            "97223efabcd242c1e720f749f3148bd0f9274d1c",
            "42f5407a82359fb15125cff542c0ec2f4baacb1f"
        ]
    },
    "000000000000000000000042616572436861696e":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000"
        }
    },
    "e79fead329b69540142fabd881099c04424cc49f":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "db1874c67cf3628690c795f0553e0e2904b02ffd":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    },
    "c3eb4d16a99e0a04de3242729a759a45809d2628":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    }
}
}

```

<h6 id='mulu3'> </h6>

* genesis.json文件的参数说明  [返回目录](#mulu)
```
"sealEngine"           : 共识算法  
"accountStartNonce"    : 账户起始nonce值  
"networkID"            : 网络id  
"chainID"              : 链id  
"maximumExtraDataSize" : 附加数据的最大字节数 
"tieBreakingGas"       : 默认为false, 
"minGasLimit"          : 区块中交易最小消耗  
"maxGasLimit"          : 区块中交易最大消耗  
"minimumDifficulty"    : 区块最低难度
"dposEpochInterval"    ：出块周期持续事件 0:表示永久  
"dposVarlitorInterval" ：一个出块节点出块时间  
"dposBlockInterval"    ：出一个块最长时间  
"genesis"              ：表示里面为创世区块的信息  
"nonce"                ：随机数，对应创世区块 Nonce 字段  
"difficulty"           ：难度系数，对应创世区块 Difficulty 字段。搭建私有链时，需要根据情况选择合适的难度值，以便调整出块  
"mixHash"              ：一个哈希值，对应创世区块的MixDigest字段。和 nonce 值一起证明在区块上已经进行了足够的计算。  
"author"               ：一个地址，创世区块的生成者的地址  
"timestamp"            ：UTC时间戳，对应创世区块 Time字段  
"parentHash"           ：一个hash，创世区块父节点的hash  
"extraData"            ：额外数据，对应创世区块 Extra 字段  
"gasLimit"             ：燃料上限，对应创世区块 GasLimit 字段  
"sign"                 ：签名，创世区块为130位的0  
"accounts"             ：000000000067656e657369735661726c69746f72这个地址下的genesisVarlitor里存的是出块用的地址
                         0000000067656e6573697343616e646964617465这个地址下的genesisVarlitor里存的是备用出块用的地址
"currency"             : 需要配置的币种。（brc:链币， cookies：燃料币，fcookie：冻结的燃料币数量）
```
   * 备注
```
创世文件genesis.json的优先级最高,如:即使在代码中设置了chainID,仍然以genesis.json文件配置的chainID为准
```

<h6 id='mulu4'> </h6>

#### 1.2 config.json文件   [返回目录](#mulu)
   * 文件主要配置的是自己出块账户的私钥和要链接的节点ID  
```json
{
  "private_key":[
  ],
  "peer_host":[
        {
            "node_id":"25229b4f578bd8c78a5b6da8db10d432c2c8da012a63167bae6b16fdc0fa526e2c87ca39b0efb54dd15fe177e3cb1a0dc41021aa965105bab54d2743d67b0dd0",
            "host":"47.74.235.122:32002"
        },
        {
            "node_id":"503c5483c7f3d46aa8c533549e0e3c487f8ff99d5f5fe8671633f247748a14e0e26a95799ecf83d0fcfd5b23e32465e5dc385f4a4eec98643f4f9b448bcd7beb",
            "host":"47.88.224.2:32002"
        },
        {
            "node_id":"369663d51facf80a6412f6d8a98c86308d114a62f8b3b23b16dbad50830d0a3e3cadd3008e698f9dd2fee2f82b6c49f716c18cbce21864d3d48b48afdf45145e",
            "host":"47.75.202.54:32002"
        },
        {
            "node_id":"0b600670e6c67971d172d465629e1c4cb4deadd4752e96b6b7b280898411fbe7a9832b1edf50d6942c71ed25cf67310c5a9a7057595a122f8ccc57222bb0a6be",
            "host":"47.254.235.52:32002"
        },
        {
            "node_id":"52963ce0ffb095e883662f8916a0f5e2a18693093d2c9458244e832ca912a043c99bc51f4e24e3c28f325652675d6f87b8caa16d538a2fa043f4aaca6cb1aeea",
            "host":"47.89.185.62:32002"
        },
        {
            "node_id":"525c117a7bb20bd5cd173024a88bf2a0abbb117b6ba423a4455ff74f36a4a075c99b5db46b36c237ba1856a863a59aab322485f702cf9d9874ec3d9d04e3a405",
            "host":"47.90.211.41:32002"
        },
        {
            "node_id":"a3f7b3431985556ab06ee1c51537957480f714fc210958cbae207d89bda7d42461d36b2e55667f1b28479bcd812761aab42e194c29d87dedf7d9aabbd670e5dc",
            "host":"47.90.251.107:32002"
        }
  ]
}

```


<h6 id='mulu5'> </h6>

* config.json文件的参数说明   [返回目录](#mulu)
```
private_key : 自己出块地址的私钥
peer_host   : 链接的节点
			> node_id : 链接的节点id
			> host    : 服务器的ip和端口
```

<h6 id='mulu6'> </h6>

#### 1.3 brcd执行文件说明    [返回目录](#mulu)
* 请查看[BaerChain-编译指南](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97)得到我们需要的brcd执行文件


* 现在我们的执行文件brcd, 创世文件genesis.json, 配置文件config.json都准备就绪(建议放在同意目录下),那么现在开始链接测试网络吧

<h6 id='mulu7'> </h6>

#### 2. 启动指令   [返回目录](#mulu)
* ./brcd --config ./gensis.json --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36556 --http_port 8111 -n 10.0.5.40:8111/pushData -a 100c08f22b608c446f19c9f3654bb7b19c67f474 -m on

* 参数说明
```
--config      : 此字段表示读取创世文件, ./gensis.json 为创世文件的路径和创世文件
--accountJson : 此字段表示读取配置文件, ./config.json 为配置文件的路径和配置文件
-d            : 后面的路径为链信息的保存位置
--db-path     : 为链数据的保存位置
-v            : 为启动后的日志等级
--listen      : 为链数据传输的端口，如果搭建多节点连接的就是这个端口
--http_port   : 为rpc接口使用的端口，发送命令给节点就是通过这个端口
-n            : ip和端口
-a   	      : 是自己出块账户的地址
-m	      : 为是否启动出块
``` 















