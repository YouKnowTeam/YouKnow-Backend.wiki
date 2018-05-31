# 用户相关

## Sign up
### Request
**POST** `/SignUp`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| userid |  | 用户名 | string | true |
| passwd | | 密码 | string | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息"
}
```
code=-2: 用户名已占用存在; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "succeeded"
}
```

## Log in
### Request
**POST** `/Login`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| userid |  | 用户名 | string | true |
| passwd | | 密码 | string | true |


### Response
#### Description
```json
{
    "code": 0, 
    "msg": "提示信息",
    "token": "asdlkfwlkerjjkl"
}
```
code=-1: 密码不正确; code=-2: 用户不存在; code=-3: 内部错误
之后所有的请求都要带着token作为证明

#### Sample
```json
{
    "code": 0,
    "msg": "succeeded",
    "token": "asdlkfwlkerjjkl"
}
```

# 消息源相关

## Get all subscribed messages

### Request
**Get** `/GetAllSubscribedMessages`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |
| msg_id|  | 从msg_id开始     |  string | true |
| num   |  |  消息的条数。从msg_id开始，比msg_id更旧的num条   |  number | true|

### Response


```json
{
    "code": 0,
    "msg": "提示信息",
    "data": [{
        "brief": "haha",
        "msg_id": "sdkfshdklf",
        "source_id": "fasf",
        "timestamp": ""}
    ]
}
```
code=-1: token无效;  code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded.",
    "data": [
        {"name": "tree hole",
         "source_id": "weriuwelriu",
         "source_id": "Fdsafdsafs",
         "description": "PKU Tree Hole"}
    ]
}
```



## Get all message sources
### Request
**GET** `/GetAllMessageSource`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|
| token |  | 登录时获取的token | string | true |


### Response
#### Description
```json
{
    "code": 0,
    "msg": "提示信息",
    "data": [
        {"SrcID": "tree hole",
         "SrcDesc": "description", 
         "URL": "http://aa",
         "flag": 0 (or 1)}
    ]
}
```
code=-1: token无效; code=-3: 内部错误

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded.",
    "data": [
        {"SrcID": "tree hole",
         "SrcDesc": "description", 
         "URL": "http://aa",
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
        "detail": "sdlkfjwlekrjlkwejrlksjdflkjs"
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
        "detail": "sdlkfjwlekrjlkwejrlksjdflkjs"
        "timestamp": ""}
    ]
}
```