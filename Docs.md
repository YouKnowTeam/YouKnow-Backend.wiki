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
    "code": 0,
    "msg": "succeeded"
}
```