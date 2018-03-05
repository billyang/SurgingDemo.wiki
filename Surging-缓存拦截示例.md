Surging 其中一个很强大的功能是支持缓存拦截，这可能是对别的为微服务框架来讲，Surging一个非常具有吸引力的特点。

启用缓存拦截配置：
```C#
option.AddClientIntercepted(typeof(CacheProviderInterceptor));
```

在需要配置缓存拦截的接口方法中配置
```C#
[Command(Strategy = StrategyType.Failover, RequestCacheEnabled = true, InjectionNamespaces = new string[] { "Bill.Demo.IModuleServices.Users" })]
[InterceptMethod(CachingMethod.Get, Key = "GetUser_id_{0}", CacheSectionType = SectionType.ddlCache, Mode = CacheTargetType.Redis, Time = 480)]
Task<UserDto> GetUserById(Int64 id);


[Command(Strategy = StrategyType.Failover, RequestCacheEnabled = true, InjectionNamespaces = new string[] { "Bill.Demo.IModuleServices.Users" })]
[InterceptMethod(CachingMethod.Remove, "GetUser_id_{0}", CacheSectionType = SectionType.ddlCache, Mode = CacheTargetType.Redis)]
Task<Boolean> DeleteUser(Int64 userId);
````
以下这段是引用作者的原话<br/>
1.传递的方法参数如果是model类型,就需要设置 [CacheKey(1)]来标识缓存key, 比如传递UserModel，<br/>
设置UserId 为1，Name 为fanly, 设置的KEY为GetUserName_name_{1}<br/>
那么缓存的key就会生成GetUserName_name_fanly, key 如果设置为GetUserName_id_{0}<br/>
那么缓存的key就会生成GetUserName_id_1<br/>
2. 传递的方法参数是string,int 类型就不需要设置 [CacheKey(1)]
```C#
   [ProtoContract]
   public class UserModel
   {
       [CacheKey(1)]
       public int UserId { get; set; }
       [CacheKey(2)]
       public string Name { get; set; }
       public int Age { get; set; }

   }
````

通过Redis客户端查看Redis数据<br/>
当执行Get时，[InterceptMethod(CachingMethod.Get, Key = "GetUser_id_{0}", CacheSectionType = SectionType.ddlCache, Mode = CacheTargetType.Redis, Time = 480)]
可以通过Redis查询到surging已经成功将数据拦截到了Redis中
```
127.0.0.1:6379> select 1
OK
127.0.0.1:6379[1]> keys *
1) "_ddlCache_GetUser_id_6"
2) "_ddlCache_GetUser_id_2"
```

执行Removes时， [InterceptMethod(CachingMethod.Remove, "GetUser_id_{0}", CacheSectionType = SectionType.ddlCache, Mode = CacheTargetType.Redis)] 
surging删除了Redis缓存
```
127.0.0.1:6379[1]> keys *
1) "_ddlCache_GetUser_id_2"
127.0.0.1:6379[1]>
```

