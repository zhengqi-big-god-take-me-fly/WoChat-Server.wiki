本文档描述了数据库中的各个模型，每个模型有一个对应的collection。
# User
## 说明
用来保存用户信息的模型。

## 结构
```
{
  _id: ObjectId,
  username: String,
  nickname: String,
  avatar: String,
  gender: Number,
  region: Number,
  contacts: Array
}
```

# Message
## 说明
用来保存某条聊天消息的模型。

## 结构
```
{
  _id: ObjectId,
  sender_id: ObjectId,
  receiver_id: ObjectId,
  timestamp: Number,
  content: {
    type: Number,
    plain: String
  }
}
```

# Activity
## 说明
用来保存叉友圈某条指定动态的模型。

## 结构
```
{
  _id: ObjectId,
  content: {
    type: Number,
    text: String,
    images: Array[String]
  },
  timestamp: Number,
  likes: Array[{
    user_id: ObjectId,
    timestamp: Number
  }],
  comments: Array[{
    user_id: ObjectId,
    timestamp: Number,
    text: String,
    reply_to_id: ObjectId
  }]
}
```
