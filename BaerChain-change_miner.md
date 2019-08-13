# change miner
   
##### step 1.build project，In the build directory wallet/update_miner, found update_miner Executable program.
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

##### step 2.The witness who needs to be replaced initiates a request to generate partial data.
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
##### Result description
* blockNumber           Effective block height.
* from                  Address to be replaced.
* other-signs           Other witness signature data.
* self-sign             Self-signed data.
* to                    Replaced address.

##### step 3.Send change_miner.json above to other witnesses. Other witnesses receive data confirming that the sponsor's signature is correct and signed. Generate the following data.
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

##### step 4.Collect the signatures of the other witnesses above and organize them as follows. The number of other-signs needs at least 14.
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

##### step 5.Organize the data and add the noce, gas, gasPrice fields to change_miner.json:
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

##### step 6.Initiate a transaction to generate transaction data.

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
###### Result description
* result For transaction json format.
* rlp data Serialized data for the transaction.


##### step 7.Send serialized data to the node. Wait for the broadcast confirmation to take effect.
```$xslt
curl -d '{"jsonrpc":"2.0", "method":"brc_sendRawTransaction", "params":["0xf901a58083013880059400000000000000000000000000000000766f746580b90143f90140b9013df9013a0794e79fead329b69540142fabd881099c04424cc49f94b9d612a2b5e92c9cd2d4f0216f639e429b0504c50ab8413c116c9f0ede93ee97bdb925fa09187d1e3a00e9e44a150b08cb4b2fee9808334050c10e058a03e5eb64bb023298d3d35255ff892744cfeb08059e211827ec5901f8c9b8418a716fdae78422fc96a6fbe7a064952cdab33af02d48fa7acfe6f08cdafb07d90bfb01394cb0da599227e0c18a96f7001480c3f7773b46b86bc8ba9c4ae71a1001b84130e996c0dd2dfe027781f0bd39fb42e0eca19354514a2e6bc0c86a5a283e74bc5f5f9b17171ad68d71c6850d0c86381eaf49a65880e5e128e2ebe423a276bec501b8419af187389f006c620b4238c7e3c857ab2ec6fb75eaf43e6289d01c06f2acea517d408a8f5ab4f4188c44bc0bdbbb8a175b5ce3cbda54e143bb29174504e389940123a001c40ba51acd80fe5b6d5ecd575a28c92620bce2d17424b8e32b4fd7d28aaacda0434fe82d6b91c56ec5024fff388d8ae46065150d4349099ed4f3b455372e8517"], "id":"1"}' http://127.0.0.1:8081
result：
{
    "id": "1",
    "jsonrpc": "2.0",
    "result": "0x9d5c7f5f17b8f4b0d6d26c53058bfc405aae534dabdf3be3dfa576bd6ce768c2"
}
```









            
    