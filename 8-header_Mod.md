**header_Mod header头规则模块**
 
> 该模块是整个访问控制规则的 第8步 用于配置header访问控制
```
[
    {
        "state": "on",
        # 该条规则开关（on/off）
        "uri": ["*",""],
        # uri匹配规则；第一个参数：匹配内容，第二个：匹配方式，字符串等于（该条规则匹配任何字符串）
        "hostname": ["*",""],
        # host匹配规则；第一个参数：匹配内容，第二个：匹配方式，字符串等于（该条规则匹配任何字符串）
        "header": ["*","",["Acunetix_Aspect","end"]]
        # header匹配规则
        # 第一个参数：匹配内容，第二个：匹配方式，字符串匹配，第三个：匹配header配置
        # 匹配header位置：第一个参数：匹配header名称，第二个：匹配位置（end/all/数字）
        # end:匹配最后一位，all:匹配所有位置， 数字:匹配指定位置
    },
    {
        "state": "on",
        "uri": ["*",""],
        "hostname": ["*",""],
        "header": ["*","",["X_Scan_Memo","all"]]
    }

]
```

# 数据请求样式
   URI: http://%ip:%port/api/v2/config_dict

## 查询操作：

### 1：查询所有
```
GET/POST querystring:
   action=get&mod=header_Mod
```

### 2：查询指定id  (支持子节点查询，eg: 1@state)
```
GET/POST querystring:  
   action=get&mod=header_Mod&id=1
   action=get&mod=header_Mod&id=1@state
```

## 设置操作：

### 1：修改整体
```
GET/POST querystring:
   action=set&mod=header_Mod&value=
[
    {
        "state": "on",
        "uri": ["*",""],
        "hostname": ["*",""],
        "header": ["*","",["Acunetix_Aspect","end"]]
    },
    {
        "state": "on",
        "uri": ["*",""],
        "hostname": ["*",""],
        "header": ["*","",["X_Scan_Memo","all"]]
    }
]
```

### 2：修改单个
```
GET/POST querystring:
   action=set&mod=header_Mod&id=1&value_type=json&value=
{
        "state": "on",
        "uri": ["*",""],
        "hostname": ["*",""],
        "header": ["*","",["X_Scan_Memo","all"]]
 }
```

## 删除操作：
### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=header_Mod&id=1
```
 
## 添加操作：
### 1：添加单个
```
GET/POST querystring: 
   action=add&mod=header_Mod&value=
{
        "state": "on",
        "uri": ["*",""],
        "hostname": ["*",""],
        "header": ["*","",["X_Scan_Memo","all"]]
 }
```

# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```

