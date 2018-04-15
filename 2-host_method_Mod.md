**域名(host),方法(method) 过滤模块**

该模块是访问控制的 第二步 ，是对 host 和 method 控制的

配置样例：
```
[
    {
        "state":"on",
        # 该条规则是否开启
        "method":[
            {
                "POST":true,
                "GET":true
                # 允许的 method
            },
            "dict"
        # 表示该规则是用list匹配，同样支持其他写法，如 table/字符串等于/正则 这里建议使用list或者table
        ],
        "hostname":[
            {
                "101.200.122.200:5460":true,
                "101.200.122.200":true,
                "www.g.com":true
                # 允许的host名称
            },
            "dict"
        # 表示该条规则是用list匹配
        ]
    },
    ... # 下一条规则
]
```

# 数据请求样式
   URI: http://%ip:%port/api/v2/config_dict

## 查询操作：
### 1：查询所有
```
GET/POST querystring:
   action=get&mod=host_method_Mod
```

### 2：查询指定id (支持子节点查询，eg: 1@state)
```
GET/POST querystring:
   action=get&mod=host_method_Mod&id=1 [id 默认是空 表示查询所有]
   action=get&mod=host_method_Mod&id=1@state
```
## 设置操作：
### 1：修改整体
```
GET/POST querystring:
   action=set&mod=host_method_Mod&value=
[
    {
        "state":"on",
        "method":[
            {
                "POST":true,
                "GET":true
            },
            "dict"
        ],
        "hostname":[
            {
                "101.200.122.200:5460":true,
                "101.200.122.200":true,
                "www.g.com":true
            },
            "dict"
        ]
    }
]
```

### 2：修改单个
```
GET/POST querystring:
   action=set&mod=host_method_Mod&id=1&value_type=json&value=
{
        "state":"on",
        "method":[
            {
                "POST":true,
                "GET":true
            },
            "dict"
        ],
        "hostname":[
            {
                "101.200.122.200:5460":true,
                "101.200.122.200":true,
                "www.g.com":true
            },
            "dict"
        ]
    }
```

## 删除操作：
### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=host_method_Mod&id=1
```
 
## 添加操作：
### 1：添加单个
```
GET/POST querystring: 
   action=add&mod=host_method_Mod&value=
{
        "state":"on",
        "method":[
            {
                "POST":true,
                "GET":true
            },
            "dict"
        ],
        "hostname":[
            {
                "101.200.122.200:5460":true,
                "101.200.122.200":true,
                "www.g.com":true
            },
            "dict"
        ]
}
``` 
# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```