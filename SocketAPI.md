# Socket API

## 基本格式

每次发送的信息为json格式，信息的基本框架如下：

```json
{
  "type": "info",
  "data": "hello"
}
```

+ `type`为信息类型，可以为如下值：
  + `info`: 交互信息
  + `auth`: 登陆操作
  + `authrst`: 登陆结果
  + `msg`: 推送消息
  + `msgrcpt`: 推送消息已读回执
  + `heart`: 心跳包
  + `quit`: 退出信息
+ `data`为消息主体。

### 交互信息

服务器和客户端之间的问好消息，一般不需处理。

服务器会在初始连接后发送一个hello消息，可用于在客户端检测是否连接成功。

###  登陆操作

 支持用jwt或者密码登陆:

```json
{
  "type": "auth",
  "data": {
    "token": "123.456.789" // 使用jwt登陆
  }
}
{
  "type": "auth",
  "data": {
    "username": "sysu_foo", // 使用用户名和密码登陆
    "password": "123456"
  }
}
```

两种登陆方式选择其中一种即可。

### 登陆结果

登陆结果会同样以以下格式返回:

```json
{
  "type": "authrst",
  "data": {
    "code": 0, // 登陆成功
    "message": "success"
  }
}
```

+ `code`代表登陆结果的代码
  + 0: 成功
  + 1: 登陆失败（传递参数不合规范或jwt错误或密码错误)
  + 2: 已登陆，不可重复登陆


+ `message`为结果详细信息

### 推送操作

服务器推送的消息，如其他用户发送的消息、好友申请等等。

```json
{
  "type": "msg",
  "data": [
    {
      "_id": "c65111a6befda1561b1e1f1d",
      "sender_id": "a1561b1e1f1dc65111a6befd",
      "receiver_id": "a1561b1e1f1dc65111a6befd",
      "time": "2016-05-08T12:34:27.924Z",
      "content": {
        "type": 0,
        "plain": "Hello world"
      }
    }
  ]
}
```

发送的data与API文档中的message完全一致。

**注意data是一个数组**。

### 已读回执

客户端在接收到之后需要发送一个反馈回执，包涵已读消息的`_id`

```json
{
  "type": "msgrcpt",
  "data": [
    {
      "_id": "c65111a6befda1561b1e1f1d"
    }
  ]
}
```

发送已读回执后服务器将会删除对应信息，否则消息会在下一次登陆时再次发送。

### 心跳包

长连接心跳包，每30s发送一次。

虽然socket默认就是长连接，但是**有的网关会自动关闭长时间不发送消息的连接**，为了防止被网关中断连接，需要使用心跳包保持。

另外，socket长连接对于服务器来说是不小的负担，**及时断开无响应的连接能节省服务器资源**。

```json
{
  "type": "heart"
}
```

不需要`data`项。

如果超过一分钟没有收到心跳包，服务器会断开socket连接。

 ### 退出信息

若服务器主动关闭连接，则会有退出信息。

```json
{
  "type": "quit",
  "data": {
    "code": 0,
    "message": "server closed"
  }
}
```

+ `code`可以为以下数值:
  + 0: 服务器关机
  + 1: 连接超时