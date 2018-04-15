**network_Mod 连接频率限制模块**
 
> 该模块是整个访问控制规则的 第13步 用于配置请求频率访问控制
```
[
    {
        "state": "on",
        # 该条规则开关（on/off）
        "network":{"maxReqs":30,"pTime":10,"blackTime":600},
        # 频率配置规则；maxReqs:单位时间最大访问次数；pTime:单位时间（秒）；blackTime:封闭时间（秒）
        "hostname": [["101.200.122.200","127.0.0.1"],"table"],
        # host规则；第一个参数：匹配内容，第二个：匹配类型，table（该条规则是匹配table中的host）
        "uri": ["/api/time",""]
        # uri规则；第一个参数：匹配内容，第二个：匹配方式，字符串等于（该条规则匹配uri等于/api/time）
    },
    {
        "state": "off",
        "network":{"maxReqs":20,"pTime":10,"blackTime":600},
        "hostname": ["id.game.com",""],
        "uri": ["^/2.html$","jio"]
    },
    ... # 下一条规则
]
```
> 一般情况下，cc攻击的点一个网站只有为数不多的地方是容易被攻击的点，所以设计时，考虑增加通过url细化匹配。

## 数据请求样式
   URI: http://%ip:%port/api/v2/config_dict

## 查询操作：

### 1：查询所有
```
GET/POST querystring:
   action=get&mod=network_Mod
```

### 2：查询指定id  (支持子节点查询，eg: 1@state)
```
GET/POST querystring:  
   action=get&mod=network_Mod&id=1
   action=get&mod=network_Mod&id=1@state
```

## 设置操作：

### 1：修改整体
```
GET/POST querystring:
   action=set&mod=network_Mod&value=
[
    {
        "state": "on",
        "network":{"maxReqs":30,"pTime":10,"blackTime":600},
        "hostname": [["101.200.122.200","127.0.0.1"],"table"],
        "uri": ["/api/time",""]
    },
    {
        "state": "off",
        "network":{"maxReqs":20,"pTime":10,"blackTime":600},
        "hostname": ["id.game.com",""],
        "uri": ["^/2.html$","jio"]
    }
]
```

### 2：修改单个
```
GET/POST querystring:
   action=set&mod=network_Mod&id=1&value_type=json&value=
{
        "state": "off",
        "network":{"maxReqs":20,"pTime":10,"blackTime":600},
        "hostname": ["id.game.com",""],
        "uri": ["^/2.html$","jio"]
 }
```

## 删除操作：

### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=network_Mod&id=1
```
 
## 添加操作：

### 1：添加单个
```
GET/POST querystring: 
   action=add&mod=network_Mod&value=
{
        "state": "off",
        "network":{"maxReqs":20,"pTime":10,"blackTime":600},
        "hostname": ["id.game.com",""],
        "uri": ["^/2.html$","jio"]
 }
```

# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```