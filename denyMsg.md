**denyMsg 该模块是配置拦截信息的**
 
> 该模块是工作在产生拦截动作时的，是用于配置显示需要拦截的信息的（支持直接写状态码【403,404等】）
先看例子：
```
{
　　"101.200.122.200": {
　　　　"deny_msg":"101.200.122.200 request error!"
　　},
　　"101.200.122.200:5460": {
　　　　"deny_msg":403
　　}
}
```

1：如果要配置拦截信息是一个html页面，参考101.200.122.200的配置。

  `如果要进行图片的引用不能使用WAF后面的server，建议拦截信息配置简单一些`

2：如果要配置状态码，参考101.200.122.200:5460的配置


# 数据请求样式
    URI: http://%ip:%port/api/v2/conf_dict

## 查询操作：

### 1：查询所有
```
GET/POST querystring:
   action=get&mod=denyMsg
```

### 2：查询指定id  (支持子节点查询，eg: id.game.com@deny_msg)
```
GET/POST querystring:
   action=get&mod=denyMsg&id=101.200.122.200
   action=get&mod=denyMsg&id=101.200.122.200@deny_msg
```

## 修改操作：
### 1：修改整体
> value:需要url编码
```
GET/POST querystring:
   action=set&mod=denyMsg&value=
{
　　"101.200.122.200": {
　　　　"deny_msg":"101.200.122.200 request error!"
　　},
　　"101.200.122.200:5460": {
　　　　"deny_msg":403
　　}
}
```

### 2：修改单个
> value:需要url编码
```
GET/POST querystring: 
   action=set&mod=denyMsg&value_type=json&id=101.200.122.200&value=
{
　　"deny_msg":"101.200.122.200 request error!"
}
```

## 删除操作：

### 1：删除单个
```
GET/POST querystring: 
   action=del&mod=denyMsg&id=101.200.122.200
```
 
## 添加操作：

### 1： 添加单个
> value:需要url编码
```
GET/POST querystring: 
   action=add&mod=denyMsg&id=id.game.com&value=
{
　　"deny_msg":404
}
```
 
# 返回消息：
```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```