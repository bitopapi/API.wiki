# 订单模型说明
订单模型由以下属性构成：

|属性|类型|含义解释|
|:----    |:---|:----- |
|id|String|订单ID|
|symbol|String|交易对|
|side|String|交易方向（buy, sell）|
|type|String|订单类型（limit，market）|
|price|String|下单价格|
|amount|String|下单数量|
|state|String|订单状态|
|executed_value|String|已成交总金额|
|filled_amount|String|已成交量|
|fill_fees|String|手续费|
|created_at|Long|创建时间|
|source|String|来源|

订单状态说明：

|属性|含义解释|
|:----    |:---|
|submitted|已提交|
|filled|完全成交|
|canceled|已撤销|

# 创建新的订单
**简要描述：** 

- 此 API 用于创建新的订单。

**请求URL：** 
- ` http://xx.com/api/v1/orders `
  
**请求方式：**
- POST 

**参数：** 

|参数名|必须|类型|说明|
|:----    |:---|:----- |-----   |
|symbol |是  |string |交易币种，如btcusdt，ethbtc   |
|side |是  |string |交易方向，如buy，sell   |
|type |是  |string |订单类型，如limit，market，暂时仅支持限价单，市价单后续会发布   |
|price |是  |string |下单价格   |
|amount |是  |string |下单数量   |

 **返回示例**

 ``` 
 { 
     "exeStatus" : "1", 
     "data" : "B180628214433836336014" 
 } 

 ```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|exeStatus |String   |执行结果（1：操作成功；0：操作失败，操作失败时会有errorCode）  |
|data|String|订单ID|

 **备注** 
- 更多返回错误代码请看首页的错误代码描述

# 查询订单列表
**简要描述：** 

- 此API用于查询订单列表。

**请求URL：** 
- ` http://xx.com/api/v1/orders `
  
**请求方式：**
- GET 

**参数：** 

|参数名|必须|类型|说明|
|:----    |:---|:----- |-----   |
|symbol |是  |string |交易币种，如btcusdt,ethbtc   |
|states |是  |string |订单状态，如submitted   |
|before |否  |string |查询某个页码之前的订单 |
|after |否  |string |查询某个页码之后的订单|
|limit |否  |string |每页的订单数量，默认为 20 条，最大支持到100条|

**注意before和after只能有1个时间戳**

 **返回示例**

 ``` {
	"exeStatus": "1",
	"data": [{
		"amount": "1.00000000",
		"created_at": "1528422687000",
		"executed_value": "0",
		"fill_fees": "0",
		"filled_amount": "0.51200000",
		"id": "B180608095127029911718",
		"price": "0.88800000",
		"side": "buy",
		"source": "web",
		"state": "submitted",
		"symbol": "ethbtc",
		"type": "limit"
	}, {
		"amount": "1.00000000",
		"created_at": "1528422715000",
		"executed_value": "0",
		"fill_fees": "0",
		"filled_amount": "0.00000000",
		"id": "B180608095155628600230",
		"price": "0.71000000",
		"side": "buy",
		"source": "web",
		"state": "submitted",
		"symbol": "ethbtc",
		"type": "limit"
	}, {
		"amount": "1.00000000",
		"created_at": "1528820139000",
		"executed_value": "0",
		"fill_fees": "0",
		"filled_amount": "0.48800000",
		"id": "B180613121539563947537",
		"price": "0.87777000",
		"side": "buy",
		"source": "web",
		"state": "submitted",
		"symbol": "ethbtc",
		"type": "limit"
	}, {
		"amount": "1.00000000",
		"created_at": "1528875028000",
		"executed_value": "0",
		"fill_fees": "0",
		"filled_amount": "0.00000000",
		"id": "B180613153028857098126",
		"price": "0.77777000",
		"side": "buy",
		"source": "web",
		"state": "submitted",
		"symbol": "ethbtc",
		"type": "limit"
	}, {
		"amount": "0.00100000",
		"created_at": "1528882031000",
		"executed_value": "0",
		"fill_fees": "0",
		"filled_amount": "0.00000000",
		"id": "B180613172711073534467",
		"price": "0.77777000",
		"side": "buy",
		"source": "web",
		"state": "submitted",
		"symbol": "ethbtc",
		"type": "limit"
	}]
}
 ```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|exeStatus |String   |执行结果（1：操作成功；0：操作失败，操作失败时会有errorCode）  |
|data |list|订单列表数据封装|
|created_at |long   |创建时间|
|amount|String|下单数量|
|executed_value|String|已成交总金额|
|fill_fees |String|成交手续费|
|filled_amount|String|已成交数量|
|id|String|订单ID|
|price |String   |下单价格|
|side|String|交易方向|
|source|String|来源|
|state |String|订单状态|
|symbol|String|交易对|
|type|String|交易类型|

 **备注** 

- 更多返回错误代码请看首页的错误代码描述

# 获取指定订单
**简要描述：** 

- 此API用于获取指定订单。

**请求URL：** 
- ` http://xx.com/api/v1/orders/{order_id} `
  
**请求方式：**
- GET 

**参数：** 

|参数名|必须|类型|说明|
|:----    |:---|:----- |-----   |
|order_id |是  |string |订单ID，如B180608095127029911718|

 **返回示例**

 ``` 
 { 
     "exeStatus" : "1", 
     "data" : { 
          "amount" : "1.00000000", 
          "created_at" : "1528422687000", 
          "executed_value" : "0", 
          "fill_fees" : "0", 
          "filled_amount" : "0.51200000", 
          "id" : "B180608095127029911718", 
          "price" : "0.88800000", 
          "side" : "buy", 
          "source" : "web", 
          "state" : "submitted", 
          "symbol" : "ethbtc", 
          "type" : "limit" 
     } 
 } 

 ```



 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|exeStatus |String   |执行结果（1：操作成功；0：操作失败，操作失败时会有errorCode）  |
|data |list|订单列表数据封装|
|created_at |long   |创建时间|
|amount|String|下单数量|
|executed_value|String|已成交总金额|
|fill_fees |String|成交手续费|
|filled_amount|String|已成交数量|
|id|String|订单ID|
|price |String   |下单价格|
|side|String|交易方向|
|source|String|来源|
|state |String|订单状态|
|symbol|String|交易对|
|type|String|交易类型|

 **备注** 

- 更多返回错误代码请看首页的错误代码描述

# 申请撤销订单
**简要描述：** 

- 此API用于申请撤销订单。

**请求URL：** 
- ` http://xx.com/api/v1/orders/{order_id}/submit-cancel `
  
**请求方式：**
- POST 

**参数：** 

|参数名|必须|类型|说明|
|:----    |:---|:----- |-----   |
|order_id |是  |string |订单ID，如B180608095127029911718|

 **返回示例**
 
 ``` 
 { 
     "exeStatus" : "1", 
     "msg" : "B180608095127029911718", 
     "data" : "true" 
 } 

 ```
 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|exeStatus |String   |执行结果（1：操作成功；0：操作失败，操作失败时会有errorCode）  |
|msg|String|撤单ID|
|data|String|true:撤单成功；false:撤单失败|

 **备注** 

- 更多返回错误代码请看首页的错误代码描述

# 查询指定订单的成交记录
**简要描述：** 

- 此API用于查询指定订单的成交记录。

**请求URL：** 
- ` http://xx.com/api/v1/orders/{order_id}/match-results `
  
**请求方式：**
- GET 

**参数：** 

|参数名|必须|类型|说明|
|:----    |:---|:----- |-----   |
|order_id |是  |string |订单ID，如B180608095127029911718|

 **返回示例**
 
 ``` 
{
	"exeStatus": "1",
	"data": [{
		"side": "buy",
		"price": "0.91110000",
		"created_at": 1529649344000,
		"type": "market",
		"filled_amount": "0",
		"fill_fees": "0"
	}, {
		"side": "buy",
		"price": "1.00000000",
		"created_at": 1529858160000,
		"type": "market",
		"filled_amount": "0.769",
		"fill_fees": "0.01538"
	}]
}

 ```
 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|exeStatus |String   |执行结果（1：操作成功；0：操作失败，操作失败时会有errorCode）  |
|data|list|成交记录封装|
|side|String|交易方向|
|price|String|成交价|
|created_at|Long|成交时间|
|type|String|交易类型|
|filled_amount|String|成交量|
|fill_fees|String|成交手续费|

 **备注** 

- 更多返回错误代码请看首页的错误代码描述
