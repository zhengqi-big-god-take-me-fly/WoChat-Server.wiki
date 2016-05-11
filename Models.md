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
  password: String,
  avatar: String,
  gender: Number,
  region: Number,
  contacts: [
    {
      _id: ObjectId,
      remark: String,
      block_level: Number
    }
  ],
  group_chats: [
    {
      _id: ObjectId,
      block_level: Number
    }
  ],
  activities: [
    {
      _id: ObjectId
    }
  ]
}
```

+ `_id`用户的唯一确定id
+ `username`用户名，用于登陆或查找。唯一，不可更改。
+ `nickname`用户昵称。不唯一，可更改。
+ `password`用户密码。
+ `avatar`用户头像的url地址，无此项代表未设置头像。
+ `gender`性别，无此项代表未设置。
+ `region`地区，无此项代表未设置。
+ `contacts`用户的联系人列表
  + `_id`联系人id
  + `remark`联系人备注
  + `block_level`屏蔽等级
+ `group_chats`用户的群组列表
  + `_id`群组id
  + `block_level`屏蔽等级
+ `activities`叉圈动态
  + `_id`动态id


# Group Chat

## 说明

用来保存群聊的模型

## 结构

```
{
  _id: ObjectId,
  groupname: String,
  members: [
    _id: ObjectId,
    group_nick: String
  ]
}
```

+ `_id`群组的唯一确定id
+ `groupname`群组名称。不唯一，可更改
+ `members`群组成员列表
  + `_id`群组成员id
  + `group_nick`群组成员群昵称

# Message

## 说明
用来保存某条聊天消息的模型。

## 结构
```
{
  _id: ObjectId,
  sender_id: ObjectId,
  receiver_id: ObjectId,
  to_group: Bool,
  time: Number,
  type: Number,
  content: String,
  unread: Number
}
```

+ `_id`消息唯一确定id
+ `sender_id`发送者id
+ `receiver_id`接收者id或者接收群id
+ `to_group`接受者是否是群聊
+ `time`消息发送时间, 从1970年到发送时经过的毫秒数
+ `type`消息类型
+ `content`消息具体内容
+ `unread`未读人数

# Activity

## 说明
用来保存叉友圈某条指定动态的模型。

## 结构
```
{
  _id: ObjectId,
  owner_id: ObjectId,
  type: Number,
  content: {
    text: String,
    images: [
      String
    ]
  },
  time: Date,
  likes: [
    {
      _id: ObjectId,
      time: Number
    }
  ],
  comments: [
    {
      _id: ObjectId,
      time: Number,
      text: String,
      reply_to_id: ObjectId
    }
  ]
}
```

+ `_id`动态的唯一确定id
+ `owner_id`动态发送者id
+ `type`动态类型
+ `content`动态的内容
  + `text`动态的文字内容
  + `images`动态的图片url
+ `time`动态发送时间，从1970年到发送时经过的毫秒数
+ `likes`点赞列表
  + `_id`点赞用户的id
  + `time`点赞时间
+ `comments`评论列表
  + `_id`评论用户的id
  + `time`评论发送时间
  + `text`评论文字
  + `reply_to_id`被回复用户id，无此项代表不是回复。