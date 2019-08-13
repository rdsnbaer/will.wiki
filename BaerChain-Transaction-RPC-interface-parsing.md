## Submit a transfer transaction
#### request：
```
{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}
```
### Note: You must unlock the transfer account before all transactions.

#### Example
```
curl -d '{"jsonrpc":"2.0","id":12,"method":"brc_sendRawTransaction","params":["0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"]}' http://10.0.0.41:18545
```
####  Parameter specification
```
"method" : [required] method name, such as : brc_sendRawTransaction
"params" : [required] parameter list, such as:①
```
* ①Raw value of signature transaction,string type, as follows:
```
"0xf864028504a817c80082520894ffff19f5ada6a28821ce0ed74c605c8c086ceb3501801ba0ccb5aed4e0a76528634f5599142e413e1b4351883daa9f4002c1e059ae93462aa037f3bf1e22de40b8840bb29154e9255370e99f5fc7dbc6948b54612ccfff6060"
```
#### Returns example
```json
{
    "id": 12,
    "jsonrpc": "2.0",
    "result": "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3"
}
```
#### Returns a parameter description
```
"result" : "0x4070ca3994af5191aa5805376c1da89c7989e351c890cb7779b327cca160cba3" transaction hash
```

## Json description of the transaction being signed
### About vote
#### Request Json file (vote_data.json)
```json
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0x1388",
		"data":[
			{
				"type":1,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_to":"0x4eb60bfab454b5aaece4e8759e62ed36266fde39",
				"m_vote_type":5,
				"m_vote_numbers":"1"
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```
* [You can consult the code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
### Parameter specification
```
from     : poll account address (changed with m_vote_type)
to       : fixed address that cannot be changed
data     : poll transaction data, array structure
           > type           : fixed to 1 for voting
           > m_from         : voting account address
           > m_to           : the address of the account being voted on
           > m_vote_type    : (1) type of voting transaction: 
                                  (1: buy tickets  2: sell tickets 5: vote  6: cancel to vote)
                              (2) this example is of type 5. If 1, 2 and 6 are selected, the address m_from and m_to are the same address
                              (3) note : you need to buy tickets before voting => (1: buy tickets);
                                         the voting address needs to be a candidate before it can be voted on => (3: apply to be a candidate)
           > m_vote_numbers : The number of votes
value    : defaults to 0
chainId  : chain's id,  consistent with genesis chainId 
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the from address
```
> Note: when to fills in other addresses, and data is not empty, default to is the contract address of the call, and the value of value(if there is value) is transferred from to into to, generally such operation is prohibited

###  json files about transfer transactions
#### 1. request Json file (transfer1_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x1"
			}
		],
		"chainId":"1",
		"nonce":"0x0",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```

#### 2. request the Json file (transfer2_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"042610e447c94ff0824b7aa89fab123930edc805",
		"value":"0x8",
		"data":[],
		"chainId":"1",
		"nonce":"0x1",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```
#### 3. Request Json file (transfer3_data.json), batch transfer, this time contains two transfer data, data can not exceed 50 transfer data.
```
	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":2,
				"m_from":"e79fead329b69540142fabd881099c04424cc49f",
				"m_to":"042610e447c94ff0824b7aa89fab123930edc805",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x10000"
			},
			{
				"type":2,
				"m_from":"e79fead329b69540142fabd881099c04424cc49f",
				"m_to":"eee227766ba28fa6abc9ec8fea0c56188bbd54c5",
				"m_transcation_type":1,
				"m_transcation_numbers":"0x10000"
			}
		],
		"chainId":"1",
		"nonce":"0xf",
		"gas":"0x138080",
		"gasPrice":"0x5"
	}
```
```
Note : > When to fills in other addresses and data is not empty, the default to is the contract address to be invoked,
			and it is generally forbidden to transfer from value (value if it has value) to to value.
	   > If value has a value, data also has data in it. Transfer is based on data transfer
```

* [You can consult the code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)

#### Parameter specification
```
from     : transfer out account address
to       : fixed address that cannot be changed
value    : defaults to 0
data     : transfer transaction data, array structure. If it is transfer mode 2, the transfer will be empty
           > type                  : fixed at 2, indicating transfer transaction
           > m_from                : null by default
           > m_to                  : the address to which the transfer is made
           > m_transcation_type    : the default value is 1, representing transfer
           > m_transcation_numbers : the amount of transfer, the default is hexadecimal system
chainId  : chain's id, consistent with genesis chainId
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : the private key of the from address
```

* Note: For transfer operation, the accuracy is 8 bits, that is, if one BRC is needed, the value of m_transcation_numbers needs to be filled in: 100000000




### About the exchange
#### Pending transaction, request Json file (pending_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":3,
				"m_from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
				"m_type":1,
				"m_token_type":1,
				"m_buy_type":1,
				"m_num":"0x989680",
				"m_price":"0x989680"
			}
		],
		"chainId":"1",
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```
* [You can consult the code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)

#### Parameter specification 
```
from     : the address of pending order transaction 
to       : fixed address that cannot be changed
data     : Detailed data of pending orders
           > type         : fixed at 3, indicating pending order transaction
           > m_from       : the address of pending order transaction
           > m_type       : buy and sell type (1: sell, 2: buy)
                            note : when m_type is 1, m_price must be 0
           > m_token_type : currency type (1: cookie)
           > m_buy_type   : price type (0: market price, 1: limited price)
                            note : (1)when m_buy_type is 1,m_num and m_price cannot be 0
                                   (2)when m_buy_type is 0,m_num is not 0,m_pirce is 0
                                   (3)When placing orders at the market price(that is, when m_buy_type is 0), 
                                      there should be corresponding orders in the trading pool that can be stamped and succeed.
                                      Otherwise, the check cannot be passed and the order cannot be placed
           > m_num        : The number of purchases and sales (cookies) (the number is 8-digit precision, that is, 1 cookie is 100000000;The minimum value of incoming is 10000, which means 0.0001 Cookies; At this point, it is stipulated that the value of m_num must end with four zeros.)
           > m_price      : When m_buy_type is 1, the unit price for buying and selling each cookie (the unit price is 8-bit precision, that is, the unit price is 100000000;The minimum importable value is 10000, representing 0.0001 of the unit price;At this point, it is specified that the value of m_price must end with four zeros.)
                            When m_buy_type is 0, it is the total price of buying and selling cookies (the total price is the unit price multiplied by the quantity, when the transaction is initiated, it is 10000000000000000;At this point, it is specified that the value of m_price must end with eight zeros.)
chainId  : chain's id, consistent with genesis chainId
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : private key of pending single address
```
> Note: when to fills in other addresses, and data is not empty, default to is the contract address of the call, and the value of value(if there is value) is transferred from to into to, generally such operation is prohibited

#### Cancel the order, Request the Json file (cancel_data.json)
```json

	{
		"from":"e523e7c59a0725afd08bc9751c89eed6f8e16dec",
		"to":"0x00000000000000000000000000000000766f7465",
		"value":"0",
		"data":[
			{
				"type":4,
		                "m_hash":"0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238"
			}
		],
		"chainId":"1",
		"nonce":"0x00",
		"gas":"0x13880",
		"gasPrice":"0x5"
	}

```
* [You can consult the code for json assembly](https://github.com/BaerChain/cpp-lsac/blob/master/wallet/cmdWallet/main.cpp)
#### Parameter specification

```
from     : Address for cancellation of pending order transaction
to       : fixed address that cannot be changed
data     : order cancellation data
           > type   : the type is fixed to 4, indicating the cancellation transaction
           > m_hash : the hash value of the cancellation order, which is used to find the pending order and then cancellation the pending order
value    : defaults to 0
chainId  : chain's id, consistent with genesis chainId
nonce    : nonce value, +1 after each execution
gas      : gas integer for transaction execution
gasPrice : the gasPrice integer used for each gas payment
keys     : cancels the private key of the pending order address
```
> Note: when to fills in other addresses, and data is not empty, default to is the contract address of the call, and the value of value(if there is value) is transferred from to into to, generally such operation is prohibited

* Until now, the functions of batch transfer, batch hanging order and batch withdrawal order are being included in the evaluation, and these functions will be gradually implemented in the future development

## Voting transaction, transfer transaction, pending transaction and cancellation transaction execution instruction and query
### voting transaction
#### Example

> is implemented according to the actual situation: 

> (1) buy tickets; (2) sell tickets; (5) vote; (6) cancel the vote.

* instruction example:
```
./cmdWallet -j ./vote_data.json -s 10.0.6.122:33050
```

#### If execution 1: buy 10 tickets
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffce",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0xa",
		"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x0",
        "vote":null
    }
}
```
> "ballot":"0xa" means a ballot of 10. If there is no ticket buying operation, it is 0
#### If execution 2: sell 1 ticket
* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffd3",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "arrears":"0x0",
        "balance":"0x17fcfd266d36eb2e899b80",
        "ballot":"0x9",
		"cookieinsummury": "0x0",
        "nonce":"0x2",
        "poll":"0x0",
        "vote":null
    }
}
```
> "ballot":"0x9" signifies that a ballot is 9 and one ballot is sold


#### If execute 5: vote 5 votes
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["6e8c3d142894db1e06a026497f6b506c49069908","-1"]}' 10.0.6.122:33050
```
* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908",
        "BRC":"0x1dfc3c700884a60c3ffffd3",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb274e6940",
        "ballot":"0x4",
        "nonce":"0x3",
        "poll":"0x0",
        "vote":[{
            "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
            "vote_num":"0x5"
     }]
    }
}
```
> address: "Address":"0x6e8c3d142894db1e06a026497f6b506c49069908"  and votes for the 

> address: "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec" by 5 votes:"vote_num":"0x5"

* query 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec votes
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```

* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1dfc3c700884a60c4000000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0x0",
		"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x5","
         vote":null
    }
}
```
> you can see the address 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec has received five votes to vote: "poll" : "0x5"

#### If execute 6: cancel the vote by 1 vote
* query instruction
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["0xe523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.6.122:33050
```

* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1dfc3c700884a60c4000000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0x17fcfd266d36eb35c4cdc0",
        "ballot":"0x0",
		"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x4",
        "vote":null
    }
}
```
> the address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec votes to 4:"poll":"0x4",indicates that the voter has revoked 1 ballot
#### if executed 4: cancel the candidacy (0xe523e7c59a0725afd08bc9751c89eed6f8e16dec)
* query instructions
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getElector","params":["-1"]}' 10.0.6.122:33050
```
> available there is no address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec electors

### Transfer transaction
#### Example of transfe(the three methods have the same instruction)
* query before transfer
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["e523e7c59a0725afd08bc9751c89eed6f8e16dec","-1"]}' 10.0.0.41:36100
```
```
curl -d '{"jsonrpc":"2.0","id":9,"method":"brc_getBalance","params":["042610e447c94ff0824b7aa89fab123930edc805","-1"]}' 10.0.0.41:36100
```
* query results
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1f711def073e900000",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88ddd94000",
        "ballot":"0x0",
		"cookieinsummury": "0x0",
        "nonce":"0x0",
        "poll":"0x0",
        "vote":null
    }
}
```
```
{"id":9,"jsonrpc":"2.0","result":{"Address":"0x042610e447c94ff0824b7aa89fab123930edc805","BRC":"0x1f711def073e900000","FBRC":"0x0","FBalance":"0x0","arrears":"0x0","balance":"0xa4d88ddd94000","ballot":"0x0","nonce":"0x0","poll":"0x0","vote":null}}
```
> address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec BRC number for "the BRC" : "0x1f711def073e900000"

> address: 0x042610e447c94ff0824b7aa89fab123930edc805 BRC number for "the BRC" : "0x1f711def073e900000"

#### Test transfer 1BRC
* sample execution instructions (same as the three method instructions)
```
../cmdWallet -j ./1_transfer_data.json -s 10.0.0.41:36100
```
* query results
```
{"id":1,"jsonrpc":"2.0","result":"0x3d55b1004e779b7533aaa6c06835538ff1ad9b0701f5531a322f9903acea1b08"}
```
> means the transfer was successful

#### Query the transfer result
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0xe523e7c59a0725afd08bc9751c89eed6f8e16dec",
        "BRC":"0x1f711def073e8fffff",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "arrears":"0x0",
        "balance":"0xa4d88d6ffb5c0",
        "ballot":"0x0",
		"cookieinsummury": "0x0",
        "nonce":"0x1",
        "poll":"0x0",
        "vote":null
   }
}
```
```
{
    "id":9,
    "jsonrpc":"2.0",
    "result":{
        "Address":"0x042610e447c94ff0824b7aa89fab123930edc805",
        "BRC":"0x1f711def073e900001",
        "FBRC":"0x0",
        "FBalance":"0x0",
        "balance":"0xa4d88ddd94000",
        "ballot":"0x0",
		"cookieinsummury": "0x0",
        "nonce":"0x0",
        "poll":"0x0",
        "vote":null
     }
}
```
> Address: 0xe523e7c59a0725afd08bc9751c89eed6f8e16dec BRC number for "BRC" : "0x1f711def073e8fffff", reduce 1 BRC,

> Address: 0x042610e447c94ff0824b7aa89fab123930edc805 BRC number for "BRC" : "0x1f711def073e900001", increase 1 BRC,

> indicates successful transfer


### Instructions on the exchange

* please refer to the relevant instructions and instructions

[BaerChain coupling system RPC interface](https://github.com/BaerChain/cpp-lsac/wiki/BaerChain-coupling-system-RPC-interface)

### How to encapsulate and serialize the data of voting transaction, transfer transaction, pending transaction and cancel transaction
* refer to the code below
> wallet.cpp
```
bytes packed_operation_data(const std::vector<std::shared_ptr<operation>> &op) {
    if (!op.size()) {
        return bytes();
    }
    RLPStream rlp;
    std::vector<bytes> _v;
    for (auto &p : op) {
        // rlp.append(p->serialize());
        _v.push_back(p->serialize());
    }
    rlp.appendVector<bytes>(_v);
    return rlp.out();
}
```

> transcation_operation.h
```
namespace transationTool
{
#define SERIALIZE_MACRO(r, data, elem) data.append(elem);
#define OPERATION_SERIALIZE(MEMBERS)                             \
    virtual bytes serialize()  const                                  \
    {                                                            \
        RLPStream stream(BOOST_PP_SEQ_SIZE(MEMBERS));            \
        BOOST_PP_SEQ_FOR_EACH(SERIALIZE_MACRO, stream, MEMBERS); \
        return stream.out();                                     \
    }
#define UNSERIALIZE_MACRO(r, data, i, elem) \
    elem = data[i].convert<decltype(elem)>(RLP::LaissezFaire);
#define OPERATION_UNSERIALIZE(CALSS, MEMBERS)                    \
    CALSS(const bytes& Data)                                     \
    {                                                            \
        RLP rlp(Data);                                           \
        BOOST_PP_SEQ_FOR_EACH_I(UNSERIALIZE_MACRO, rlp, MEMBERS) \
    }

enum op_type : uint8_t
{
    null = 0,
    vote = 1,
    brcTranscation = 2,
    pendingOrder = 3,
    cancelPendingOrder = 4,
    deployContract =5,
    executeContract =6,
    changeMiner = 7,
    receivingincome = 8
};
struct operation
{
    virtual ~operation() {}
    static op_type get_type(const bytes& data)
    {
        try
        {
            RLP rlp(data);
            return (op_type)rlp[0].toInt<uint8_t>();
        }
        catch (const boost::exception& e)
        {
            // TODO throw exception or log message
            std::cout << "exception get type" << std::endl;
            return null;
        }
    }

    virtual bytes serialize() const{ return bytes(); }
};
struct vote_operation : public operation
{
    Address m_from;
    Address m_to;
    size_t m_vote_numbers = 0;
    uint8_t m_type = null;
    uint8_t m_vote_type = 0;
    vote_operation(
        op_type type, const Address& from, const Address& to, uint8_t vote_type, size_t vote_num)
      : m_type(type), m_from(from), m_to(to), m_vote_type(vote_type), m_vote_numbers(vote_num)
    {}
    /// unserialize from data
    /// \param Data
    OPERATION_UNSERIALIZE(vote_operation, (m_type)(m_from)(m_to)(m_vote_type)(m_vote_numbers))

    /// bytes serialize this struct
    /// \return  bytes
    OPERATION_SERIALIZE((m_type)(m_from)(m_to)(m_vote_type)(m_vote_numbers))

    virtual ~vote_operation() {}
};

struct transcation_operation : public operation
{
    uint8_t m_type = null;
    Address m_from;
    Address m_to;
    uint8_t m_Transcation_type = 0;
    u256 m_Transcation_numbers = 0;
    transcation_operation(op_type type, const Address& from, const Address& to,
        uint8_t transcation_type, u256 transcation_num)
      : m_type(type),
        m_from(from),
        m_to(to),
        m_Transcation_type(transcation_type),
        m_Transcation_numbers(transcation_num)
    {}
    /// unserialize from data
    /// \param Data
    OPERATION_UNSERIALIZE(
        transcation_operation, (m_type)(m_from)(m_to)(m_Transcation_type)(m_Transcation_numbers))

    /// bytes serialize this struct
    /// \return  bytes
    OPERATION_SERIALIZE((m_type)(m_from)(m_to)(m_Transcation_type)(m_Transcation_numbers))
};

struct pendingorder_opearaion : public operation
{
    uint8_t m_type = null;
    Address m_from;
    u256 m_Pendingorder_num = 0;
    u256 m_Pendingorder_price = 0;
    ex::order_type m_Pendingorder_type = ex::order_type::null_type;
    ex::order_token_type m_Pendingorder_Token_type = ex::order_token_type::BRC;
    ex::order_buy_type m_Pendingorder_buy_type = ex::order_buy_type::all_price;
    pendingorder_opearaion(){}
    pendingorder_opearaion(
        op_type type, const Address& from, ex::order_type pendingorder_type, ex::order_token_type _pendingorder_token_type,
        ex::order_buy_type _pendingorder_buy_type, u256 pendingorder_num, u256 pendingorder_price)
      : m_type(type),
        m_from(from),
        m_Pendingorder_type(pendingorder_type),
        m_Pendingorder_Token_type(_pendingorder_token_type),
        m_Pendingorder_buy_type(_pendingorder_buy_type),
        m_Pendingorder_num(pendingorder_num),
        m_Pendingorder_price(pendingorder_price)
    {}

//	OPERATION_UNSERIALIZE(pendingorder_opearaion, (m_type)(m_from)(m_Pendingorder_type)(m_Pendingorder_Token_type)(m_Pendingorder_buy_type)(m_Pendingorder_num)(m_Pendingorder_price))
    pendingorder_opearaion(const bytes& Data){
        RLP rlp(Data);
        m_type = rlp[0].convert<uint8_t>(RLP::LaissezFaire);
        m_from = rlp[1].convert<Address>(RLP::LaissezFaire);
        m_Pendingorder_type = (ex::order_type)rlp[2].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_Token_type = (ex::order_token_type)rlp[3].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_buy_type = (ex::order_buy_type)rlp[4].convert<uint8_t>(RLP::LaissezFaire);
        m_Pendingorder_num = rlp[5].convert<u256>(RLP::LaissezFaire);
        m_Pendingorder_price = rlp[6].convert<u256>(RLP::LaissezFaire);
    }


//	OPERATION_SERIALIZE((m_type)(m_from)(m_Pendingorder_type)(m_Pendingorder_Token_type)(m_Pendingorder_buy_type)(m_Pendingorder_num)(m_Pendingorder_price))
    virtual bytes serialize()  const{
        RLPStream stream(7);
        stream.append((uint8_t)m_type);
        stream.append(m_from);
        stream.append((uint8_t)m_Pendingorder_type);
        stream.append((uint8_t)m_Pendingorder_Token_type);
        stream.append((uint8_t)m_Pendingorder_buy_type);
        stream.append(m_Pendingorder_num);
        stream.append(m_Pendingorder_price);
        return stream.out();
    }
};

struct cancelPendingorder_operation : public operation
{
    h256 m_hash;
    uint8_t m_type = 4;
    uint8_t m_cancelType = 3;

    cancelPendingorder_operation(){}
    cancelPendingorder_operation(uint8_t type, uint8_t cancel_type,h256 _hash):m_type(type), m_cancelType(cancel_type), m_hash(_hash)
    {}

    OPERATION_UNSERIALIZE(cancelPendingorder_operation, (m_type)(m_cancelType)(m_hash))

    OPERATION_SERIALIZE((m_type)(m_cancelType)(m_hash))
};

struct receivingincome_operation : public operation
{
    uint8_t m_type;
    uint8_t m_receivingType;   //1.Receive block fee redemption  2.Receive a matching system fee
    Address m_from;
    receivingincome_operation(){}
    receivingincome_operation(op_type _type, uint8_t _receivingType, Address _from) : m_type(_type), m_receivingType(_receivingType),m_from(_from)
    {}

    OPERATION_UNSERIALIZE(receivingincome_operation, (m_type)(m_receivingType)(m_from))

    OPERATION_SERIALIZE((m_type)(m_receivingType)(m_from))

};

}

```