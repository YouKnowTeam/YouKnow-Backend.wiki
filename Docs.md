# 用户相关

## Sign up
### Request
**POST** `/signup`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|---|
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
**POST** `/login`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|---|
| userid |  | 用户名 | string | true |
| passwd | | 密码 | string | true |


### Response
#### Description
```json
{
    "code": 0, // code=-1: 密码不正确; code=-2: 用户不存在; code=-3: 内部错误
    "msg": "提示信息"
}
```

#### Sample
```json
{
    "code": 0,
    "msg": "succeeded"
}
```

# 消息源相关

## Get all message sources
### Request
### Request
**POST** `/login`

#### Parameters
| Parameter | Value | Description | DataType | Required |
|---|---|---|---|---|---|
| userid |  | 用户名 | string | true |
| passwd | | 密码 | string | true |


### Response
#### Description
```json
{
    "code": 0, // code=-1: 密码不正确; code=-2: 用户不存在; code=-3: 内部错误
    "msg": "提示信息"
}
```

#### Sample
```json
{
    "code": 0,
    "msg": "succeeded"
}
```
