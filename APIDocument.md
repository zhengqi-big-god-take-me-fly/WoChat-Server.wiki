本文档详细说明了所有API接口的调用。

# 目录
  * [概述](#概述)
  * [认证](#认证)
    + [注册](#注册)
    + [登录](#登录)
  * [URI索引](#URI索引)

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
### 说明

### HTTP
  * URI: `/users`
  * Method: `POST`
  * Body example:
```
{
  "username": "sysu_foo",
  "password": "ece253318a31c172362e9247ed8b95a7",
  "email": "sysu_foo@example.com"
}
```
  * Body description:
    + `username`: 用户名
    + `password`: 密码，需将明文通过MD5加密，同时数据库中保存的也是`MD5(original_password)`
    + `email`: 邮箱，防止恶意注册（暂不实现）
  * Response example:
```
{
  "status_code": 0
  "error_msg": ""
}
```

## 登录
### 说明
  * 流程
    + 客户端调用接口`xxx`，发送用户名和密码，获得JWT鉴权令牌和JWT刷新令牌。
    + 客户端将`JWT`和`JWT_refresh`存储在本地。
    + 在需要获取受保护的资源的时候，在HTTP的请求头加入`JWT`。

### HTTP
  * URI: `/auth/login`
  * Method: `POST`
  * Body example:

    ```
    {
      "username": "sysu_foo",
      "password": "ece253318a31c172362e9247ed8b95a7"
    }
    ```

  * Body description:
    + `username`: 用户名
    + `password`: 密码，需将明文通过MD5加密，同时数据库中保存的也是`MD5(original_password)`
  * Response example:

    ```
    {
      "jwt": "abcd.efgh.ijkl",
      "jwt_refresh": "b1d16f1ba16f1d65a18749db616f51ad",
      "user_id": "a1561b1e1f1c1d6b"
    }
    ```

  * Response description:
    + `jwt`: jwt令牌
    + `jwt_refresh`: 用于jwt过期的时候获取新的jwt而不需要用户重新登录
    + `user_id`: 用户id，16位十六进制数字符串

## 获取用户信息
### 说明

### HTTP
  * URI: `/users/:user_id`
  * Method: `POST`
  * Query:

    | Param | R/O | Example | Desription |
    |---|---|---|---|
    | with_contacts | O | 1 | 是否包含用户的联系人（好友）信息，1表示包含，默认为0 |

  * Response example:

    ```
    {
      "user_id": "a1561b1e1f1c1d6b",
      "username": "sysu_foo",
      "nickname": "SYSU Foo",
      "email": "sysu_foo@example.com",
      "phone": "+86 13800138000",
      "contacts": [
        {
          "username": "sysu_boy",
          "nickname": "SYSU Boy",
          "phone": "+86 18300183000"
        }
      ]
    }
    ```

  * Response description:
    + `user_id`: 用户id
    + `username`: 用户名
    + `nickname`: 用户昵称
    + `email`: 用户邮箱
    + `phone`: 用户手机
    + `contacts`: 该用户的联系人列表，是一个数组，数组的元素各字段意义与以上字段相同

# URI索引
  * `/auth`
  * `/users`
    + [`GET`: 获取用户信息](#获取用户信息)
    + [`POST`: 注册](#注册)