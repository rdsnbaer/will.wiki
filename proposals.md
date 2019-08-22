## 添加提案及对其进行投票说明

##### [返回主页目录](https://github.com/BaerChain/cpp-lsac/wiki)
##### [返回上级目录](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-%E5%90%88%E7%BA%A6)

<h6 id='mulu'> </h6>

### [目录]()
#### [1 存储结构](#mulu1)
#### [2 功能实现](#mulu2)

<h6 id='mulu1'> </h6>

#### 存储结构   [返回目录](#mulu)

*	提案结构
```
struct Proposals {
    address createPeople;	 创建人地址
    bytes   proposalName;	 提案名称
    uint    proposalId;	 	 提案ID
    uint    createTime;	 	 提案创建时间
    uint    agreeTicket;     	 提案赞成票数
    uint    opposeTicket;    	 提案反对票数
    bool    isPass;		 提案是否通过
}
```
* 提案总数、 有权限人数、 合约拥有者
```
uint public proposalId;         
uint public voterNum;
address public owner;          
```
* 映射关系
```
mapping (uint => Proposals) public proposalInfo;		   	提案id => 提案信息(外界可获取)
mapping (bytes => bool) isProposalExist;				提案是否存在
mapping (address => mapping(uint => bool)) isVote; 		   	某地址是否对某提案进行投票
mapping (address => bool) isVoteAuthority;				某地址是否有投票和提案权限
```   

<h6 id='mulu2'> </h6>

#### 功能实现   [返回目录](#mulu)
* (1)授权给某地址投票和提案权限
```
giveAuthorityToVote(address voter) 
```
* (2)取消某地址的投票和提案权限
```
cancelAuthorToVote(address cancelAddr)
```
* (3)添加新提案,返回提案id
```
addProposal(bytes newproposal)
```
* (4)通过提案id投票,true表示投赞成票，false表示投反对票
```
voteThoughId(uint id, bool isOk) 
```
* (5)获取某提案是否通过，赞成票大于反对票，且51个节点超过半数投赞成票(即赞成票大于等于26)
```
_isProposalPassed(uint id)
```
* (6)获取某提案的创建时间
```
getProposalCreateTime(uint id)
```
* (7)获取某地址是否有提案和投票权限
```
getAddrIsAuthority(address addr)
```

