本文档详细说明了所有API接口的调用。

# 目录
  * 概述
  * 认证
    + 注册
    + 登录
  * URI索引

# 概述
服务器的HTTP接口使用REST架构，使用JWT作为鉴权令牌。
每个请求的请求体用JSON格式，URL中用键值对。
对于受保护的资源，需要在请求头加入如下的头部：
```
Authorization: Bearer abcd.efgh.ijkl
```
其中`abcd.efgh.ijkl`是JWT令牌。

# 认证
## 注册

## 登录
### 说明
  * 流程
    + 客户端调用接口`xxx`，发送用户名和密码，获得JWT鉴权令牌和JWT刷新令牌。
    + 客户端将`JWT`和`JWT_refresh`存储在本地。
    + 在需要获取受保护的资源的时候，在HTTP的请求头加入`JWT`。

### HTTP
  * URI: `/auth/login`
  * Method: `POST`
  * Body:
```
{
  "username": "sysu_foo",
  "password": "ece253318a31c172362e9247ed8b95a7"
}
```

# URI索引