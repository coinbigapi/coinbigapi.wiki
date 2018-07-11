#### 1. 交易详情


订阅路径:

> wss://www.coinbig.com/api/publics/websocket

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：

```json
{
    "datatype":"API_NEW",
    "data":27
}
```

##### 1.1. 参数说明

| 参数名       | 参数类型   | 必填   | 描述           |
| --------- | ------ | ---- | ------------ |
| datatype    | String | 是    | 订阅频道           |
| data | String | 是    | 币对ID |

##### 1.2. 返回值说明

```json
{
"tradeMappingId":27,
	"buy":{
	    "orderid":447163,
        "price":1,
        "count":1,
        "status":3
    },
    "sell":{
        "orderid":445050,
        "price":1,
        "count":1,
        "status":3
    }
}
```
- 之后每当 有新的成交价时，client 会收到数据，
```
{
    "tradeMappingId":当前交易的币对ID,
    "buy":{
        "orderid":订单号,
        "price":成交价格,
        "count":成交数量,
        "time":成交时间
　　}
}
```