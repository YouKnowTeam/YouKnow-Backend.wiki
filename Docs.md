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

#### Sample
```json
{
    "code": 0, // code=-2: 用户名已占用存在; code=-3: 内部错误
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
    "code": 0, // code=-1: 密码不正确; code=-2: 用户不存在; code=-3: 内部错误
    "msg": "提示信息",
    "token": "asdlkfwlkerjjkl" //之后所有的请求都要带着token作为证明
}
```

#### Sample
```json
{
    "code": 0,
    "msg": "succeeded",
    "token": "asdlkfwlkerjjkl"
}
```

# 消息源相关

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
    "code": 0, // code=-1: token无效; code=-3: 内部错误
    "msg": "提示信息",
    "data": [
        {"name": "tree hole",
         "source_id": "weriuwelriu", 
         "description": ""}
    ]
}
```

#### Sample
```json
{
    "code": 0,
    "msg": "Succeeded.",
    "data": [
        {"name": "tree hole",
         "source_id": "weriuwelriu", 
         "description": "PKU Tree Hole"}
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
    "code": 0, // code=-1: token无效; code=-3: 内部错误
    "msg": "提示信息"
}
```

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
    "code": 0, // code=-1: token无效; code=-3: 内部错误
    "msg": "提示信息"
}
```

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
| from |  | 请求最近的第from条开始（最近一条为from0） | number | true |
| num |  | 请求的条数 | number | true |


### Response
#### Description
```json
{
    "code": 0, // code=-1: token无效; code=-3: 内部错误
    "msg": "提示信息",
    "data": [{
        "brief": "haha",
        "msg_id": "sdkfshdklf",
        "timestamp": ""}
    ]
}
```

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

