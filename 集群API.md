该操作API是集群操作使用。
 
在集群模式下，可以通过该API给集群中的所有服务器进行规则操作等。
 
集成兼容现有所有API接口，仅需要将原API接口的URI前面的 /api/ 修改为 /cluster/ 即可
 
要求:
> 1：使用在集群模式下

> 2：需要请求配置为Master的服务器

> 3：执行增/删/改操作可以调用，查询类型的API暂不提供

------

**EG:**

原添加一个ip黑名单操作API为：
http://10.10.10.3:5460/api/v2/ip_dict?action=set&ip=165.14.56.77
 
集群操作变成：
http://10.10.10.3:5460/cluster/v2/ip_dict?action=set&ip=165.14.56.77

# 返回消息

```
   服务器失败：http code ~= 200
   服务器成功：{code="ok/error",msg=...}
   code = error ,执行状态错误，msg 为错误内容
```