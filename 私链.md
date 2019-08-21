## BaerChain私有网络的搭建及启动

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### 目录
   * [1 需求文件](#mulu1)
      * [1.1 genesis.json文件及参数说明](#mulu2)
      * [1.2 config.json文件及参数说明](#mulu3)
      * [1.3 brcd执行文件](#mulu4)
   * [2. 链启动指令](#mulu5)



<h6 id='mulu1'> </h6>

### 1. 需要的配置文件   
   * 需要文件 genesis.json, config.json 和执行文件brcd 

<h6 id='mulu2'> </h6>

#### 1.1 genesis.json文件   [返回目录](#mulu)
   * genesis.json 创世文件,主要是链的一些配置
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
            "100c08f22b608c446f19c9f3654bb7b19c67f474"
            ]
    },
    "0000000067656e6573697343616e646964617465":{
        "genesisVarlitor": [
            "b5a03d94e9ae7ee45c32f7d458b721cdce18f1e4"
        ]
    },
    "000000000000000000000042616572436861696e":{
        "currency":{
                "cookies": "0",
                "fcookie": "2900000000000000"
        }
    },
    "100c08f22b608c446f19c9f3654bb7b19c67f474":{
        "currency":{
                "cookies": "2900000000000000",
                "brc": "2900000000000000"
        }
    }
}
}
```


* genesis.json文件参数说明   [返回目录](#mulu)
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

<h6 id='mulu3'> </h6>

##### 1.2 config.json文件 [返回目录](#mulu)

* config.json  文件主要配置的是自己出块账户的私钥 

```json
{
  "private_key":[ 
  	"6ca3iZ46XGdq19qZhW8AmWb8BJUpgLabZ3xm2VW14dvK"
  ],
  "peer_host":[
  ]
}

```

* config.json文件的参数说明
```
private_key : 自己出块地址的私钥
peer_host   : 链接的节点,此时可以不用加内容
```

<h6 id='mulu4'> </h6>

#### 1.3 brcd执行文件的准备   config.json  文件主要配置的是自己出块账户的私钥 
* 请查看[BaerChain-编译指南](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97)得到我们需要的brcd执行文件

* 现在我们的执行文件brcd, 创世文件genesis.json, 配置文件config.json都准备就绪(建议放在同一目录下),现在开始搭建私链

<h6 id='mulu5'> </h6>

#### 3. 链启动指令  [返回目录](#mulu)
* ./brcd --private 1111111 --config ./gensis.json --accountJson ./config.json -d ./data --db-path ./db -v 2 --listen 36556 --http_port 8111 -a 100c08f22b608c446f19c9f3654bb7b19c67f474 -m on

* 参数说明
```
--private     : 此字段表示启动私链,后面的数据就需要启动者自己写了,为了方便我们在这里简单的写了1111111
--config      : 此字段表示读取创世文件, ./gensis.json 为创世文件的路径和创世文件
--accountJson : 此字段表示读取配置文件, ./config.json 为配置文件的路径和配置文件
-d            : 后面的路径为链信息的保存位置
--db-path     : 为链数据的保存位置
-v            : 为启动后的日志等级
--listen      : 为链数据传输的端口，如果搭建多节点连接的就是这个端口
--http_port   : 为rpc接口使用的端口，发送命令给节点就是通过这个端口
-a   	      : 是自己出块账户的地址
-m	      : 为是否启动出块
``` 
   * 此时可以看见链已经启动起来了,可通过ifconfig命令查看自己的服务器ip,如10.0.5.54,加上http_port端口8111,则可通过10.0.5.54:8111请求或者发送数据
   * 此时如果时本地主机也可用127.0.0.1:8111


