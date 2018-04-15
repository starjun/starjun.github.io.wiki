该api接口是操作nginx服务 （nginx -t ,nginx -s restart）

# 数据请求样式
   URI: http://%ip:%port/api/v2/nginx_Mod/reload

# 服务操作

## 1：nginx -t 测试
```
   GET/POST querystring: 
   action 默认空，表示 nginx -t 测试
   (querystring 可以直接为空)
```
## 2：nginx -s restart 测试
```
   GET/POST querystring: 
   action 默认空，表示 nginx -t 测试； 重启操作之前会进行 nginx -t 操作，失败不会执行重启操作
   action=reload
```

# 返回消息
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```