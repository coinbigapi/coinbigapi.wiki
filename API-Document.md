
#### 1. 说明

**请自行开发或谨慎选择第三方API交易工具，因用户本人外泄公钥/私钥等原因造成账号及资产丢失，本平台不承担任何责任。**

**建议设置请求头User-Agent值，否则有可能返回403，示例如下：**

```js
User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36
```

**API的POST请求有IP限制：可通过接口获取**



#### 2. 签名生成规则

如何对请求参数进行签名


首先，将待签名字符串要求按照参数名进行排序(首先比较所有参数名的第一个字母，按abcd顺序排列，若遇到相同首字母，则看第二个字母，以此类推)。

例如：对于如下的参数进行签名

```java
string[] parameters={
"apikey=080FBD7EECA02B605111C503BD0DDF94",

"symbol=btc_cny",
"type=buy",
"price=680",
"amount=1.0"};
```

生成待签名的字符串 `apikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6`

将待签名字符串添加私钥参数生成最终待签名字符串。

例如： `apikey=080FBD7EECA02B605111C503BD0DDF94&size=20&symbol=btc_usdt&time=1531365991525&type=1,2,3,4,5,6&secret_key=secretKey`




最后，是利用32位MD5算法，对最终待签名字符串进行签名运算，从而得到签名结果字符串(该字符串赋值于参数sign)，MD5计算结果中字母全部大写。

> 注意：时间戳(time)公钥(即apikey)和签名(即sign)为POST请求必传参数

> **时间戳(time)单位为毫秒，有效期为3秒，同时该字段要求必须参与签名计算**

> 签名：用户提交的参数除sign外，都要参与签名

> 构造签名时,使用的私钥字段名称：secret_key

> 统一的API调用站点：https://www.coinbig.com 国外，https://www.coinbig.org https://www.coinbig.in  国内。

> 如果不确定生成签名是否正确，可使用工具进行校验

***

#### 3. 访问限制规则

访问接口优先校验用户公钥，其次为登录状态，如果该次访问未登录同时也没有公钥则通过IP限制

访问频次超出该接口限定频次，如：下单3秒/次，在3秒内两次或者多次访问下单接口，则该用户在后面的1分钟内禁止访问下单接口

***

#### 4. 状态码说明

| 状态码    | 描述   |
| --------- | -----------|
|  0    | 成功：返回正常的请求数据      |
|  -1    | 参数错误,单词拼写、或者空值      |
|  -2    | 操作执行失败 :例如下单时钱包余额不足     |
|  -3    | 没有权限：例如签名错误     |
|  -5    | 系統问题。例如维护、停止交易     |
|  -6    | 没有结果     |
|  -7    | 签名超时     |
|  -8    | 参与签名的参数错误     |
|  -9    | 请求IP和API的IP不符，非法请求     |

#### 5. 查询用户手续费

请求路径

> /api/publics/vip/order_fee

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | 是    | 公钥           |
| time       | Long  | 是    | 时间戳        |
| symbol | String | 是    | 币对名称 btc_usdt:比特币 |
| sign        | String     | 是    | 签名                       |
| order_id        | Long     | 是    | 订单名称                       |

返回结果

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



#### 6. 获取用户提现/充值记录

请求路径

> /api/publics/vip/account_records

请求方式

> GET

> 访问频率 1次/1秒

请求参数

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | 是    | 公钥           |
| sign        | String     | 是    | 签名      |
| time       | Long  | 是    | 时间戳        |
| shortName        | String     | 是    | 币种名称 usdt:比特币                       |
| recordType        | Integer     | 是    | 查询类型0全部,1充值,2提现                       |
| status        | Integer     | 是    |  状态１:等待提现 2. 锁定，正在处理 3.提现成功  4.用户撤销                     |

返回结果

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

#### 7. 获取交易信息(60条)

请求路径

> /api/publics/vip/trades

请求方式

> GET

> 访问频率 1次/1秒

请求参数

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| symbol | String | 是    | 币对名称 btc_usdt |
| since        | Long     | 否    | 查询的记录条数,最高60,默认60  |

返回结果

```json
date:交易时间
price: 交易价格
amount: 交易数量
type: buy/sell
```

> 备注：按照订单的刷新时间排序之后取最多60条记录



#### 8. 批量获取用户订单

请求路径

> /api/publics/vip/orders_info

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | 是    | 公钥           |
| symbol | String | 是    | 币对 btc_usdt |
| time       | Long  | 是    | 时间戳        |
| size        | String     | 是    | 查询的记录条数,最多查询50条,默认50条    |
| sign        | String     | 是    | 签名                       |
| type        | String     | 是    | 查询多个状态每个状态类型以英文的逗号分隔，例如：type=1,2,3 |

> 备注：查询类型 1未成交,2部分成交,3完全成交,4用户撤销,5部分撤回,6成交失败

返回结果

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
                "isLimit": 0,是否是限价单，0为限价单，1市价单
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





#### 9. 获取K线数据

请求路径

> /api/publics/vip/kline

请求方式

> GET

> 访问频率 1次/1秒

请求参数


| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| symbol | String | 是    | 币种名称 btc:比特币 |
| size        | int     | 否    | 指定获取数据的条数,非必填,默认为0全部获取                       |
| since        | Long     | 否    | 时间戳，返回该时间戳以后的数据(例如1417536000000) 非必填,默认全部获取                       |
| type        | String     | 是    | 1min : 1分钟  3min : 3分钟  1day : 1日   3day: 3日 1week : 1周    1hour : 1小时    2hour : 2小时                       |

返回结果

```js
{
    "code": 0,
    "msg": "操作成功",
    "data": [
        {
            "date": 1530757200000,时间戳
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


#### 10. 获取用户资产(币种)

请求路径

> /api/publics/vip/userinfoBySymbol

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| apikey    | String | 是    | 公钥           |
| time       | Long  | 是    | 时间戳        |
| shortName | String | 是    | 币种名称 BTC |
| sign      | String | 是    | 签名           |

返回结果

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

#### 11. 获取用户资产信息

请求路径

> /api/publics/vip/userinfo

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名 | 类型   | 必填 | 描述 |
| ------ | ------ | ---- | ---- |
| apikey | String | 是   | 公钥 |
| time       | Long  | 是    | 时间戳        |
| sign   | String | 是   | 签名 |


返回结果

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



#### 12. 用户订单详情

请求路径

> /api/publics/vip/order_info

请求方式

> POST

> 访问频率 1次/1秒

请求参数


| 参数名   | 类型   | 必填 | 描述     |
| -------- | ------ | ---- | -------- |
| apikey   | String | 是   | 公钥     |
| time       | Long  | 是    | 时间戳        |
| order_id | String | 是   | 订单编号 |
| sign     | String | 是   | 签名     |

返回结果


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
            "isLimit": 0,是否是限价单，0为限价单，1市价单
            "entrustType": 1,类型:0买入,1卖出
            "create_date": 1530879291000,委托时间
            "order_id": 61530879291376,
            "status": 1,状态:1：未完成,2：部分成交,3：完全成交,4：用户撤销、5：部分撤销、6：成交失败
            "leftCount": 1未成交数量
        }
    }
}
```



#### 13. 撤销订单

请求路径

> /api/publics/vip/cancel_order

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名      | 类型     | 必填   | 描述   |
| -------- | ------ | ---- | ---- |
| apikey   | String | 是    | 公钥   |
| time       | Long  | 是    | 时间戳        |
| order_id | String | 是    | 订单编号 |
| sign     | String | 是    | 签名   |

返回结果

```
{
    "code": 0,
    "msg": "操作成功",
    "data": "订单编号【61530879291376】撤单成功"
}
```




#### 14. 获取所有的币对符号

请求路径

> /api/publics/vip/symbols

请求方式

> GET

> 访问频率 1次/1秒

请求参数

> 无

返回结果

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




#### 15. 获取行情

请求路径

> /api/publics/vip/ticker

请求方式

> GET

> 访问频率 1次/1秒

请求参数


| 参数名    | 类型     | 必填   | 描述           |
| ------ | ------ | ---- | ------------ |
| symbol | String | 是    | btc_usdt:比特币 |

返回结果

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



#### 16. 下单交易(单个挂单)

请求路径

> /api/publics/vip/trade

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名 | 参数类型 | 必填 | 描述                                                         |
| :----- | -------- | ---- | ------------------------------------------------------------ |
| apikey | String   | 是   | 用户申请的apiKey                                             |
| time       | Long  | 是    | 时间戳        |
| type   | String   | 是   | 买卖类型: 限价单(buy/sell) 市价单(buy_market/sell_market)    |
| price  | double   | 否   | 下单价格 [限价：买单(必填) 卖单（必填)        市价：买单(必填)，卖单(不填)|
| amount | double   | 否   | 交易数量 [限价：买单(必填) 卖单（必填)        市价：买单(不填)，卖单(必填) |
| sign   | String   | 否   | 请求参数的签名                                               |
| symbol      | String   | 是   | btc_usdt: 比特币                                             |

> 备注：市价买单的price表示的含义是金额

返回结果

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




#### 17. 获取深度图

请求路径

> /api/publics/vip/depth

请求方式

> GET

> 访问频率 1次/1秒

请求参数

| 参数名 | 参数类型 | 必填                 | 描述            |
| ------ | -------- | -------------------- | --------------- |
| symbol | String   | 是                   | btc_usdt:比特币 |
| size   | Integer  | 否(默认200)          | value: 1-200    |


返回结果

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


#### 18. 获取深度列表

请求路径

> /api/publics/vip/depthList

请求方式

> GET

> 访问频率 1次/1秒

请求参数

| 参数名 | 参数类型 | 必填                 | 描述            |
| ------ | -------- | -------------------- | --------------- |
| symbol | String   | 是                   | btc_usdt:比特币 |

返回结果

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



#### 19. 获取各个币对的精度及其他信息

请求路径

>  /api/publics/vip/listSymbolPrecision



请求方式

> GET

> 访问频率 1次/1秒

请求参数

> 无

返回结果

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

#### 20. 获取最新的50条记录(公共的)

请求路径

> /api/publics/vip/getNewTrades



请求方式

> GET

> 访问频率 1次/1秒

请求参数

| 参数名    | 参数类型   | 必填   | 描述 |
| --------- | -----------| -------| -----|
| symbol    | String      | 是    | 币对名称   |

返回结果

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

#### 21. 获取请求的IP和服务器时间

请求路径

> /api/publics/vip/getClientIpAndServerTime

请求方式

> GET

> 访问频率 1次/1秒

请求参数

> 无

返回结果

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

#### 22. 获取挖矿难度

请求路径

> /api/publics/vip/getTheDifficultyWithMining

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名    | 参数类型   | 必填   | 描述 |
| --------- | -----------| -------| -----|
| apikey    | String      | 是    | 公钥   |
| time    | String      | 是    | 时间戳(毫秒值)   |
| sign    | String      | 是    | 签名   |


返回结果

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


#### 23. 获取挖矿数量和开始结束时间

请求路径

> /api/publics/vip/getUserAmountMining

请求方式

> POST

> 访问频率 1次/1秒

请求参数

| 参数名    | 参数类型   | 必填   | 描述 |
| --------- | -----------| -------| -----|
| apikey    | String      | 是    | 公钥   |
| time    | String      | 是    | 时间戳(毫秒值)   |
| sign    | String      | 是    | 签名   |

返回结果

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

#### 24. 获取所有币对行情

请求路径

> /api/publics/vip/tickers

请求方式

> GET

> 访问频率 1次/1秒

请求参数

> 无

返回结果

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



















