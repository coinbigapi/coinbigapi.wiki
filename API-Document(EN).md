
#### 1. Description

**Please develop or carefully select third-party API trading tools. The account and assets are lost due to the user's own leakage of public/private keys. The platform does not assume any responsibility.**

**It is recommended to set the request header User-Agent value, otherwise it is possible to return 403, as follows:**

```js
User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36
```

**The POST request of the API has an IP restriction: you can log in to the official website to view the login IP in the personal center.**



#### 2. Signature generation rule

How to sign request parameters


First, the string to be signed is sorted according to the parameter name (first compare the first letter of all parameter names, in the order of abcd, if you encounter the same initial, then look at the second letter, and so on).

Such as：Sign the following parameters

```java
string[] parameters={
"apikey=080FBD7EECA02B605111C503BD0DDF94",

"symbol=btc_cny",
"type=buy",
"price=680",
"amount=1.0"};
```

Generate a string to be signed `apikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6`

add the private key parameter to the string to be signed to generate the final signature string.。

Such as  `apikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6&secret_key=secretKey`




Finally, the 32-bit MD5 algorithm is used to perform the signature operation on the final string to be signed, thereby obtaining the signature result string (the string is assigned to the parameter sign), and the letters in the MD5 calculation result are all uppercase.

> Attention：The timestamp public key (is apikey) and the signature (is sign) are POST request parameters.

> **Sign：The parameters submitted by the user must participate in the signature except for the sign.**

> The private key field name to use when constructing the signature：secret_key

> 构造Signature时,使用的私钥字段名称：secret_key

> Unified API call site：https://www.coinbig.com

> If you are not sure if the signature is generated correctly, you can use the tool to verify

***

#### 3. Access restriction rule

The access interface first checks the user's public key, followed by the login status. If the access is not logged in and there is no public key, the IP limit is used.

The access frequency exceeds the limit frequency of the interface. For example, if the order is placed 3 seconds/time, and the order interface is accessed twice or more within 3 seconds, the user is prohibited from accessing the order interface within 1 minute.

***

#### 4. Status code description

| Status code    | Description   |
| --------- | -----------|
|  0    |Success: return normal request data   |
|  -1    | Parameter error, word spelling, or null value     |
|  -2    | Operation failed: For example, the wallet balance is insufficient when placing an order.     |
|  -3    | No permissions: for example, a signature error    |
|  -5    | System issues: such as maintaining, stopping transactions     |
|  -6    | No result     |
|  -7    | Signature timeout     |
|  -8    | Error in participating in the signature parameter     |
|  -9    | Request IP and API IP does not match, illegal request     |

#### 5.  Search user fees

Request path

> /api/publics/vip/order_fee

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | yes    | Public key           |
| time       | Long  | yes    | Timestamp        |
| symbol | String | yes    | Currency pair name btc_usdt: bitcoin |
| sign        | String     | yes    | Signature                       |
| order_id        | Long     | yes    | Signature                       |

Return result

```js

{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "leftfees": "0",实际收取费用
        "fees": "0.001",应收的手续费
        "type": "BTC",
        "order_id": 11530874014285,
        "status": 4 状态:1未完成,2部分成交,3完全成交,4用户撤销5:部分撤回6:成交失败
    }
}
```



#### 6. Get user withdrawal/recharge history

Request path

> /api/publics/vip/account_records

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | yes    | Public key           |
| sign        | String     | yes    | Signature      |
| time       | Long  | yes    | Timestamp        |
| shortName        | String     | yes    | Currency name usdt: bitcoin                      |
| recordType        | Integer     | yes    | Query type 0 all, 1 recharge, 2 withdrawal                    |
| status        | Integer     | yes    |  Status 1: Waiting for withdrawal 2. Locking, processing 3. Cash withdrawal successful 4. User revocation                   |

Return result

```js

{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "time":123456789 时间
            "symbol"币种
            "rechargeAddress"充值地址
            "withdrawAddress"提现地址
            "amount"数量
            "status" 状态1:等待提现 2. 锁定，正在处理 3.提现成功  4.用户撤销 0表示忽略状态
            "type" 0全部,1充值,2提现
            "fid"状态ID
        }
    ]
}
```

#### 7. Get transaction information (60)

Request path

> /api/publics/vip/trades

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| symbol | String | yes    | Currency pairs name btc_usdt |
| since        | Long     | 否    | The number of records in the query, up to 60, default 60  |

Return result

```json
date:交易时间
price: 交易价格
amount: 交易数量
type: buy/sell
```

> Remarks: Take up to 60 records after sorting according to the order refresh time.



#### 8. Get user orders in bulk

Request path

> /api/publics/vip/orders_info

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | yes    | Public key           |
| symbol | String | yes    |  btc_usdt |
| time       | Long  | yes    | Timestamp        |
| size        | String     | yes    | The number of records to be queried, up to 50, the default is 50   |
| sign        | String     | yes    | Signature                       |
| type        | String     | yes    | Query multiple states Each state Type is separated by a comma in English, for example: type=1,2,3 |

> Remarks：Query Type 1 is not filled, 2 is partially filled, 3 is completely sold, 4 users are revoked, 5 is partially  withdrawn, and 6 transactions are cancelled.

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "result": true,
        "orders": [
           {
                "price": 1,限价单请求：委托价格 / 市价单请求：买入的usd金额
                "count": 0.3385,委托数量
                "avg_price": 0,成交额
                "isLimit": 0,yes否yes限价单，0为限价单，1市价单
                "entrustType": 0,类型:0买入,1卖出
                "create_date": 1529929020000,委托时间
                "order_id": 11531376191668,订单ID
                "status": 1,1,状态:1：未完成,2：部分成交,3：完全成交,4：用户撤销、5：部分撤销、6：成交失败
                "leftCount": 0.3385 1未成交数量
            }
        ]
    }
}

```





#### 9. Get K line data

Request path

> /api/publics/vip/kline

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter


| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| symbol | String | yes    | Currency name btc:Bitcoin |
| size        | int     | 否    | Specify the number of data to get, non-Required, default is 0 to get all                       |
| since        | Long     | 否    | Timestamp, return the data after the Timestamp (for example, 1417536000000) Non-Required, default all acquired                     |
| type        | String     | yes    | 1min : 1分钟  3min : 3分钟  1day : 1日   3day: 3日 1week : 1周    1hour : 1小时    2hour : 2小时                       |

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "date": 1530757200000,Timestamp
            "high": 7000,最高价
            "vol": 0,成交量(最近的24小时)
            "close_price": 7000,收盘价
            "low": 7000,最低价
            "last":100,最新成交价
            "open_price": 7000开盘价
        }
    ]
}

```


#### 10. Get user assets (currency)

Request path

> /api/publics/vip/userinfoBySymbol

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name       | Parameter Type   | Required   | Description           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | yes    | Public key           |
| time       | Long  | yes    | Timestamp        |
| shortName | String | yes    | Currency name  BTC |
| sign      | String | yes    | Signature           |

Return result

```

{
    "code": 0,
    "msg": "操作成功",
    "data": {
        total:总资产
        free:当前币种的余额
        freezed:当前币种的冻结余额
    }
}
```

#### 11. Get user asset information

Request path

> /api/publics/vip/userinfo

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name | Parameter Type   | Required | Description |
| ------ | ------ | ---- | ---- |
| apikey | String | yes   | Public key |
| time       | Long  | yes    | Timestamp        |
| sign   | String | yes   | Signature |


Return result

```js

{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "result": true,
        "info": {
            "free": {当前余额
                "BTC": 999999922.2,
                "READ": 999999923.2,
                "BOPO": 999999923.2,
                "CDC": 999999923.2,
                "AIDOC": 999999923.2,
                "ETH": 999999923.2,
                "USDT": 999999923.2,
                "MGD": 999999923.2,
                "HT": 999999923.2,
                "ELF": 999999923.2,
                "HAND": 999999923.2,
                "CB": 999999923.2
            },
            "asset": {
                "total": 11999999078.400002总资产(当前余额+冻结余额)单位USDT
            },
            "freezed": {账户冻结余额
                "BTC": 1,
                "READ": 0,
                "BOPO": 0,
                "CDC": 0,
                "AIDOC": 0,
                "ETH": 0,
                "USDT": 0,
                "MGD": 0,
                "HT": 0,
                "ELF": 0,
                "HAND": 0,
                "CB": 0
            }
        }
    }
}
```



#### 12. User order details

Request path

> /api/publics/vip/order_info

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter


| parameter name   | Parameter Type   | Required | Description     |
| -------- | ------ | ---- | -------- |
| apikey   | String | yes   | Public key     |
| time       | Long  | yes    | Timestamp        |
| order_id | String | yes   | Order number |
| sign     | String | yes   | Signature     |

Return result


```js

{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "result": true,
        "orderinfo": {
            "price": 100,委托价格
            "count": 1,委托数量
            "avg_price": 0,成交额
            "isLimit": 0,yes否yes限价单，0为限价单，1市价单
            "entrustType": 1,类型:0买入,1卖出
            "create_date": 1530879291000,委托时间
            "order_id": 61530879291376,
            "status": 1,状态:1：未完成,2：部分成交,3：完全成交,4：用户撤销、5：部分撤销、6：成交失败
            "leftCount": 1未成交数量
        }
    }
}
```



#### 13. Cancel order

Request path

> /api/publics/vip/cancel_order

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name      | Parameter Type     | Required   | Description   |
| -------- | ------ | ---- | ---- |
| apikey   | String | yes    | Public key   |
| time       | Long  | yes    | Timestamp        |
| order_id | String | yes    | Order number |
| sign     | String | yes    | Signature   |

Return result

```
{
    "code": 0,
    "msg": "操作成功",
    "data": "订单编号【61530879291376】撤单成功"
}
```




#### 14.  Get all the currency pairs

Request path

> /api/publics/vip/symbols

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

> 无

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        "MGD_USDT",
        "BOPO_USDT",
        "ETH_USDT",
        "READ_USDT",
        "HT_USDT",
        "BTC_USDT",
        "CB_USDT",
        "ELF_USDT"
    ]
}
```




#### 15. Get quotes

Request path

> /api/publics/vip/ticker

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter


| parameter name    | Parameter Type     | Required   | Description           |
| ------ | ------ | ---- | ------------ |
| symbol | String | yes    | btc_usdt:Bitcoin |

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "date": 1530877581036,返回数据时服务器时间
        "ticker": {
            "high": 0,最高价
            "vol": 1.2,成交量(最近的24小时)
            "last": 7000,最新成交价
            "low": 0,最低价
            "buy": 0,买一价
            "sell": 100.0000卖一价
        }
    }
}
```



#### 16. Order trade (single pending order)

Request path

> /api/publics/vip/trade

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name | Parameter Type | Required | Description                                                         |
| :----- | -------- | ---- | ------------------------------------------------------------ |
| apikey | String   | yes   | ApiKey user requested                                             |
| time       | Long  | yes    | Timestamp        |
| type   | String   | yes   | Trading type: Limit order (buy/sell) Market order (buy_market/sell_market)  |
| price  | double   | no   | Order price [Limit purchase order (Required)|
| amount | double   | no   | Number of transactions [Limit sell order（Required) |
| sign   | String   | no   | Request parameter的Signature                                               |
| symbol      | String   | yes   | btc_usdt: Bitcoin                                           |

> Remarks: The price expressed by the market price is the amount

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "result": true,
        "order_id": 61530877273106    订单ID
    }
}

```




#### 17. Get the depth map

Request path

> /api/publics/vip/depth

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

| parameter name | Parameter Type | Required                 | Description            |
| ------ | -------- | -------------------- | --------------- |
| symbol | String   | yes                   | btc_usdt:Bitcoin |
| size   | Integer  | no(default200)          | value: 1-200    |


Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "tradeMappingId": 27,
        "asks": [卖方深度
            [
                100,
                1
            ]
        ],
        "bids": [],买方深度
        "isFrozen": 0,
        "seq": 1530879832207
    }
}
asks :卖方深度
bids :买方深度

```


#### 18. Get depth list

Request path

> /api/publics/vip/depthList

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

| parameter name | Parameter Type | Required                 | Description            |
| ------ | -------- | -------------------- | --------------- |
| symbol | String   | yes                   | btc_usdt:Bitcoin |

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "tradeMappingId": 27,
        "asks": [
            {
                "price": 100.0000,
                "quantity": "1.0000",
                "quantityCount": 1.0000,
                "priceDec": 100,
                "quantityDec": 1,
                "quantityCountDec": 1
            }
        ],
        "maxsell": 1,
        "bids": [],
        "maxbuy": 0
    }
}
```



#### 19. Get the accuracy and other information of each currency pair

Request path

>  /api/publics/vip/listSymbolPrecision



Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

> 无

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "maxBuyCount": 99999999,最大挂单数量
            "curtPrice": 4,单价小数位(精度)
            "minBuyPrice": 0.01,最小挂单单价
            "maxBuyPrice": 99999999,最大挂单单价
            "minBuyAmount": 0.01,最小挂单金额
            "tradeMappingName": "BTC/USDT",交易对名称
            "curtCount": 4,数量小数位(精度)
            "minBuyCount": 0.0001,最小挂单数量
            "base": "BTC",代币名称
            "quote": "USDT"法币名称
        }]
}
```

#### 20. Get the latest 50 records (public)

Request path

> /api/publics/vip/getNewTrades



Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

| parameter name    | Parameter Type   | Required   | Description |
| --------- | -----------| -------| -----|
| symbol    | String      | yes    | Currency pair name   |

Return result

```js
{    
    "code": 0,
    "msg": "操作成功",
    "data": [
            {
                "createTime": 10:13:03,//创建时间
                "price": 0.01,
                "isNewBuy": 0,//成交方向0卖1买
                "count": 1.2,
                "addtimL":1533262383411 //创建时间
            }
       ]
}
```

#### 21. Get the requested IP and server time

Request path

> /api/publics/vip/getClientIpAndServerTime

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

> 无

Return result

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": {
        "ip": "103.71.237.113",
        "time": 1531365483896 //单位毫秒
    }
}
```

#### 22. Get the difficulty of mining

Request path

> /api/publics/vip/getTheDifficultyWithMining

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name    | Parameter Type   | Required   | Description |
| --------- | -----------| -------| -----|
| apikey    | String      | yes    | Public key   |
| time    | String      | yes    | Timestamp(毫秒值)   |
| sign    | String      | yes    | Signature   |


Return result

```js
{
  "code": 0,
  "msg": "操作成功",
  "data": {
    "miningDifficultyTime": 6,//挖矿难度时间区段
    "miningDifficultyCount": 1000// 挖矿难度数量
  }
}
```


#### 23. Get the number of mines and the start and end time

Request path

> /api/publics/vip/getUserAmountMining

Request method

> POST

> API rate limit  1 time / 1 second

Request parameter

| parameter name    | Parameter Type   | Required   | Description |
| --------- | -----------| -------| -----|
| apikey    | String      | yes    | Public key   |
| time    | String      | yes    | Timestamp(毫秒值)   |
| sign    | String      | yes    | Signature   |

Return result

```js
{
  "code": 0,
  "msg": "操作成功",
  "data": {
    "endDate": "2018-08-02 20:00:00",结束时间
    "alreadyMiningCount": "0",拥有矿的数量
    "startDate": "2018-08-02 16:00:00" 开始时间
  }
}
```

#### 24. Get all the currency pairs

Request path

> /api/publics/vip/tickers

Request method

> GET

> API rate limit  1 time / 1 second

Request parameter

> 无

Return result

```js
{
  "code": 0,
  "msg": "success",
  "data": [
    {
      "ETH_USDT": {
        "date": 1534933791120,
        "ticker": {
            "high": 0,最高价
            "vol": 1.2,成交量(最近的24小时)
            "last": 7000,最新成交价
            "low": 0,最低价
            "buy": 0,买一价
            "sell": 100.0000卖一价
        }
      }
    },
    {
      "HT_USDT": {
        "date": 1534933791156,
        "ticker": {
          "high": 0,
          "vol": 0,
          "last": 5,
          "low": 0,
          "sell": 0,
          "buy": 0
        }
      }
    }]
}

```



















