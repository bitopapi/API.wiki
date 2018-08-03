# 认证
Bi.top 使用 ID 和 Access Key 进行验证，请访问 [个人中心](https://www.bi.top/#/api) ，并注册成为开发者，获取 ID 和 Access Key。

Bi.top [www.bi.top](https://www.bi.top "www.bi.top") 的 API 请求，除公开的 API 外都需要携带 Access Key 以及签名。

# 访问限制
目前访问频率为每个用户 100次 / 10秒。

# API 签名
签名前准备的数据如下：

HTTP_METHOD + HTTP_REQUEST_URI + TIMESTAMP + POST_BODY

连接完成后，进行 Base64 编码，对编码后的数据进行 HMAC-SHA1 签名，并对签名进行二次 Base64 编码，各部分解释如下：
 **请注意需要进行两次 `Base64` 编码！**
 
#  HTTP_METHOD
GET, POST, DELETE, PUT 需要大写

# HTTP_REQUEST_URI
https://api.bi.top/v1/ 为 v1 API 的请求前缀

后面再加上真正要访问的资源路径，如 orders?param1=value1，最终即 https://api.bi.top/v1/orders?param1=value1

对于请求的 URI 中的参数，需要按照按照字母表排序！

即如果请求的 URI 为 https://api.bi.top/v1/orders?c=value1&b=value2&a=value3， 则进行签名时，应先将请求参数按照字母表排序，最终进行签名的 URI 为 https://api.bi.top/v1/orders?a=value3&b=value2&c=value1， 请注意，原请求 URI 中的三个参数顺序为 c, b, a，排序后为 a, b, c。

# TIMESTAMP
访问 API 时的 UNIX EPOCH 时间戳，需要和服务器之间的时间差少于 30 秒

# POST_BODY
如果是 POST 请求，POST 请求数据也需要被签名，签名规则如下：

所有请求的 key 按照字母顺序排序，然后进行 url 参数化，并使用 & 连接。

 **请注意 POST_BODY 的键值需要按照字母表排序！**
 
#  完整示例
**签名注意事项：**
   签名前须到官网个人中心页-API管理-创建新密钥，创建完成之后在[我的密钥]获取必须要使用的两个参数：ID（协议头提交需用到）和访问密钥Access Key（签名必须用到）
## GET 示例
1. 首先，对于请求的 URI 中的参数，需要按照按照字母表排序
    * 原始URL：https://api.bi.top/v1/orders?states=submitted,canceled,filled&before=1&symbol=biusdt
    * 排序后：https://api.bi.top/v1/orders?before=1&states=submitted,canceled,filled&symbol=biusdt
2. 然后，将大写的HTTP请求方法拼在前面：
    * GEThttps://api.bi.top/v1/orders?before=1&states=submitted,canceled,filled&symbol=biusdt
3. 接着，将时间戳拼在后面，因为GET请求没有BODY体，所以即产生最终的待签名串：
    * GEThttps://api.bi.top/v1/orders?before=1&states=submitted,canceled,filled&symbol=biusdt1533091994737
4. 将待签名串进行Base64编码：
    * R0VUaHR0cHM6Ly9hcGkuYmkudG9wL3YxL29yZGVycz9iZWZvcmU9MSZzdGF0ZXM9c3VibWl0dGVkLGNhbmNlbGVkLGZpbGxlZCZzeW1ib2w9Yml1c2R0MTUzMzA5MTk5NDczNw==
5. 使用申请 ID 时获得的秘钥（[Access Key] - 以 3600d0a74aa3410fb3b1996cca2419c8 为例），对刚刚得到的编码结果进行 HMAC-SHA1 签名，并对二进制结果进行 Base64 编码，得到：
    * Shq8C+nbbQrogJL/ssCKjkMl/WE=
6. 对刚得到的签名，使用'FC-ACCESS-SIGNATURE'做为key,并连同时间戳(FC-ACCESS-TIMESTAMP)、FC-ACCESS-KEY（以180802105542248936666为例），一起放入请求头：
    * FC-ACCESS-KEY:官网个人中心页-API管理-我的密钥-ID
    * FC-ACCESS-SIGNATURE:Shq8C+nbbQrogJL/ssCKjkMl/WE=
    * FC-ACCESS-TIMESTAMP:1533091994737


## POST 示例
POST https://api.bi.top/v1/orders

{
  "type": "limit",
  "side": "buy",
  "amount": "100.0",
  "price": "100.0",
  "symbol": "btcusdt"
}

timestamp: 1533091994737
签名前的准备数据如下：

POSThttps://api.bi.top/v1/orders1533091994737amount=100.0&price=100.0&side=buy&symbol=btcusdt&type=limit

进行 Base64 编码，得到：

UE9TVGh0dHBzOi8vYXBpLmJpLnRvcC92MS9vcmRlcnMxNTMzMDkxOTk0NzM3YW1vdW50PTEwMC4wJnByaWNlPTEwMC4wJnNpZGU9YnV5JnN5bWJvbD1idGN1c2R0JnR5cGU9bGltaXQ=

拷贝在申请 ID 时获得的秘钥（Access Key），下面的签名结果采用 3600d0a74aa3410fb3b1996cca2419c8 作为示例，

对得到的结果使用秘钥进行 HMAC-SHA1 签名，并对二进制结果进行 Base64 编码，得到：

z4z0A+bBCa3AiEuEQoQFk5cDoOo=

即生成了用于向 API 服务器进行验证的最终签名。

### 
* 撤单签名示例：
地址： https://api.bi.top/v1/orders/{order_id}/submit-cancel

* 假设订单号为：
var order_id = "S180711220933136819234";

* 该例中，参数的传递方式为替换掉路径中的占位符，替换后的路径为：
https://api.bi.top/v1/orders/S180711220933136819234/submit-cancel

* 然后按规则拼接待签名字符串，假设当前时间的毫秒级时间戳为：1533290825432，则拼接后：
POSThttps://api.bi.top/v1/orders/S180711220933136819234/submit-cancel1533290825432

* Base64编码：
UE9TVGh0dHBzOi8vYXBpLmJpLnRvcC92MS9vcmRlcnMvUzE4MDcxMTIyMDkzMzEzNjgxOTIzNC9zdWJtaXQtY2FuY2VsMTUzMzI5MDgyNTQzMg==

* 使用密钥进行 HMAC-SHA1 签名（假设密钥为：3600d0a74aa3410fb3b1996cca2419c8），并对__二进制结果__进行 Base64 编码，得到：
P7/jn+u7xNFJPc0M5RuvFC4wOc4=

该值即为最终签名结果。
