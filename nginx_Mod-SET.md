该api接口是修改域名解析的

# 数据请求样式
   URI: http://%ip:%port/api/v2/nginx_Mod/set

**修改操作**

## 1：修改指定域名、协议的配置参数

   > protocol,proxy_protocol 默认为 http; port 默认为 80/443
   > 协议为https时，暂不支持对证书的修改，所以只能修改proxy_protocol,ips,http2参数

```
   GET/POST querystring:    
   host=www.abc.com&protocol=http&proxy_protocol=http&ips=192.168.11.2:8080,192.168.11.3
``` 
## 2：修改指定域名、协议的nginx配置文件

type 默认为false ,表示非修改配置文件；value 表示配置文件base64后的内容
```
   host=www.abc.com&protocol=http&type=true&value=xxxxxxxxxxxxxxxxxxxxxxxxxxx
```
# 返回消息

```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```