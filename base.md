**base.json 是整个openstar的基础配置**
```
{
  "Mod_state":"on",
  # 该参数是全局规则开关，目前支持`on off log`
  # 增加`log` 表示仅记录,即原来的拦截就会失效

  "ngx_status":"on",
  #该参数是请求计数开关控制

  "realIpFrom_Mod" : "on",
  # 该参数是否开启从http头中取用户真实IP，适用于CDN后端等

  "ip_Mod" : "on",
  # 该参数是否启用IP黑、白名单，IP是用户真实IP（http头取出，如设置）

  "host_method_Mod" : "on",
  # 该参数是否启用host、method白名单（仅允许）

  "rewrite_Mod" : "on",
  # 该参数是配置跳转使用，如set-cookie。（目前仅有set-cookie，后续增加验证码跳转）

  "app_Mod" : "on",
  # 该参数是否启用用户自定义应用层规则

  "referer_Mod" : "on",
  # 该参数是否启用referer过滤

  "uri_Mod" : "on",
  # 该参数是否启用uri过滤

  "header_Mod" : "on",
  # 该参数是否启用headers头过滤

  "useragent_Mod" : "on",
  # 该参数是否启用useragent过滤

  "cookie_Mod" : "on",
  # 该参数是否启用cookie过滤

  "args_Mod" : "on",
  # 该参数是否启用args过滤，准确的说是args_data过滤

  "post_Mod" : "on",
  # 该参数是否启用post过滤，准确的说是posts_data过滤

  "post_form":12040,
  # 该参数表示post表单时，规则过滤时取文件内容的长度,目前还没有用上

  "network_Mod" : "on",
  # 该参数是否启用network过滤频率规则

  "replace_Mod" : "off",
  # 该参数是否启用应答内容替换规则

  "debug_Mod" : true,
  # 该参数是否启用调试(影响json文件保存名称)

  "baseDir" : "/opt/openresty/openstar/",
  # 该参数表示设置OpenStar根路径（绝对路径）

  "logPath" : "/opt/openresty/openstar/logs/",
  # 该参数表示配置log文件存放目录

  "jsonPath" : "/opt/openresty/openstar/conf_json/",
  # 该参数表示过滤规则存放目录
  # 该目录中有个host_json目录，是用于存放host过滤规则的json文件

  "htmlPath" : "/opt/openresty/openstar/index/",
  # 该参数表示在app_Mod规则中一些文件、脚本存放路径

  "redis_Mod" : {
          "state":"on",
          # 开关状态
          "ip":"127.0.0.1",
          # redis的ip地址
          "Port" : 6379,
          # redis的端口
          "Password":""
          # 连接redis的密码
  },
  #该参数设定redis相关参数
  #说明：在使用集群模式下，配置该参数，单机下无须配置使用。redis保存了base.json内容，
  #和conf_json目录下所有规则的json文件，以及拦截记录的计数（如host/method拦截计数）。

  "autoSync":{
          "state":"Master/Slave/off",
          # 集群模式：Master/Slave 表示主/从服务器 ；非集群：off
          "timeAt":5,
          # 集群模式下定时推送/拉取数据的时间
          "master":"172.28.10.5",
          # 表示Master服务器ip
          "slaves":["172.28.10.6","172.28.10.7"]
          # slaves 表示从服务器列表
  },
  # 集群/非集群相关参数配置 

  "denyMsg" : {
          "state":"on",
          # 自定义拒绝信息 开关
          "msg":403
          # 自定义拒绝信息内容/http 状态码
  },
  # 该参数表示，应用层拒绝访问时，关联对应denyMsg.json文件

  "api_sign":{
        "state":"on",
        # API鉴权开关
        "checkMaster": "off",
        # 集群模式下，Slave检查调用ip是否是Master服务器ip
        "authority":{
            "header_name":"sign",
            # 鉴权取 header 头名称 （不建议修改）
            "sign":"md5",
            # 鉴权的hash算法 （当前仅支持md5）
            "format_tb":[
            # 鉴权原始字符串拼接定义
                    "$uri",
                    # 变量 请求的 uri
                    "$http_time",
                    # 变量 请求放在header中的时间
                    "fuckyousign"
                    # 常量 用于加盐 ，提高hash碰撞难度
                ],
            "tb_concat":""
            # 字符串拼接连接符 （不建议修改）
        }
    },

  "log_conf": {
    "state":"on",
    "tb_formart":[
      "$time",
      "$remoteIp",
      "$host",
      "$ip",
      "$method",
      "$server_protocol",
      "$status",
      "$request_uri",
      "$useragent",
      "$referer",
      "waf_log:",
      "$waf_log",
      "\n"
    ],
    "tb_concat":" "
  },
  # 更新log_conf配置项，支持自定义logformat，文件名称固定到一个文件了（waf.log）
  # state：日志开关，tb_formart：log拼接参数（支持动态变量），tb_concat：table的连接字符
  # 动态变量支持：time(时间),remoteIp(直连ip),host(http头中的host),ip(从header头取的用户ip),
  # method(请求的方法),server_protocol(协议和版本),status(状态),request_uri(请求的完整url，包含get的args参数),
  # useragent,referer,cookie,query_string(get的args参数),headers_data(整个请求头),
  # args_data(所有get参数的值),posts_data(所有post参数的值)，posts_all(整个post的内容体【暂不支持】),
  # body_bytes_sent(返回内容长度)
  # 后续可以继续增加动态变量

  "log_onRemote":{
        "state":"off",
        "worker_sleep_time":5,
        "worker_deal_limit":20000,
        "socketType":"tcp",
        "sendBufferSize":104857600,
        "host":"123.59.126.190",
        "port":16000,
        "tb_concat":" ",
        "format_tb":[
            "<134>0 2016-12-28T10:48:43.849639+08:00 localhost waflog_tt",
            "$ngx_now",
            "$serverIp",
            "$host",
            "$remoteIp",
            "$ip",
            "$method",
            "$uri",
            "$server_protocol",
            "$query_string",
            "$status",
            "$length",
            "$referer",
            "$useragent",
            "$cookie",
            "waf_log:",
            "$waf_log",
            "\n"
        ]
    }
  # 远程存放日志配置
}
```

# 数据请求样式
   URI: http://%ip:%port/api/v2/conf_dict

## 查询操作

### 1：查询所有
```
   GET/POST querystring:
   action=get&mod=base
```
### 2：查询指定id (支持子节点查询，eg:redis_Mod@state)
```
   GET/POST querystring:
   action=get&mod=base&id=redis_Mod
   action=get&mod=base&id=redis_Mod@state
```

## 修改操作
### 1：修改整体
> value: 需要url编码
```
   GET/POST querystring:
   action=set&mod=base&value=
{
  "Mod_state":"on",
  "ngx_status":"on", 
  "realIpFrom_Mod" : "on",
  "ip_Mod" : "on",
  "host_method_Mod" : "on",
  "rewrite_Mod" : "on",
  "app_Mod" : "on",
  "referer_Mod" : "on",
  "uri_Mod" : "on",
  "header_Mod" : "on",
  "useragent_Mod" : "on",
  "cookie_Mod" : "on",
  "args_Mod" : "on",
  "post_Mod" : "on",
  "post_form":12040,
  "network_Mod" : "on",
  "replace_Mod" : "off",
  "debug_Mod" : true,
  "baseDir" : "/opt/openresty/openstar/",
  "logPath" : "/opt/openresty/openstar/logs/",
  "jsonPath" : "/opt/openresty/openstar/conf_json/",
  "htmlPath" : "/opt/openresty/openstar/index/",
  "redis_Mod" : {
          "state":"on",
          "ip":"127.0.0.1",
          "Port" : 6379,
          "Password":""
  },
  "autoSync":{
          "state":"Master/Slave/off",
          "timeAt":5,
          "master":"172.28.10.5",
          "slaves":["172.28.10.6","172.28.10.7"]
  },
  "denyMsg" : {
          "state":"on",
          "msg":403
  },
  "api_sign":{
        "state":"on",
        "checkMaster": "off",
        "authority":{
            "header_name":"sign",
            "sign":"md5",
            "format_tb":[
                    "$uri",
                    "$http_time",
                    "fuckyousign"
                ],
            "tb_concat":""
        }
    },
  "log_conf": {
    "state":"on",
    "tb_formart":[
      "$time",
      "$remoteIp",
      "$host",
      "$ip",
      "$method",
      "$server_protocol",
      "$status",
      "$request_uri",
      "$useragent",
      "$referer",
      "waf_log:",
      "$waf_log",
      "\n"
    ],
    "tb_concat":" "
  },
  "log_onRemote":{
        "state":"off",
        "worker_sleep_time":5,
        "worker_deal_limit":20000,
        "socketType":"tcp",
        "sendBufferSize":104857600,
        "host":"123.59.126.190",
        "port":16000,
        "tb_concat":" ",
        "format_tb":[
            "<134>0 2016-12-28T10:48:43.849639+08:00 localhost waflog_tt",
            "$ngx_now",
            "$serverIp",
            "$host",
            "$remoteIp",
            "$ip",
            "$method",
            "$uri",
            "$server_protocol",
            "$query_string",
            "$status",
            "$length",
            "$referer",
            "$useragent",
            "$cookie",
            "waf_log:",
            "$waf_log",
            "\n"
        ]
    }
}
```
 
### 2：修改单个
> value:需要url编码
```
   GET/POST querystring: 
   action=set&mod=base&value_type=json&id=denyMsg&value=
    {
          "state":"on",
          "msg":403
    }
```

# 返回消息
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```