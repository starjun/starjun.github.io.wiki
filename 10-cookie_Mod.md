**cookie_Mod cookie规则模块**
 
> 该模块是整个访问控制规则的 第10步 用于配置cookie访问控制的
```
[
    {
        "state": "on",
        # 该条规则的开关（on/off）
        "hostname": ["*",""],
        # host 匹配规则；第一个参数：匹配内容，第二个：匹配方式，字符串匹配（该条规则是 匹配任意字符串）
        "cookie": ["\\.\\./","jio"],
        # cookie 匹配规则；第一个参数：匹配内容，第二个：匹配方式，正则匹配
        "action": "deny"
        # 执行动作：拒绝（deny/allow/log）
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\:\\$","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\$\\{","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["select.+(from|limit)","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(?:(union(.*?)select))","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["having|rongjitest","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["sleep\\((\\s*)(\\d*)(\\s*)\\)","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["benchmark\\((.*)\\,(.*)\\)","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["base64_decode\\(","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(?:from\\W+information_schema\\W)","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(?:(?:current_)user|database|schema|connection_id)\\s*\\(","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(?:etc\\/\\W*passwd)","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["into(\\s+)+(?:dump|out)file\\s*","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["group\\s+by.+\\(","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["xwork.MethodAccessor","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(?:define|eval|file_get_contents|include|require|require_once|shell_exec|phpinfo|system|passthru|preg_\\w+|execute|echo|print|print_r|var_dump|(fp)open|alert|showmodaldialog)\\(","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["xwork\\.MethodAccessor","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["(gopher|doc|php|glob|file|phar|zlib|ftp|ldap|dict|ogg|data)\\:\\/","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["java\\.lang","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\$_(GET|post|cookie|files|session|env|phplib|GLOBALS|SERVER)\\[","jio"],
        "action": "deny"
    }
]
```


# 数据请求样式
   URI: http://%ip:%port/api/v2/config_dict

## 查询操作：

### 1：查询所有
```
GET/POST querystring:
   action=get&mod=cookie_Mod
```

### 2：查询指定id  (支持子节点查询，eg: 1@state)
```
GET/POST querystring:  
   action=get&mod=cookie_Mod&id=1
   action=get&mod=cookie_Mod&id=1@state
```

## 设置操作：
### 1：修改整体
```
GET/POST querystring:
   action=set&mod=cookie_Mod&value=
[
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\.\\./","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\:\\$","jio"],
        "action": "deny"
    },
    {
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\$\\{","jio"],
        "action": "deny"
    }
]
```

### 2：修改单个
```
GET/POST querystring:
   action=set&mod=cookie_Mod&id=1&value_type=json&value=
{
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\$\\{","jio"],
        "action": "deny"
 }
```

## 删除操作：
### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=cookie_Mod&id=1
```
 
## 添加操作：
### 1：添加单个
```
GET/POST querystring: 
   action=add&mod=cookie_Mod&value=
{
        "state": "on",
        "hostname": ["*",""],
        "cookie": ["\\$\\{","jio"],
        "action": "deny"
 }
```

# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```

