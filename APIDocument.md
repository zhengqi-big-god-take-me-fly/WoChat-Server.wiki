本文档详细说明了所有API接口的调用。

用**~~横线~~**划掉的API表示暂时**不完成**的项目

# 目录
* `/auth`
  + [`POST`: 登陆](#登陆)
* `/users`
  + [`POST`: 注册](#注册)
  + `/:username`
    - [`GET`: 获取用户信息](#获取用户信息)
    - [`PUT`: 修改用户信息](#修改用户信息)
    - `/contacts`
      - [`GET`: 获取联系人信息](#获取联系人信息)
      - `/:contact_name`
        * [`PUT`: 修改联系人信息](#修改联系人信息)
        * [`DELETE`: 删除联系人](#删除联系人)
    - ~~`/activities`~~
      - [`GET`: ~~获取用户叉圈动态~~](#获取用户叉圈动态)
    - `/invitaion`
      - [`POST`: 发送邀请](#发送邀请)
      - [`PUT`: 接受邀请](#接受邀请)
    - `/messages`
      - [`POST`: 发送消息给用户](#发送消息给用户)
* `/chat_group`
  + [`POST`: 新建群组](#新建群组)
  + `/:group_id`
    + [`GET`: 获取群组信息](#获取群组信息)
    + [`PUT`: 修改群组信息](#修改群组信息)
    + `/members`
      + [`GET`: 获取群组成员](#获取群组成员)
      + [`POST`: 添加群组成员](#添加群组成员)
      + `/:member_name`
        + [`PUT`: 修改群组成员信息](#修改群组成员信息)
        + [`DELETE`: 删除群组成员](#删除群组成员)
    + `/messages`
      + [`POST`: 发送消息给群组](#发送消息给群组)
* ~~`/activity`~~
  * [`GET`: ~~获取叉圈动态~~](#获取叉圈动态)
  * [`POST`: ~~发布叉圈动态~~](#发布叉圈动态)
  * ~~`/:activity_id`~~
    * [`GET`: ~~获取动态详情~~](#获取动态详情)
    * [`DELETE`: ~~删除动态~~](#删除动态)
    * ~~`/likes`~~
      * [`GET`: ~~获取动态点赞列表~~](#获取动态点赞列表)
      * [`POST`: ~~给动态点赞~~](#给动态点赞)
    * ~~`/comments`~~
      * [`GET`: ~~获取动态评论列表~~](#获取动态评论列表)
      * [`POST`: ~~给动态评论~~](#给动态评论)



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

## 注册
### 说明

### HTTP
* URI: `/users`

* Method: `POST`

* Body example:

  ```json
  {
    "username": "sysu_foo",
    "password": "ece253318a31c172362e9247ed8b95a7"
  }
  ```

* Body description:

  密码需将明文通过MD5加密，同时数据库中保存的也是`MD5(original_password)`

* Response statuscode

  * 201 注册成功
  * 400 参数错误，用户名或密码未提供或不符合规范
  * 409 用户名已存在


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

  ```json
  {
    "username": "sysu_foo",
    "password": "ece253318a31c172362e9247ed8b95a7"
  }
  ```

* Body description:
  + `username`: 用户名
  + `password`: 密码，需将明文通过MD5加密，同时数据库中保存的也是`MD5(original_password)`

* Response statuscode

  * 200 登陆成功
  * 401 登陆失败



* Response example:

  ```json
  {
    "jwt": "abcd.efgh.ijkl"
  }
  ```

* Response description:
  + `jwt`: jwt令牌

    注：jwt令牌中包涵用户的`_id`和`username`，可以在没有获得密钥的情况下使用jwt解析库解析


## 获取用户信息
### 说明

获取用户的基本信息。本用户可以选择携带联系人信息；全部用户可以选择携带叉圈信息。

### HTTP
* URI: `/users/:username`

* Method: `GET`

* Query:

  | Param            | R/O      | Example | Desription                         |
  | ---------------- | -------- | ------- | ---------------------------------- |
  | with_contacts    | Optional | 1       | 是否包含用户的联系人信息，1表示包含，默认为0。请求非本用户不可选。 |
  | with_chat_groups | Optional | 1       | 是否包含用户的群聊信息，1表示包含，默认为0。请求非本用户不可选。  |
  | with_activities  | Optional | 5       | 携带最近n个叉圈动态，数值代表携带数量，默认为0。          |

* Response statuscode

  * 200 获取成功
  * 401 没有提供token或者token无效
  * 404 没有此用户


* Response example:

  ```json
  {
    "_id": "a1561b1e1f1dc65111a6befd",
    "username": "sysu_foo",
    "nickname": "SYSU Foo",
    "avatar": "http://foo.bar/foo.png",
    "gender": 0,
    "region": 0,
    "contacts": [
      {
        "_id": "a1561b1e1f1dc65111a6beee",
        "username": "sysu_bar",
        "nickname": "SYSU Bar",
        "avatar": "http://foo.bar/bar.png",
        "remark": "bar",
        "block_level": 0
      }
    ],
    "chat_groups": [
      {
        "_id": "a1561b1e1f1dc65111a6bfff",
        "groupname": "foobar together",
        "members": [
          {
            "_id": "a1561b1e1f1dc65111a6befd",
            "username": "sysu_foo",
            "nickname": "SYSU Foo",
            "group_nick": "foo",
            "avatar": "http://foo.bar/foo.png"
          }, {
            "_id": "a1561b1e1f1dc65111a6beee",
            "username": "sysu_bar",
            "nickname": "SYSU Bar",
            "group_nick": "bar",
            "avatar": "http://foo.bar/bar.png"
          }
        ],
        "block_level": 0
      }
    ],
    "activities": [
      {
        "_id": "a1561b1e1f1dc65111a6b000",
        // see activity data model
      }
    ]
  }
  ```

* Response description:

  如果没有with_xxx的query，则返回的json中将会缺少相应的数据项。

  contacts，chat_groups和activities都会将信息填入后发送。

## 修改用户信息

### 说明

修改用户的基本信息，只有本用户可以调用。

### HTTP

+ URI: `/users/:username`

+ Method: `PUT`

+ Body example

  ```json
  {
    "nickname": "the nickname you want to change to",
    "password": "new password",
    "old_password": "old password",
    "avatar": "http://new.avatar.com/avatar.png",
    "gender": 0,
    "region": 0
  }
  ```


+ Body description

  只能修改上面example中出现的数据项。

  如果要修改密码必须提供`old_password`项。

+ Response statuscode

  + 200 修改成功
  + 400 数据不符合规范，没有提供旧密码或者旧密码错误
  + 401 没有提供token或者token无效
  + 404 没有此用户

## 获取联系人信息
### 说明

获取联系人列表，只有本用户可以调用。

### HTTP
* URI: `/users/:username/contacts`

* Method: `GET`

* Query:

  | Param            | R/O      | Example | Description               |
  | ---------------- | -------- | ------- | ------------------------- |
  | with_contacts    | Optional | 1       | 是否携带联系人，1代表携带，0代表不携带。默认为1 |
  | with_chat_groups | Optional | 1       | 是否携带群聊，1代表携带，0代表不携带。默认为1  |

* Response statuscode

  * 200 获取成功
  * 401 没有提供token或者token无效
  * 404 没有此用户


* Response example

  ```json
  {
    "contacts": [
      {
        "_id": "a1561b1e1f1dc65111a6beee",
        "username": "sysu_bar",
        "nickname": "SYSU Bar",
        "avatar": "http://foo.bar/bar.png",
        "remark": "bar",
        "block_level": 0
      }
    ],
    "chat_groups": [
      {
        "_id": "a1561b1e1f1dc65111a6bfff",
        "groupname": "foobar together",
        "members": [
          {
            "_id": "a1561b1e1f1dc65111a6befd",
            "username": "sysu_foo",
            "nickname": "SYSU Foo",
            "group_nick": "foo",
            "avatar": "http://foo.bar/foo.png"
          }, {
            "_id": "a1561b1e1f1dc65111a6beee",
            "username": "sysu_bar",
            "nickname": "bar",
            "group_nick": "bar",
            "avatar": "http://foo.bar/bar.png"
          }
        ],
        "block_level": 0
      }
    ]
  }
  ```

* Response description:

  如果没有with_xxx的query，则返回的json中将会缺少相应的数据项。

  contacts和chat_groups都会将信息填入后发送

## 修改联系人信息
### 说明
这里修改的是对联系人的备注、是否屏蔽等信息。

### HTTP
* URI: `/users/:username/contacts/:contact_name`

* Method: `PUT`

* Body example:

  ```json
  {
    "remark": "Smart bro",
    "block_level": 0
  }
  ```

* Body description:
  + `remark`: 备注姓名
  + `block_level`: 屏蔽级别，0为正常，1为接受消息但不提醒，2为不接受消息，3为非好友关系

* Response statuscode

  * 200 更新成功
  * 400 提供参数不符合规范
  * 401 未提供token或token无效
  * 404 没有此用户或没有此联系人


## 删除联系人

### 说明

删除某个联系人。同时自己也会从对方联系人列表中删除。

### HTTP

+ URI: `/users/:username/contacts/:contact_name`
+ Method: `DELETE`
+ Response statuscode
  - 200 删除成功
  - 401 未提供token或token无效
  - 404 没有此用户或没有此联系人

## 获取用户叉圈动态
### 说明

用于获取指定用户的叉圈动态

### HTTP

+ URI: `/users/:username/activities`

+ Method: `GET`

+ Query:

  | Param       | R/O      | Example | Description       |
  | ----------- | -------- | ------- | ----------------- |
  | start_index | Optional | 5       | 获取的开始下标，从0开始。默认为0 |
  | count       | Optional | 5       | 获取的数量。默认为10       |

+ Response statuscode

  + 200 获取成功
  + 204 获取成功，但内容为空
  + 401 没有提供token或token失效
  + 404 没有此用户

+ Response example

  ```json
  [{
    "_id": "a1561b1e1f1dc65111a6b000",
    "owner_id": "a1561b1e1f1dc65111a6befd",
    "type": 0,
    "content": {
      "text": "teacher Chang has ran away with his sister in law",
      "images": [
        "http://perqin.com/me.png"
      ]
    },
    "time": 1462890705632,
    "likes": [
      {
        "_id": "a1561b1e1f1dc65111a6b000",
        "username": "sysu_foo",
        "nickname": "SYSU Foo",
        "avatar": "http://foo.bar/foo.png",
        "time": 1462890707837
      }
    ],
    "comments": [
      {
        "_id": "a1561b1e1f1dc65111a6b000",
        "username": "sysu_foo",
        "nickname": "SYSU Foo",
        "time": 1462890707837,
        "text": "pay back my money!!"
      }
    ]
  }]
  ```

+ Response description

  type暂时不管

  likes会携带用户名和头像，comments则不会有头像。

## 发送邀请

### 说明

向指定用户发送好友邀请。

发送后系统会向邀请用户发送申请消息。

申请消息是一种特殊的message，通过socket推送，发件人为系统用户。

被邀请人会收到一个jwt token，包含邀请人，邀请时间，邀请信息等。

若对方接受邀请，则将该token发至特定API，视为接受邀请。

### HTTP

+ URI: `/users/:contact_name/invitation`（contact_name是被邀请人的用户名）

+ Method: `POST`

+ Body example

  ```json
  {
    "message": "hello, R U OK?"
  }
  ```

  + `message`验证信息

+ Response statuscode

  + 201 发送成功
  + 401 没有提供token或token无效
  + 404 没有此用户
  + 409 该用户已成为好友

## 接受邀请

### 说明

若用户接受好友邀请，则将系统发送邀请token发送至此端口，系统会将双方添加到各自的联系人列表。

### HTTP

+ URI: `/user/:username/invitation`（username是本用户的用户名）

+ Method: `PUT`

+ Body example:

  ```json
  {
    "accept": "123.456.789"
  }
  ```

  + `accept`接受的邀请token

+ Response status

  + 200 接受邀请成功
  + 400 邀请过期或无效
  + 401 没有提供token或token无效
  + 404 没有此用户
  + 409 重复接受邀请

## 发送消息给用户
### 说明

发送消息给指定用户。

发送后服务器会通过socket推送消息。

### HTTP
* URI: `/users/:contact_name/messages`

* Method: `POST`

* Body example:

  ```json
  {
    "type": 0,
    "content": "R U OK??"
  }
  ```

* Response statuscode

  * 201 发送成功
  * 400 参数错误
  * 401 没有提供token或token无效，或该用户非好友
  * 404 没有此用户

* Response example

  ```json
  {
    "_id": "a1561b1e1f1dc65111ffffff",
    "sender_id": "a1561b1e1f1dc65111a6beee",
    "receiver_id": "a1561b1e1f1dc65111a6befd",
    "to_group": false,
    "type": 0,
    "time": 1462890707837,
    "content": "R U OK??"
  }
  ```

* Response description

  返回message的完整信息。


## 新建群组

### 说明

新建一个群组。新建的群组只有一个成员。

### HTTP

+ URI: `/chat_group`

+ Method: `POST`

+ Body example:

  ```json
  {
    "groupname": "foobar together"
  }
  ```

+ Response statuscode

  + 201 新建成功
  + 400 没有提供群组名或者群组名不符合规范
  + 401 没有提供token或token无效

+ Response example

  ``` json
  {
    "_id": "a1561b1e1f1dc65111a6bfff",
    "groupname": "foobar together",
    "members": [
      {
        "_id": "a1561b1e1f1dc65111a6befd",
        "username": "sysu_foo",
        "nickname": "SYSU Foo",
        "avatar": "http://foo.bar/foo.png"
      }
    ]
  }
  ```

+ Response description

  返回的是新建的群组信息。

## 获取群组信息

### 说明

获取指定群组的信息。只有群成员可以访问。

### HTTP

+ URI: `/chat_group/:group_id`

+ Method: `GET`

+ Response statuscode

  + 200 获取成功
  + 401 没有提供token或者token无效
  + 404 没有此群组

+ Response example

  ```json
  {
    "_id": "a1561b1e1f1dc65111a6bfff",
    "groupname": "foobar together",
    "members": [
      {
        "_id": "a1561b1e1f1dc65111a6befd",
        "username": "sysu_foo",
        "nickname": "SYSU Foo",
        "avatar": "http://foo.bar/foo.png"
      }
    ]
  }
  ```

## 修改群组信息

### 说明

修改群组名称。

### HTTP

- URI: `/chat_group/:group_id`

- Method: `PUT`

- Body example

  ```json
  {
    "groupname": "new group name"
  }
  ```

- Response statuscode

  - 200 获取成功
  - 400 没有提供群组名或者群组名不符合规范
  - 401 没有提供token或者token无效
  - 404 没有此群组

## 获取群组成员

### 说明

获取群组成员列表。

### HTTP

- URI: `/chat_group/:group_id/members`

- Method: `GET`

- Response statuscode

  - 200 获取成功
  - 401 没有提供token或token无效
  - 404 没有此群组

- Response example

  ```json
  {
    "members": [
      {
        "_id": "a1561b1e1f1dc65111a6befd",
        "username": "sysu_foo",
        "nickname": "SYSU Foo",
        "group_nick": "foo",
        "avatar": "http://foo.bar/foo.png"
      }, {
        "_id": "a1561b1e1f1dc65111a6beee",
        "username": "sysu_bar",
        "nickname": "bar",
        "group_nick": "bar",
        "avatar": "http://foo.bar/bar.png"
      }
    ]
  }
  ```

## 添加群组成员

### 说明

为群组添加成员。只有群成员能访问，只能添加自己的好友。

### HTTP

- URI: `/chat_group/:group_id/members`

- Method: `POST`

- Body example

  ```json
  {
    "members": [
      {
        "_id": "a1561b1e1f1dc65111a6beee",
        "username": "sysu_bar"
      }
    ]
  }
  ```

- Body description

  用户的 `_id`和`username`提供一个即可

- Response statuscode

  - 201 添加成功
  - 400 提供参数错误，用户不存在等
  - 401 没有提供token或token无效
  - 404 没有此群组

## 修改群组成员信息

### 说明

修改群组成员的群昵称。

### HTTP

- URI: `/chat_group/:group_id/members/:member_name`

- Method: `PUT`

- Body example

  ```json
  {
    "group_nick": "new group nick name"
  }
  ```

- Response statuscode

  - 200 修改成功
  - 400 没有提供群昵称或者群昵称不符合规范
  - 401 没有提供token或者token无效
  - 404 没有此群组或没有此成员

## 删除群组成员

### 说明

从群组成员中删除指定成员。只有可以删除自身。

### HTTP

- URI: `/chat_group/:group_id/members/:member_name`
- Method: `DELETE`
- Response statuscode
  - 200 删除成功
  - 401 没有提供token或者token无效
  - 404 没有此群组或没有此成员

## 发送消息给群组

### 说明

发送消息给群组。

### HTTP

- URI: `/chat_group/:group_id/message`

- Method: `POST`

- Body example

  ```json
  {
    "type": 0,
    "content": "R U OK??"
  }
  ```

- Response statuscode

  - 201 发送成功
  - 400 参数错误
  - 401 没有提供token或token无效，或非该群组成员
  - 404 没有此群组

- Response example

  ```json
  {
    "_id": "a1561b1e1f1dc65111ffffff",
    "sender_id": "a1561b1e1f1dc65111a6beee",
    "receiver_id": "a1561b1e1f1dc65111a6befd",
    "to_group": true,
    "type": 0,
    "time": 1462890707837,
    "content": "R U OK??"
  }
  ```

- Response description

  返回message的完整信息

## 获取叉圈动态

### 说明



### HTTP

+ URI: `URI`

+ Method: `Method`

+ Body example

  ```json

  ```

+ Body description

  description

+ Response statuscode

  + 200 成功

+ Response example

  ```json

  ```

+ Response description

  description



