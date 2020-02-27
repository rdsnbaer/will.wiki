# RDSN(Redundancy Distributed Storage Network)

## 项目文档

[RDSN DOC](doc/README.md)

## 环境准备

### 1.1 安装运行 IPFS

```
# Install ipfs
https://docs.ipfs.io/introduction/install/

# Run daemon
ipfs daemon
```
### 1.2 安装运行 IPFS(Linux)
```
https://github.com/ipfs/go-ipfs/releases   linux版本
下载完成后对该文件解压，此时会生成解压包go-ipfs，进入该文件执行./install.sh
执行ipfs init对ipfs进行初始化，然后运行ipfs id 会打印出已有的id，publickey等信息，说明执行成功
```

### 【替换中】安装运行 mongodb[Replaced with go-filechain]
```
# Install
brew tap mongodb/brew
brew install mongodb-community@4.0

# Run db
mongod --config /usr/local/etc/mongod.conf
# brew services start mongodb-community@4.0
```
初始化数据库
```
db.valid_bucket.createIndex( { "bucket": 1, "owner": 1 }, { unique: true } )
```

### 安装运行 go-filechain

https://code.zmatrix.cn/zhangyl/go-filechain/blob/dev/README.md

###  构建项目
```sh
# 设置 goproxy 代理（不能科学上网的情况下）
export GOPROXY=https://goproxy.io
make
```

### 运行项目
```
./rdsn server
```