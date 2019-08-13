# 更换见证人
   
##### 步骤 1.编译项目，在编译目录wallet/update_miner下，找到update_miner可执行程序。 查看帮助。
###### ./ updateMiner -h 
```
command line :
  -h [ --help ]            show help message.
  -f [ --from ] arg        Address to be modified
  -t [ --to ] arg          Modified address
  -n [ --blockNumber ] arg Modify the certifier's block height
  -k [ --privateKey ] arg  from address private key
  --write-file arg         if set write-file, result will update file.
  -t [ --txJson ] arg      Initiate a json file path to modify the verifier 
                           transaction
  --sign-tx arg            package miners sign to transaction data.
```
##### 参数说明
* --from                待更换的地址。
* --to                  更换后的地址。
* --blockNumber         生效的区块高度。
* --privateKey          私钥，用于数据签名。
* --write-file          结果需要写入的文件，默认为空，结果输出到控制台。
* --sign-tx             各个见证人签名完成后，生成交易。

##### 步骤 2.需要更换的见证人发起请求，生成部分数据。
###### ./ updateMiner --from 0x79c13ce532c5e9833b97a72579fcf4f3fb1336b3 --to 0x79c13ce532c5e9833b97a72579fcf4f3fb1336b3 --blockNumber 10 --privateKey DNwHZMx2QHLPfAwrzn5fhbzjagT1skUiKiAbFYiuCir9 --write-file ./change_miner.json
```$xslt
{
	"blockNumber" : 10,
	"from" : "e79fead329b69540142fabd881099c04424cc49f",
	"other-signs" : [],
	"self-sign" : "3c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901",
	"to" : "b9d612a2b5e92c9cd2d4f0216f639e429b0504c5"
}
```
##### 结果说明
* blockNumber           生效的区块高度。
* from                  需要更换的地址。
* other-signs           其他见证人签名数据。
* self-sign             自己签名数据。
* to                    更换后的地址

##### 步骤 3.把上面change_miner.json发送给其他见证人。其他见证人收到数据，确认发起人的签名是否正确，并签名。生成以下数据。
###### ./ updateMiner --txJson ./change_miner.json --privateKey keys --write-file ./change_miner.json
```$xslt
{
	"blockNumber" : 10,
	"from" : "e79fead329b69540142fabd881099c04424cc49f",
	"other-signs" : 
	[
		"9af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e3899401"
	],
	"self-sign" : "3c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901",
	"to" : "b9d612a2b5e92c9cd2d4f0216f639e429b0504c5"
}

```

##### 步骤 4.收集上面其他见证人的签名，整理如下。其中other-signs条数，至少需要14个。
```$xslt
{
	"blockNumber" : 10,
	"from" : "e79fead329b69540142fabd881099c04424cc49f",
	"other-signs" : 
	[
		"8a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001",
		"30e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501",
		"9af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e3899401"，
		......
	],
	"self-sign" : "3c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901",
	"to" : "b9d612a2b5e92c9cd2d4f0216f639e429b0504c5"
}

```

##### 步骤 5.整理数据,在change_miner.json 添加noce,gas, gasPrice字段：
```
{
	"blockNumber" : 10,
	"from" : "e79fead329b69540142fabd881099c04424cc49f",
	"other-signs" :
	[
		"8a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001",
		"30e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501",
		"9af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e3899401"
	],
	"self-sign" : "3c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901",
	"to" : "b9d612a2b5e92c9cd2d4f0216f639e429b0504c5",
	"nonce":"0x0",
	"gas":"0x5",
	"gasPrice":"0x13880"
}
```

##### 步骤 6.发起交易，生成交易数据。

###### ./ updateMiner --sign-tx ./change_miner.json --privateKey DNwHZMx2QHLPfAwrzn5fhbzjagT1skUiKiAbFYiuCir9
```$xslt
result: 
{
	"data" : "0xf90140b9013df9013a0794e79fead329b69540142fabd881099c04424cc49f94b9d612a2b5e92c9cd2d4f0216f639e429b0504c50ab8413c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901f8c9b8418a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001b84130e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501b8419af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e3899401",
	"from" : "0xe79fead329b69540142fabd881099c04424cc49f",
	"gas" : "0x5",
	"gasPrice" : "0x13880",
	"hash" : "0x0270c4f37ecca27c2f23fe4869ae0d829316fb10799da50173496b30a4dc0b64",
	"nonce" : "0x0",
	"r" : "0x01c40ba51acd80fe5b6d5ecd575a28c92620bce2d17424b8e32b4fd7d28aaacd",
	"s" : "0x434fe82d6b91c56ec5024fff388d8ae46065150d4349099ed4f3b455372e8517",
	"sighash" : "0x30f9bccfb8542357135c735b1b1060e57c57ebe7e7c90d57438e63d511d7b02b",
	"to" : "0x00000000000000000000000000000000766f7465",
	"v" : "0x0",
	"value" : "0x0"
}
rlp data : 0xf901a58083013880059400000000000000000000000000000000766f746580b90143f90140b9013df9013a0794e79fead329b69540142fabd881099c04424cc49f94b9d612a2b5e92c9cd2d4f0216f639e429b0504c50ab8413c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901f8c9b8418a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001b84130e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501b8419af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e389940123a001c40ba51acd80fe5b6d5ecd575a28c92620bce2d17424b8e32b4fd7d28aaacda0434fe82d6b91c56ec5024fff388d8ae46065150d4349099ed4f3b455372e8517
```
###### 结果说明
* result 为交易json格式。
* rlp data 为交易进行序列化过后的数据。


##### 步骤 7.发送序列化数据到节点。等待广播确认生效。
```$xslt
curl -d '{"jsonrpc":"2.0", "method":"brc_sendRawTransaction", "params":["0xf901a58083013880059400000000000000000000000000000000766f746580b90143f90140b9013df9013a0794e79fead329b69540142fabd881099c04424cc49f94b9d612a2b5e92c9cd2d4f0216f639e429b0504c50ab8413c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901f8c9b8418a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001b84130e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501b8419af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e389940123a001c40ba51acd80fe5b6d5ecd575a28c92620bce2d17424b8e32b4fd7d28aaacda0434fe82d6b91c56ec5024fff388d8ae46065150d4349099ed4f3b455372e8517"], "id":"1"}' http://127.0.0.1:8081
返回：
{
    "id": "1",
    "jsonrpc": "2.0",
    "result": "0x9d5c7f5f17b8f4b0d6d26c53058bfc405aae534dabdf3be3dfa576bd6ce768c2"
}
```









            
    