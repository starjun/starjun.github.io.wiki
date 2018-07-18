1：该API用于鉴权登录，主要用于后台管理操作

2：该接口后台管理界面可直接调用。

     使用set cookie方式，无须在设置header头操作

* 接口说明：数据请求样式

登录操作：
------

```
URI: http://%ip:%port/api/v2/admin_Mod/login
GET/POST querystring:
username=xxxx&password=xxxx

json形式接口
URI: http://%ip:%port/api/v2/admin_Mod/login_ext
GET/POST querystring:
username=xxxx&password=xxxx
```

登出操作：
------
```
GET
URI: http://%ip:%port/api/v2/admin_Mod/logout

json形式接口
GET
URI: http://%ip:%port/api/v2/admin_Mod/logout_ext
```

（建议：调用成功后，使用JS清空当前的cookie）

 

返回消息：


× 服务器失败：http code ~= 200

√ 服务器成功：{code="ok/error",msg=...}

  code = error ,执行状态错误，msg 为错误内容
