# 用户相关

## Sign up
### Request
**POST** `/SignUp`

#### Parameters
| Parameter | Example | Description | DataType | Required |
|---|---|---|---|---|
| userid | 'sampleUser'  | 用户名 | string | true |
| passwd | 'samplePasswd111' | 密码 | string | true |


### Response
#### Description
```json
{
    "code": "状态代码",
    "msg": "提示信息"
}
```
code=0: 成功; code=-2: 用户名已占用存在; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded"
}
```

## Log in
### Request
**POST** `/Login`

#### Parameters
| Parameter | Example | Description | DataType | Required |
|---|---|---|---|---|
| userid | 'sampleUser' | 用户名 | string | true |
| passwd | | 'samplePasswd111' | string | true |


### Response
#### Description
```json
{
    "code": "状态代码", 
    "msg": "提示信息",
    "token": "一个令牌，其中含有用户标识，以后用令牌向服务器请求数据即可"
}
```
code=0: 成功; code=-1: 密码不正确; code=-2: 用户不存在; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded",
    "token": "asdlkfwlkerjjklfsgdagqe"
}
```

# 消息源相关

## Get all subscribed messages

### Request
**Get** `/GetAllSubscribedMessages`

#### Parameters
| Parameter | Example | Description | DataType | Required |
|---|---|---|---|---|
| token | 'asdlkfwlkerjjklfsgdagqe' | 登录时获取的token | string | true |
| msg_id| 50 | 从msg_id开始     |  string | true |
| num   | 10 |  消息的条数。从msg_id开始（包括这一条），比msg_id更旧（id小于等于msg_id）的num条消息   |  number | true|

### Response


```json
{
    "code": "状态代码",
    "msg": "提示信息",
    "data": [{
        "brief": "消息的简要信息。可以是文章标题、树洞中洞主发的内容等等",
        "msg_id": "消息的ID，在数据库中是自增型int",
        "source_id": "消息源的ID",
        "timestamp": "时间戳，unix timestamp（从1970年1月1日（UTC/GMT的午夜）开始所经过的秒数）"}
    ]
}
```
code=0: 成功; code=-1: token无效; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded",
    "data": [{
        "brief": "新主页，新域名，教务部网站换新家了",
        "msg_id": "102",
        "source_id": "pku dean",
        "timestamp": "1527846425"}
    ]
}
```



## Get all message sources
### Request
**GET** `/GetAllMessageSource`

#### Parameters
| Parameter | Example | Description | DataType | Required |
|---|---|---|---|---|
| token | 'asdlkfwlkerjjklfsgdagqe' | 登录时获取的token | string | true |


### Response
#### Description
```json
{
    "code": "状态代码",
    "msg": "提示信息",
    "data": [
        {"SrcID": "消息源ID",
         "SrcDesc": "消息源描述", 
         "URL": "消息源URL",
         "flag": "标识用户是否订阅了该消息源"}
    ]
}
```
code=0: 成功; code=-1: token无效; code=-3: 内部错误
flag=0: 未订阅; flag=1: 已订阅

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded",
    "data": [
        {"SrcID": "pku dean",
         "SrcDesc": "The website of Office of Educational Administration at Peking University", 
         "URL": "http://dean.pku.edu.cn",
         "flag": 0}
    ]
}
```

## Subscribe message source
### Request
**POST** `/SubscribeMessageSource`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |
| source_id |  | 消息源的ID | string | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息"
}
```
code=-1: token无效; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded."
}
```


## Unsubscribe message source
### Request
**POST** `/UnsubscribeMessageSource`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |
| source_id |  | 消息源的ID | string | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息"
}
```
code=-1: token无效; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded."
}
```

# 消息相关
## get message list from message source
### Request
**GET** `/GetMessageList`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |
| source_id |  | 消息源的ID | string | true |
| latest_id |  | 本地已获得的时间最远的message的id | string | true |
| num |  | 请求的条数 | number | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息",
    "data": [{
        "brief": "haha",
        "msg_id": "sdkfshdklf",
        "timestamp": ""}
    ]
}
```
code=-1: token无效; code=-2: 消息源不存在; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded.",
    "data": [{
        "brief": "hahahahaa",
        "msg_id": "elkwlker",
        "timestamp": "1516023449"}
    ]
}
```


## get message detail
### Request
**GET** `/GetMessageDetail`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |
| msg_id |  | 消息的ID | string | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息",
    "data": [{
        "title": "haha",
        "msg_id": "sdkfshdklf",
        "detail": "sdlkfjwlekrjlkwejrlksjdflkjs",
        "timestamp": ""}
    ]
}
```
code=-1: token无效; code=-2: 消息不存在; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "提示信息",
    "data": [{
        "title": "haha",
        "msg_id": "sdkfshdklf",
        "detail": "sdlkfjwlekrjlkwejrlksjdflkjs",
        "timestamp": ""}
    ]
}
```

### Response
#### Description
```android
{
    "alert":"简要描述（brief）",
    "title": "ScrID(消息源标题）",
    "builder_id": "1",
    "extras（消息）": [{
        "MsgID": "消息号",
        "SrcID": "消息源",
        "Brief": "消息简要描述",
        "Detail": "消息具体信息"，
        "Timestamp": ""}
    ]
}
```
code=-1: token无效; code=-2: 消息不存在; code=-3: 内部错误