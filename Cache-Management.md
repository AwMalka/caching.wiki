`PubComp.Caching.Core.CacheManager` is the main manager class to handle all the named caches, connectionStrings and notifiers.
It's a singleton instance wrapped around CacheManagerInternals.

## PubComp.Caching NuGet Packages
Package Name | Target
-|-
[PubComp.Caching.Core] | .NET Standard (v2.0)
[PubComp.Caching.Core]: https://www.nuget.org/packages/PubComp.Caching.Core

## Cache Configuration API

### Cache Registration

Simple registration:

~~~csharp
void ApplicationInitialization()
{
    ICache myModelCache = new InMemoryCache(name: "MyApp:MyModel:v1", 
                                        slidingExpiration: TimeSpan.FromMinutes(2));
    CacheManager.SetCache("MyModel", myModelCache);
}

MyModel Get(string id)
{
    var cache = CacheManager.GetCache("MyModel");
    // ...
}
~~~

Registration with partitioning:
- redis server by customer country due to regulation
~~~csharp
void ApplicationInitialization()
{
    ICache generalCache = new RedisCache("MyApp:MyModel:v1", new RedisCachePolicy
                        {
                            ConnectionName = "redisCloudServer",
                            SlidingExpiration = TimeSpan.FromHours(1)
                        });
    ICache chinaCache = new RedisCache("MyApp:MyModel:v1", new RedisCachePolicy
                        {
                            ConnectionName = "redisChinaServer",
                            SlidingExpiration = TimeSpan.FromHours(1)
                        });

    CacheManager.SetCache("MyModel_*",     generalCache);
    CacheManager.SetCache("MyModel_China", chinaCache);
}

MyModel Get(string id, string country)
{
    ICache cache = CacheManager.GetCache("MyModel_" + customerTier);
    // when customerTier == "china" then cache = chinaCache
    //                              else cache = generalCache
}
~~~
- persisted vs non-persisted cache by namespace/model/flow
~~~csharp
void ApplicationInitialization()
{
    ICache generalCache = new InMemoryCache(name: "MyApp:v1", 
                                        slidingExpiration: TimeSpan.FromMinutes(2));
    ICache customersCache = new RedisCache("MyApp:Customer:v1", new RedisCachePolicy
                        {
                            ConnectionName = "redisServer",
                            SlidingExpiration = TimeSpan.FromHours(1)
                        });
    ICache ordersCache = new RedisCache("MyApp:Order:v1", new RedisCachePolicy
                        {
                            ConnectionName = "redisPersistedServer",
                            SlidingExpiration = TimeSpan.FromHours(1)
                        });

    CacheManager.SetCache("MyApp.*", generalCache);
    CacheManager.SetCache(typeof(MyApp.Model.Customer).FullName, customersCache);
    CacheManager.SetCache("MyApp.Model.Order",   ordersCache);
}

MyModel Get(string id, string customerTier)
{
    ICache customersCache   = CacheManager.GetCache<MyApp.Model.Customer>();
    ICache ordersCache      = CacheManager.GetCache<MyApp.Model.Order>();
    ICache generalCache     = CacheManager.GetCache<MyApp.Model.Product>();
}
~~~

Registration via config file (`System.Configuration.ConfigurationManager`):

~~~xml
<configSections>
    <sectionGroup name="PubComp">
        <section name="CacheConfig"
            allowLocation="true"
            allowDefinition="Everywhere"
            type="PubComp.Caching.Core.CacheConfigurationHandler, PubComp.Caching.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" />
    </sectionGroup>
</configSections>

<PubComp>
    <CacheConfig>
        <add name="redisServer1" 
            assembly="PubComp.Caching.RedisCaching" type="RedisConnectionString" 
            connectionString="127.0.0.1:6379,serviceName=mymaster" />
        <add name="redisServer2" 
            assembly="PubComp.Caching.RedisCaching" type="RedisConnectionString" 
            connectionString="127.0.0.2:6379,serviceName=mymaster" />

        <add name="MyApp:MyModel:v1*" assembly="PubComp.Caching.RedisCaching" 
            type="PubComp.Caching.RedisCaching.RedisCache"
            policy="{'ConnectionName': 'redisServer1', 'SlidingExpiration':'00:15:00'}" />
        <add name="MyApp:MyModel:v1:VIP" assembly="PubComp.Caching.RedisCaching" 
            type="PubComp.Caching.RedisCaching.RedisCache"
            policy="{'ConnectionName': 'redisServer2', 'SlidingExpiration':'00:15:00'}" />
        <!--  policy="{&quot;ExpirationFromAdd&quot;:&quot;'01:00:00&quot;}" would work too -->
    </CacheConfig>
</PubComp>
~~~

✔️ .NetStandard's `Microsoft.Extensions.Configuration` is also supported


Remove registration:
~~~csharp
// Removes a cache registration with a given name / prefix*.
CacheManager.RemoveCache("MyModel*");

// Removes all cache registrations with any given name.
CacheManager.RemoveAllCaches();
~~~

### Connection Strings Registration

Registration:
~~~csharp
ICacheConnectionString redisServer1 = new RedisConnectionString(
                name: "redisServer1",
                connectionString: "127.0.0.1:6379,serviceName=mymaster",
/*optional*/    new RedisClientPolicy { MonitorPort = 26379, ... });

CacheManager.SetConnectionString("redisServer1", redisServer1);
~~~

Remove registration:
~~~csharp
// Removes a connection string registration with a given name.
CacheManager.RemoveConnectionString("redisServer1");

// Removes all connection strings with any given name.
CacheManager.RemoveAllConnectionStrings();
~~~

### Notifier Registration

Registration:
~~~csharp
ICacheNotifier cacheNotifier = new RedisCacheNotifier(
                name: "invalidationNotifier",
                policy: new RedisCacheNotifierPolicy 
                        {
                           ConnectionName = "redisServer1"
                        });

CacheManager.SetNotifier("invalidationNotifier", cacheNotifier);
~~~

Remove registration:
~~~csharp
// Removes a notifier registration with a given name.
CacheManager.RemoveNotifier("invalidationNotifier");

// Removes all notifier registrations with any given name.
CacheManager.RemoveAllNotifiers();
~~~

## Cache Access API

### Retrieve Registered Cache
~~~csharp
namespace MyApp.BL
{
    public class MyClass
    {
        public void MyMethod()
        {
            // Gets a list of all cache names
            IEnumerable<string> registeredCacheNames = CacheManager.GetCacheNames();

            // Gets a cache by name
            // "MyApp.Flow:ActiveUsers" / "MyApp.Flow:*" / "MyApp.*" / "*"
            ICache _ = CacheManager.GetCache("MyApp.Flow:ActiveUsers");

            // Gets a cache instance using full name of calling method's class
            // "MyApp.BL.MyClass" / "MyApp.BL.*" / "MyApp.*" / "*"
            ICache _ = CacheManager.GetCurrentClassCache();

            // Gets a scoped cache instance using full name of given class
            // "MyApp.Model.Customer" / "MyApp.Model.*" / "MyApp.*" / "*"
            ICache _ = CacheManager.GetCache<MyApp.Model.Customer>();
            ICache _ = CacheManager.GetCache(typeof(MyApp.Model.Customer));
        }
    }
}
~~~