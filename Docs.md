## 树洞 - 获取树洞列表
### Request
**GET** `services/pkuhole/api.php`

#### Parameters
| Parameter | Value | Description | Parameter Type | DataType | Required |
|---|---|---|---|---|---|
| action | getlist | | query | string | true |
| p | **default** 1 | 页数 | query | string | true |

### Response
#### Description
```json
{
    "code": 0,
    "data": [
        {
            "pid": "树洞 ID，整数，字符串格式，形如 328048",
            "text": "树洞内容",
            "type": "树洞类型，text/image/audio",
            "timestamp": "树洞发帖时间戳，long，形如 1516023288",
            "reply": "回复数，整数，字符串格式，形如 0",
            "likenum": "关注数，整数，字符串格式，形如 1",
            "extra": "整数，暂时不知道是什么意思",
            "url": "图片地址或音频地址，形如 89fdf3a26779828549e71ac3884d63e3.png",
            "hot": "热度值，long，字符串格式，形如 1516023288"
        }
    ],
    "timestamp": "当前服务器时间戳，long，形如 1516023449"
}
```

#### Sample
```json
{
    "code": 0,
    "data": [
        {
            "pid": "328048",
            "text": "一个男生经常找我聊天，但聊的都是怎么追另一个女生。这么聊下去，他有可能喜欢我吗？",
            "type": "text",
            "timestamp": "1516023288",
            "reply": "0",
            "likenum": "1",
            "extra": "0",
            "url": "",
            "hot": "1516023288"
        }
    ],
    "timestamp": 1516023449
}
```