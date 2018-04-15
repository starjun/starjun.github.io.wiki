**rewrite_Mod 跳转规则模块**

该模块是访问控制的 第三步 ，用于配置rewrite跳转使用的

```
[
    {
        "state": "on",
        # 该条规则开关
        "action": "set_cookie",
        # 该规则执行的动作
        "set_cookie":["asjldisdafpopliu8909jk34jk","tokenYouname"],
        # 配置set_cookie动作的参数，第一个是用hash时增加的随机字符串，需要自己写；第二个是`set cookie`到具体名称的配置
        "hostname": ["101.200.122.200",""],
        # 匹配 `host` 的条件是 字符串等于 ；该条规则就是只匹配 `host` 等于 `101.200.122.200`
        "uri": ["^/rewrite$","jio"]
        # 匹配 `uri` 的条件是 正则匹配 ；
    },
    ... #下一条规则
]
```

# 数据请求样式
   URI: http://%ip:%port/api/v2/config_dict
## 查询操作：
> [id 默认是空 表示查询所有；id 支持 点分查询 EG:1@state 表示查询第一条规则的state]

1：查询所有
```
GET/POST querystring:
   action=get&mod=rewrite_Mod
```

2：查询指定id  (支持子节点查询，eg: 1@state)
```
GET/POST querystring:  
   action=get&mod=host_method_Mod&id=1
   action=get&mod=host_method_Mod&id=1@state
```

## 设置操作：
### 1：修改整体
```
GET/POST querystring:
   action=set&mod=rewrite_Mod&value=
[
    {
        "state": "on",
        "action": "set_cookie",
        "set_cookie":["asjldisdafpopliu8909jk34jk","tokenYouname"],
        "hostname": ["101.200.122.200",""],
        "uri": ["^/rewrite$","jio"]
    }
]
```
### 2：修改单个
```
GET/POST querystring:
   action=set&mod=rewrite_Mod&id=1&value_type=json&value=
{
        "state": "on",
        "action": "set_cookie",
        "set_cookie":["asjldisdafpopliu8909jk34jk","tokenYouname"],
        "hostname": ["101.200.122.200",""],
        "uri": ["^/rewrite$","jio"]
}
```

## 删除操作：
### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=rewrite_Mod&id=1
```
 
## 添加操作：
### 1：添加单个
```
GET/POST querystring: 
   action=add&mod=rewrite_Mod&value=
{
        "state": "on",
        "action": "set_cookie",
        "set_cookie":["asjldisdafpopliu8909jk34jk","tokenYouname"],
        "hostname": ["101.200.122.200",""],
        "uri": ["^/rewrite$","jio"]
}
```

# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```