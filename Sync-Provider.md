`SyncProvider` policy allows attaching
`ICacheNotifier` to a given cache to enable invalidation of cache or cache entry by a pub/sub notifier.



## Notifiers Supported

Notifier Type | Notifier Policy | Interfaces | Description
-|-|-|-
RedisCacheNotifier | [RedisCacheNotifierPolicy](#RedisCacheNotifierPolicy) | `ICacheNotifier` | Redis pub/sub notifier implementation

***
`ICacheNotifier`
NuGet Package Name | Target
-|-
[PubComp.Caching.Core](https://www.nuget.org/packages/PubComp.Caching.Core) | .NET Standard (v2.0)

`RedisCacheNotifier` : `ICacheNotifier`
NuGet Package Name | Target
-|-
[PubComp.Caching.RedisCaching](https://www.nuget.org/packages/PubComp.Caching.RedisCaching) | .NET Standard (v2.0)
[StackExchange.Redis](https://www.nuget.org/packages/StackExchange.Redis) | .NET Standard (v2.0)
[NLog](https://www.nuget.org/packages/NLog) | .NET Standard (v2.0)

***

## Configuration


Can be created programmatically:
~~~csharp
ICacheNotifier syncProvider = new RedisCacheNotifier(
    name: "cacheNotifier", 
    policy: new RedisCacheNotifierPolicy { 
        ConnectionString = "127.0.0.1:6379,serviceName=mymaster"
    });
~~~
or via config file
~~~xml
<configSections>
    <sectionGroup name="PubComp">
        <section name="CacheConfig" type="PubComp.Caching.Core.CacheConfigurationHandler, PubComp.Caching.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null" allowLocation="true" allowDefinition="Everywhere" />
    </sectionGroup>
</configSections>

<PubComp>
    <CacheConfig>
        <add name="cacheNotifier" assembly="PubComp.Caching.RedisCaching" 
            type="PubComp.Caching.RedisCaching.RedisCacheNotifier"
            policy="{'ConnectionString': '127.0.0.1:6379,serviceName=mymaster}" />
    </CacheConfig>
</PubComp>
~~~

> See [Redis Cache Configuration](Redis-ConnectionString#RedisCacheConfiguration) under [Redis ConnectionString](Redis-ConnectionString) page for an example of configuration with `ConnectionName`.

Associate ICacheNotidier to a cache
~~~csharp
//Associates a cache with a notifier
CacheManager.Associate(localCache, syncProvider)
~~~
or via cache policy
~~~csharp
ICache localCache = new InMemoryCache(
    name: "localCache", 
    policy: new InMemoryPolicy {
        SyncProvider = "cacheNotifier", // syncProvider.Name
        ExpirationFromAdd = TimeSpan.FromMinutes(20),
        OnSyncProviderFailure = new InMemoryFallbackPolicy {
            ExpirationFromAdd = TimeSpan.FromSeconds(1)
        }});
~~~

> You can (and should) use the same cache notifier for multiple caches

## Usage

### NotifySyncProvider / NotifySyncProviderAsync
~~~csharp
ICache cache = CacheManager.GetCache("myCache");

// publish invalidation request for a specific cache entry
cache.NotifySyncProvider(key: "Customer:1234", CacheItemActionTypes.Updated);
await cache.NotifySyncProviderAsync(key: "Customer:1234", CacheItemActionTypes.Updated);
~~~

### TryNotifySyncProvider / TryNotifySyncProviderAsync
~~~csharp
ICache cache = CacheManager.GetCache("myCache");

// try publish invalidation request for a specific cache entry
bool result = cache.TryNotifySyncProvider(key: "Customer:1234", CacheItemActionTypes.Updated);
bool result = await cache.TryNotifySyncProviderAsync(key: "Customer:1234", CacheItemActionTypes.Updated
Can be invoked automatically when configured via cache policy:
`LayeredCachePolicy.InvalidateLevel1OnLevel2Upsert`
~~~
## RedisCacheNotifierPolicy

### Redis Converter

Name | Type | Description
-|-|-
`Converter` | `string` | Redis converter: "`json`", "`bson`", "`deflate`" or "`gzip`".<br>`Default` value is "`json`".


### ConnectionName

The recommended way to define Redis server/cluster is to define [Redis ConnectionString](Redis-ConnectionString) and them referance to it by name:
Name | Type | Description
-|-|-
`ConnectionName` | `string` | `RedisConnectionString` name.
> See [Redis ConnectionString](Redis-ConnectionString) page for more details.

### ConnectionString

Alternative for `ConnectionName`

Name | Type | Description
-|-|-
`ConnectionString` | `string` | Connection string to Redis.
`ClusterType` | `string` | Redis ClusterType. Currently supports "`none`" or "`replica`".<br>`Default` value is "`none`".

When `ClusterType` is set to "`replica`", RedisCache will use Redis sentinel monitoring and  will automatically switch servers as needed:


Name | Type | Description
-|-|-
`MonitorPort` | int | Redis sentinel monitoring.<br>`Default` value is `26379`.
`MonitorIntervalMilliseconds` | int | The interval in milliseconds for monitoring the master-replica.<br>`Default` value is `5000`.

> See [RedisClientPolicy](Redis-ConnectionString#RedisClientPolicy) under [Redis ConnectionString](Redis-ConnectionString) page for more details.

## 