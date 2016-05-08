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
请求的执行情况用http1.1的statuscode决定，常用code如下：
```
200: 正常
400: 参数错误
401: 认证失败
404: 找不到对应资源
409: 冲突，如重复注册
500: 服务器错误
```
POST请求需要在header中包涵如下头部：
```
Content-Type: application/json
```
对于受保护的资源，需要在请求头加入如下的头部：
```
Authorization: abcd.efgh.ijkl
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
      "password": "ece253318a31c172362e9247ed8b95a7"
    }
    ```

  * Body description:
    + `username`: 用户名
    + `password`: 密码，需将明文通过MD5加密，同时数据库中保存的也是`MD5(original_password)`
    + `email`: 邮箱，防止恶意注册（暂不实现）
  * Response:
    `200`: 注册成功  
    `400`: 未提供用户名或密码或不符合规范  
    `409`: 用户名已被他人注册

## 登录
### 说明
  * 流程
    + 客户端调用接口，发送用户名和密码，获得JWT鉴权令牌。
    + 客户端将`JWT`存储在本地。
    + 在需要获取受保护的资源的时候，将`Authorization: $JWT`加入HTTP的请求头中。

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
      "jwt": "abcd.efgh.ijkl"
    }
    ```

  * Response description:
    + `jwt`: jwt令牌  
    注：jwt令牌中包涵用户的user_id，可以在没有获得密钥的情况下使用jwt解析库解析


#用户信息
## 获取用户信息
### 说明

### HTTP
  * URI: `/users/:user_id`
  * Method: `GET`
  * Query:

    | Param | R/O | Example | Desription |
    |---|---|---|---|
    | with_contacts | O | 1 | 是否包含用户的联系人（好友）信息，1表示包含，默认为0 |

  * Response example:

    ```
    {
      "_id": "a1561b1e1f1dc65111a6befd",
      "username": "sysu_foo",
      "nickname": "SYSU Foo",
      "avatar": "http://foo.bar/foo.png",
      "gender": 0,
      "region": 0,
      "contacts": [
        {
          "user_id": "a1561b1e1f1dc65111a6beee",
          "username": "sysu_bar",
          "nickname": "SYSU Bar",
          "avatar": "http://foo.bar/bar.png",
          "remark": "bar",
          "block_level": 0
        }
      ]
    }
    ```

  * Response description:
    + `_id`: 用户id
    + `username`: 用户名
    + `nickname`: 用户昵称(不一定包涵)
    + `avatar`: 头像url地址(不一定包涵)
    + `gender`: 性别(不一定包涵)
    + `region`: 地区(不一定包涵)
    + `email`: 用户邮箱(不一定包涵)
    + `contacts`: 该用户的联系人列表，是一个数组，数组的元素各字段意义与以上字段相同

## 获取联系人信息
### 说明

### HTTP
  * URI: `/users/:user_id/contacts`
  * Method: `GET`
  * Query:

    | Param | R/O | Example | Desription |
    |---|---|---|---|

  * Response example:

    ```
    {
      "contacts": [
        {
          "user_id": "a1561b1e1f1dc65111a6befd",
          "username": "sysu_bar",
          "nickname": "SYSU Bar",
          "avatar": "http://foo.bar/bar.png",
          "remark": "bar",
          "block_level": 0
        },
        {
          ...
        }
      ]
    }
    ```

  * Response description:
    + `user_id`: 用户id
    + `username`: 用户名
    + `nickname`: 用户昵称
    + `avatar`: 用户头像url(可能不包涵)
    + `remark`: 用户备注名称(可能不包涵)
    + `block_level`: 屏蔽等级(0为正常，1为接受消息但不提醒，2为不接受消息，3为非好友关系)

## 更新联系人信息
### 说明
这里更新的是对联系人的昵称、是否屏蔽等信息。

### HTTP
  * URI: `/users/:user_id/contacts/:contact_id`
  * Method: `PUT`
  * Body example:

    ```
    {
      "remark": "Smart bro",
      "block_level": 0
    }
    ```
  * Body description:
    + `remark`: 备注姓名
    + `block_level`: 屏蔽级别，0为正常，1为接受消息但不提醒，2为不接受消息，3为非好友关系
  * Response:
    无信息，由status code决定操作状态。

# 消息
## 发送消息
### 说明

### HTTP
  * URI: `/messages`
  * Method: `POST`
  * Body example:

    ```
    {
      sender_id: "a1561b1e1f1dc65111a6befd",
      receiver_id: "a1561b1e1f1dc65111a6befd",
      content: {
        type: 0,
        plain: "Hello guy!!"
      }
    }
    ```

  * Body description:
    + `sender_id`: 发送者ID
    + `receiver_id`: 接受者ID
    + `content`:
      - `type`: 消息类型，0为文本消息，详见[Models.md](../Models.md#message)
      - `plain`: 消息内容的纯文本格式
  * Response example:

    ```
    {
      "status_code": 0
      "error_msg": ""
    }
    ```

# URI索引
  * `/auth`
  * `/users`
    + [`POST`: 注册](#注册)
    + `/:user_id`
      - [`GET`: 获取用户信息](#获取用户信息)
    + `/:user_id/contacts`
      - [`GET`: 获取联系人信息](#获取联系人信息)
      - `/:contact_id`
        * [`PUT`: 更新联系人信息](#更新联系人信息)
  * `/messages`
    + [`POST`: 发送消息](#发送消息)