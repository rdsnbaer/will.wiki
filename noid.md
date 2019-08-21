## BaerChain地址+nodeID生成流程

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain--baer%E9%93%BE%E7%9A%84%E7%BC%96%E8%AF%91%E5%90%AF%E5%8A%A8%E9%93%BE%E6%8E%A5%E7%9B%B8%E5%85%B3%E8%AF%A6%E7%BB%86%E6%8C%87%E5%8D%97)

<h6 id='mulu'> </h6>

### [目录]()
* [1. nodeID生成流程](#mulu1)
* [2. 生成地址流程](#mulu2)
* [3. 指定nodeID流程](#mulu3)


<h6 id='mulu1'> </h6>

### 1. nodeID生成流程   [返回目录](#mulu)

* 编译brcd
* 配置genesis.json创世文件
* 执行程序
```
  ./brcd --config ./gensis.json -d ./data --db-path ./db
```

* 等待程序执行，会有日志输出，具体如下：
```
Node ID: enode://fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41@0.0.0.0:0 listenPort:30041
```
* 其中  
> fa9ac6d54f551fe390b457cf123f97fcaa179d78265f035af8e73dcdbd6f1860f78b52b87281411e4cdaba140591a5b11956faf7d2cf7341528069374f8a4e41 为NodeID

<h6 id='mulu2'> </h6>

### 2. 生成地址流程   [返回目录](#mulu)
* 编译目录下执行
```
 make cmdWallet
```
* 运行
```
 ./wallet/cmdWallet/cmdWallet -g 1
```
* 程序会随机生成私钥和地址
```
private-key: wDnHJb3kRV7YnUojQ6sjYnfbe93vK1YVCHHPV71GAcA
address    : a49c22485d140e7c725a9d40ce801d19dbb88784
public-key : cd4846e7f5ab2d29e85e033f89cb7000a49bd223ca9fd5df5ef7c162740a7cb1336006807d5e2b8d1c6760922e7399e8ffd3261a16f4c33dd81a41a31822600f
```

* 以上流程生成地址与私钥方法仅供参考，可以自己另行生成，请务必保证私钥不外泄

* [另行生成私钥方法](https://baike.baidu.com/item/%E6%A4%AD%E5%9C%86%E5%8A%A0%E5%AF%86%E7%AE%97%E6%B3%95/10305582?fr=aladdin)

<h6 id='mulu3'> </h6>

### 3. 指定nodeID流程   [返回目录](#mulu)
* 在生成地址流程中得到新的私钥和对应公钥
```
private-key: CbnNDpHaahsG6MTGVu4vud5paNsQF58jHGqoxP2f8gEy
public-key : 764af6627ec80bcf136cc7ee60167623f980ddbaa92e484345d88443b58319c1d1f6861e190eb048cdb575eabd1520e8328f69c758dcf1c076b67f540f0ccd24
```
* 在启动程序添加以下命令
```
 --node-key 4tAUjwA4guRhYArjiJ9JVf7QTmNLjinc3UfChccJF6tC
```

   * 该命令指定了程序nodeID为public-key。如果不写node-key命令则：程序会使用上次启动的nodeID，如果上次没有nodeID那么会随机生成nodeID。