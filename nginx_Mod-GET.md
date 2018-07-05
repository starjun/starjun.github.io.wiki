该api接口是查询域名解析的

# 数据请求样式
   URI: http://%ip:%port/api/v2/nginx_Mod/get

**查询操作**

## 1：查询所有已解析的域名和协议
   > host 默认为空，表示查询已解析的域名和协议
```
   GET/POST querystring: 
   host= (querystring可以不写)
```
 
## 2：查询所有已解析的域名和协议，以及相关配置参数
   > cer 默认为false，表示不显示证书相关配置；
```
   GET/POST querystring:    
   host=all_host
   
   控制msg为列表对象 retype=list
   host=all_host&cer=true&retype=list
```
 
## 3：查询指定域名、协议的配置参数
   > protocol默认为http
```
   GET/POST querystring: 
   host=www.abc.com&protocol=https
```
 
## 4：查询指定域名、协议的nginx配置文件
   file默认为false 表示不直接查询配置文件
```
   host=www.abc.com&protocol=https&file=true
```
 
# 返回消息：

```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```