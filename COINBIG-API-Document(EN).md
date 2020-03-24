# **1. Description**

Please develop or carefully select third-party API trading tools. The account and assets are lost due to the user's own leakage of public/private keys. The platform does not assume any responsibility.

It is recommended to set the request header User-Agent value, otherwise it is possible to return 403, as follows:

**User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36**

The POST request of the API has an IP restriction: you can log in to the official website to view the login IP in the personal center.



# **2. Signature generation rule**

How to sign request parameters

First, the string to be signed is sorted according to the parameter name (first compare the first letter of all parameter names, in the order of abcd, if you encounter the same initial, then look at the second letter, and so on).

Such as：Sign the following parameters

**string[] parameters={"apikey=080FBD7EECA02B605111C503BD0DDF94",**

**"symbol=btc_cny","type=buy","price=680","amount=1.0"};**

Generate a string to be signed 

<!--apikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6-->

add the private key parameter to the string to be signed to generate the final signature string.。

Such 

> <!--asapikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6&secret_key=secretKey-->

Finally, the 32-bit MD5 algorithm is used to perform the signature operation on the final string to be signed, thereby obtaining the signature result string (the string is assigned to the parameter sign), and the letters in the MD5 calculation result are all uppercase.

Attention：The timestamp public key (is apikey) and the signature (is sign) are POST request parameters.

**Sign：The parameters submitted by the user must participate in the signature except for the sign.**

The private key field name to use when constructing the signature：secret_key

Unified API call site：[https://www.coinbig.com](https://www.coinbig.com/)

If you are not sure if the signature is generated correctly, you can use the tool to verify

 

# **3. Access restriction rule**

The access interface first checks the user's public key, followed by the login status. If the access is not logged in and there is no public key, the IP limit is used.

The access frequency exceeds the limit frequency of the interface. For example, if the order is placed 3 seconds/time, and the order interface is accessed twice or more within 3 seconds, the user is prohibited from accessing the order interface within 1 minute.

 

# **4. Status code description**

| **Status code** | **Description**                                              |
| --------------- | ------------------------------------------------------------ |
| 0               | Success: return normal request data                          |
| -1              | Parameter error, word spelling, or null value                |
| -2              | Operation failed: For example, the wallet balance is insufficient when placing an order. |
| -3              | No permissions: for example, a signature error               |
| -5              | System issues: such as maintaining, stopping transactions    |
| -6              | No result                                                    |
| -7              | Signature timeout                                            |
| -8              | Error in participating in the signature parameter            |
| -9              | Request IP and API IP does not match, illegal request        |

# **5. Search user fees**

Request path

/api/publics/vip/order_fee

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                      |
| ------------------ | ------------------ | ------------ | ------------------------------------ |
| apikey             | String             | yes          | Public key                           |
| time               | Long               | yes          | Timestamp                            |
| symbol             | String             | yes          | Currency pair name btc_usdt: bitcoin |
| sign               | String             | yes          | Signature                            |
| order_id           | Long               | yes          | Signature                            |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "leftfees": "0",actual charge
>
> ​        "fees": "0.001",actual charge
>
> ​        "type": "BTC",
>
> ​        "order_id": 11530874014285,
>
> ​        "status": 4 Status:1 Unfilled,2Partial filled,3Filled,4Cancel5:Partial Cancel6:Failed
>
>  
>
> ​    }
>
> }

# **6. Get user withdrawal/recharge history**

Request path

/api/publics/vip/account_records

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                                              |
| ------------------ | ------------------ | ------------ | ------------------------------------------------------------ |
| apikey             | String             | yes          | Public key                                                   |
| sign               | String             | yes          | Signature                                                    |
| time               | Long               | yes          | Timestamp                                                    |
| shortName          | String             | yes          | Currency name usdt: bitcoin                                  |
| recordType         | Integer            | yes          | Query type 0 all, 1 recharge, 2 withdrawal                   |
| status             | Integer            | yes          | Status 1: Waiting for withdrawal 2. Locking, processing 3. Cash withdrawal successful 4. User revocation |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": [
>
> ​        {
>
> ​            "time":123456789 
>
> ​            "Token symbol"
>
> ​            "recharge Address"
>
> ​            "withdraw Address"
>
> ​            "amount"
>
> ​            "status" 1:Waiting for withdrawal2. Lockup, processing 3.Withdraw Successfully  4.Cancel 0 Ignore status
>
> ​            "type" 0 All,1 Depositing,2 Withdrawal
>
> ​            "fid"ID
>
> ​        }
>
> ​    ]
>
> }

# **7. Get transaction information (60)**

Request path

/api/publics/vip/trades

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                                          |
| ------------------ | ------------------ | ------------ | -------------------------------------------------------- |
| symbol             | String             | yes          | Currency pairs name btc_usdt                             |
| since              | Long               | No           | The number of records in the query, up to 60, default 60 |

Return result

date:

price: 

amount: 

type: buy/sell

Remarks: Take up to 60 records after sorting according to the order refresh time.

# **8. Get user orders in bulk**

Request path

/api/publics/vip/orders_info

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                                              |
| ------------------ | ------------------ | ------------ | ------------------------------------------------------------ |
| apikey             | String             | yes          | Public key                                                   |
| symbol             | String             | yes          | btc_usdt                                                     |
| time               | Long               | yes          | Timestamp                                                    |
| size               | String             | yes          | The number of records to be queried, up to 50, the default is 50 |
| sign               | String             | yes          | Signature                                                    |
| type               | String             | yes          | Query multiple states Each state Type is separated by a comma in English, for example: type=1,2,3 |

Remarks：Query Type 1 is not filled, 2 is partially filled, 3 is completely sold, 4 users are revoked, 5 is partially withdrawn, and 6 transactions are cancelled.

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "result": true,
>
> ​        "orders": [
>
> ​           {
>
> ​                "price": 1,Limit Order：Price / Market order：usd amount
>
> ​                "count": 0.3385,Quantity
>
> ​                "avg_price": 0,Trading volume
>
> ​                "isLimit": 0,yes否yes Limit order，0Limit order，1Market order
>
> ​                "entrustType": 0,type:0buy,1Sell
>
> ​                "create_date": 1529929020000,Date
>
> ​                "order_id": 11531376191668,ID
>
> ​                "status": 1,1,status:1：Unfilled,2：Partial filled,3：Filled,4：Cancel、5：Partial Cancel、6：Failed
>
> ​                "leftCount": 0.3385 1Unfilled amount
>
> ​            }
>
> ​        ]
>
> ​    }
>
> }

# **9. Get K** **line data**

Request path

/api/publics/vip/kline

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                                              |
| ------------------ | ------------------ | ------------ | ------------------------------------------------------------ |
| symbol             | String             | yes          | Currency name btc:Bitcoin                                    |
| size               | int                | No           | Specify the number of data to get, non-Required, default is 0 to get all |
| since              | Long               | No           | Timestamp, return the data after the Timestamp (for example, 1417536000000) Non-Required, default all acquired |
| type               | String             | yes          | 1min : 3min : 1day : 3day: 1week : 1hour : 2hour             |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": [
>
> ​        {
>
> ​            "date": 1530757200000,Timestamp
>
> ​            "high": 7000
>
> ​            "vol": 0(Last 24 hours)
>
> ​            "close_price": 7000
>
> ​            "low": 7000
>
> ​            "last":100
>
> ​            "open_price": 7000
>
> ​        }
>
> ​    ]
>
> }

# **10. Get user assets (currency)**

Request path

/api/publics/vip/userinfoBySymbol

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**   |
| ------------------ | ------------------ | ------------ | ----------------- |
| apikey             | String             | yes          | Public key        |
| time               | Long               | yes          | Timestamp         |
| shortName          | String             | yes          | Currency name BTC |
| sign               | String             | yes          | Signature         |

Return result

 

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        total:
>
> ​        free:
>
> ​        freezed:
>
> ​    }
>
> }

# **11. Get user asset information**

Request path

/api/publics/vip/userinfo

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description** |
| ------------------ | ------------------ | ------------ | --------------- |
| apikey             | String             | yes          | Public key      |
| time               | Long               | yes          | Timestamp       |
| sign               | String             | yes          | Signature       |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "result": true,
>
> ​        "info": {
>
> ​            "free": {Current balance
>
> ​                "BTC": 999999922.2,
>
> ​                "READ": 999999923.2,
>
> ​                "BOPO": 999999923.2,
>
> ​                "CDC": 999999923.2,
>
> ​                "AIDOC": 999999923.2,
>
> ​                "ETH": 999999923.2,
>
> ​                "USDT": 999999923.2,
>
> ​                "MGD": 999999923.2,
>
> ​                "HT": 999999923.2,
>
> ​                "ELF": 999999923.2,
>
> ​                "HAND": 999999923.2,
>
> ​                "CB": 999999923.2
>
> ​            },
>
> ​            "asset": {
>
> ​                "total": 11999999078.400002(current balance+blocked balances)unit USDT
>
> ​            },
>
> ​            "freezed": {Frozen balance
>
> ​                "BTC": 1,
>
> ​                "READ": 0,
>
> ​                "BOPO": 0,
>
> ​                "CDC": 0,
>
> ​                "AIDOC": 0,
>
> ​                "ETH": 0,
>
> ​                "USDT": 0,
>
> ​                "MGD": 0,
>
> ​                "HT": 0,
>
> ​                "ELF": 0,
>
> ​                "HAND": 0,
>
> ​                "CB": 0
>
> ​            }
>
> ​        }
>
> ​    }
>
> }

# **12. User order details**

Request path

/api/publics/vip/order_info

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description** |
| ------------------ | ------------------ | ------------ | --------------- |
| apikey             | String             | yes          | Public key      |
| time               | Long               | yes          | Timestamp       |
| order_id           | String             | yes          | Order number    |
| sign               | String             | yes          | Signature       |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "result": true,
>
> ​        "orderinfo": {
>
> ​            "price": 100
>
> ​            "count": 1
>
> ​            "avg_price": 0
>
> ​            "isLimit": 0,yes否yes Limit order，0Limit order，1Market order
>
> ​            "entrustType": 1,Type:0buy,1 Sell
>
> ​            "create_date": 1530879291000,
>
> ​            "order_id": 61530879291376,
>
> ​            "status": 1,Status:1：Unfilled,2：Partial filled,3：Filled,4：Cancel、5：Partial Cancel、6：Failed
>
> ​            "leftCount": 1Unfilled amount
>
> ​        }
>
> ​    }
>
> }

# **13. Cancel order**

Request path

/api/publics/vip/cancel_order

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description** |
| ------------------ | ------------------ | ------------ | --------------- |
| apikey             | String             | yes          | Public key      |
| time               | Long               | yes          | Timestamp       |
| order_id           | String             | yes          | Order number    |
| sign               | String             | yes          | Signature       |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": "Order number【61530879291376】Cancel Successful"
>
> }

# **14. Get all the currency pairs**

Request path

/api/publics/vip/symbols

Request method

GET

API rate limit 1 time / 1 second

Request parameter

No

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": [
>
> ​        "MGD_USDT",
>
> ​        "BOPO_USDT",
>
> ​        "ETH_USDT",
>
> ​        "READ_USDT",
>
> ​        "HT_USDT",
>
> ​        "BTC_USDT",
>
> ​        "CB_USDT",
>
> ​        "ELF_USDT"
>
> ​    ]
>
> }

# **15. Get quotes**

Request path

/api/publics/vip/ticker

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**  |
| ------------------ | ------------------ | ------------ | ---------------- |
| symbol             | String             | yes          | btc_usdt:Bitcoin |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "date": 1530877581036,The server time when returning data
>
> ​        "ticker": {
>
> ​            "high": 0,
>
> ​            "vol": 1.2,(Last 24 hours)
>
> ​            "last": 7000,
>
> ​            "low": 0,
>
> ​            "buy": 0,
>
> ​            "sell": 100.0000
>
> ​        }
>
> ​    }
>
> }

# **16. Order trade (single pending order)**

Request path

/api/publics/vip/trade

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**                                              |
| ------------------ | ------------------ | ------------ | ------------------------------------------------------------ |
| apikey             | String             | yes          | ApiKey user requested                                        |
| time               | Long               | yes          | Timestamp                                                    |
| type               | String             | yes          | Trading type: Limit order (buy/sell) Market order (buy_market/sell_market) |
| price              | double             | no           | Order price [Limit purchase order (Required)                 |
| amount             | double             | no           | Number of transactions [Limit sell order（Required)          |
| sign               | String             | no           | Request parameter Signature                                 |
| symbol             | String             | yes          | btc_usdt: Bitcoin                                            |

Remarks: The price expressed by the market price is the amount

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "result": true,
>
> ​        "order_id": 61530877273106   ID
>
> ​    }
>
> }

# **17. Get the depth map**

Request path

/api/publics/vip/depth

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required**   | **Description**  |
| ------------------ | ------------------ | -------------- | ---------------- |
| symbol             | String             | yes            | btc_usdt:Bitcoin |
| size               | Integer            | no(default200) | value: 1-200     |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "tradeMappingId": 27,
>
> ​        "asks": [Seller depth
>
> ​            [
>
> ​                100,
>
> ​                1
>
> ​            ]
>
> ​        ],
>
> ​        "bids": [],Buyer depth
>
> ​        "isFrozen": 0,
>
> ​        "seq": 1530879832207
>
> ​    }
>
> }

asks :Seller depth

bids :Buyer depth

# **18. Get depth list**

Request path

/api/publics/vip/depthList

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**  |
| ------------------ | ------------------ | ------------ | ---------------- |
| symbol             | String             | yes          | btc_usdt:Bitcoin |

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "tradeMappingId": 27,
>
> ​        "asks": [
>
> ​            {
>
> ​                "price": 100.0000,
>
> ​                "quantity": "1.0000",
>
> ​                "quantityCount": 1.0000,
>
> ​                "priceDec": 100,
>
> ​                "quantityDec": 1,
>
> ​                "quantityCountDec": 1
>
> ​            }
>
> ​        ],
>
> ​        "maxsell": 1,
>
> ​        "bids": [],
>
> ​        "maxbuy": 0
>
> ​    }
>
> }

# **19. Get the accuracy and other information of each currency pair**

Request path

/api/publics/vip/listSymbolPrecision

Request method

GET

API rate limit 1 time / 1 second

Request parameter

No

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": [
>
> ​        {
>
> ​            "maxBuyCount": 99999999,
>
> ​            "curtPrice": 4,
>
> ​            "minBuyPrice": 0.01,
>
> ​            "maxBuyPrice": 99999999,
>
> ​            "minBuyAmount": 0.01,
>
> ​            "tradeMappingName": "BTC/USDT",
>
> ​            "curtCount": 4,
>
> ​            "minBuyCount": 0.0001,
>
> ​            "base": "BTC",
>
> ​            "quote": "USDT"
>
> ​        }]
>
> }

# **20. Get the latest 50 records (public)**

Request path

/api/publics/vip/getNewTrades

Request method

GET

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**    |
| ------------------ | ------------------ | ------------ | ------------------ |
| symbol             | String             | yes          | Currency pair name |

Return result

> {    
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": [
>
> ​            {
>
> ​                "createTime": 10:13:03,//
>
> ​                "price": 0.01,
>
> ​                "isNewBuy": 0,//Trading dirction0Sell1buy
>
> ​                "count": 1.2,
>
> ​                "addtimL":1533262383411 //
>
> ​            }
>
> ​       ]
>
> }

# **21. Get the requested IP and server time**

Request path

/api/publics/vip/getClientIpAndServerTime

Request method

GET

API rate limit 1 time / 1 second

Request parameter

No

Return result

> {
>
> ​    "code": 0,
>
> ​    "msg": "Operate successfully",
>
> ​    "data": {
>
> ​        "ip": "103.71.237.113",
>
> ​        "time": 1531365483896 //
>
> ​    }
>
> }

# **22. Get the difficulty of mining**

Request path

/api/publics/vip/getTheDifficultyWithMining

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**   |
| ------------------ | ------------------ | ------------ | ----------------- |
| apikey             | String             | yes          | Public key        |
| time               | String             | yes          | Timestamp |
| sign               | String             | yes          | Signature         |

Return result

> {
>
>   "code": 0,
>
>   "msg": "Operate successfully",
>
>   "data": {
>
> ​    "miningDifficultyTime": 6,//
>
> ​    "miningDifficultyCount": 1000// 
>
>   }
>
> }

# **23. Get the number of mines and the start and end time**

Request path

/api/publics/vip/getUserAmountMining

Request method

POST

API rate limit 1 time / 1 second

Request parameter

| **parameter name** | **Parameter Type** | **Required** | **Description**   |
| ------------------ | ------------------ | ------------ | ----------------- |
| apikey             | String             | yes          | Public key        |
| time               | String             | yes          | Timestamp |
| sign               | String             | yes          | Signature         |

Return result

> {
>
>   "code": 0,
>
>   "msg": "Operate successfully",
>
>   "data": {
>
> ​    "endDate": "2018-08-02 20:00:00",
>
> ​    "alreadyMiningCount": "0",
>
> ​    "startDate": "2018-08-02 16:00:00" 
>
>   }
>
> }

# **24. Get all the currency pairs**

Request path

/api/publics/vip/tickers

Request method

GET

API rate limit 1 time / 1 second

Request parameter

No

Return result

> {
>
>   "code": 0,
>
>   "msg": "success",
>
>   "data": [
>
> ​    {
>
> ​      "ETH_USDT": {
>
> ​        "date": 1534933791120,
>
> ​        "ticker": {
>
> ​            "high": 0,
>
> ​            "vol": 1.2,(Last 24 hours)
>
> ​            "last": 7000,
>
> ​            "low": 0,
>
> ​            "buy": 0,
>
> ​            "sell": 100.0000
>
> ​        }
>
> ​      }
>
> ​    },
>
> ​    {
>
> ​      "HT_USDT": {
>
> ​        "date": 1534933791156,
>
> ​        "ticker": {
>
> ​          "high": 0,
>
> ​          "vol": 0,
>
> ​          "last": 5,
>
> ​          "low": 0,
>
> ​          "sell": 0,
>
> ​          "buy": 0
>
> ​        }
>
> ​      }
>
> ​    }]
>
> }