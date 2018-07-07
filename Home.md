# 认证
BI.TOP 使用 API key 和 API secret 进行验证，请访问 设置中心，并注册成为开发者，获取 API key 和 API secret。

BI.TOP[www.bi.top](https://www.bi.top "www.bi.top") 的 API 请求，除公开的 API 外都需要携带 API key 以及签名

# 访问限制
目前访问频率为每个用户 100次 / 10秒，未来会按照业务区分访问频率限制。

# API 签名
签名前准备的数据如下：

HTTP_METHOD + HTTP_REQUEST_URI + TIMESTAMP + POST_BODY

连接完成后，进行 Base64 编码，对编码后的数据进行 HMAC-SHA1 签名，并对签名进行二次 Base64 编码，各部分解释如下：
 **请注意需要进行两次 `Base64` 编码！**
 
#  HTTP_METHOD
GET, POST, DELETE, PUT 需要大写

# HTTP_REQUEST_URI
https://api.bi.top.com/v2/ 为 v2 API 的请求前缀

后面再加上真正要访问的资源路径，如 orders?param1=value1，最终即 https://api.bi.top.com/v2/orders?param1=value1

对于请求的 URI 中的参数，需要按照按照字母表排序！

即如果请求的 URI 为 https://api.bi.top.com/v2/orders?c=value1&b=value2&a=value3，则进行签名时，应先将请求参数按照字母表排序，最终进行签名的 URI 为 https://api.bi.top.com/v2/orders?a=value3&b=value2&c=value1， 请注意，原请求 URI 中的三个参数顺序为 c, b, a，排序后为 a, b, c。

# TIMESTAMP
访问 API 时的 UNIX EPOCH 时间戳，需要和服务器之间的时间差少于 30 秒

# POST_BODY
如果是 POST 请求，POST 请求数据也需要被签名，签名规则如下：

所有请求的 key 按照字母顺序排序，然后进行 url 参数化，并使用 & 连接。

 **请注意 POST_BODY 的键值需要按照字母表排序！**
 
#  完整示例
