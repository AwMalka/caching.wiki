`LayeredCache` is a hybrid cache meant for combining the strengths of both local and shared caches.

Cache Type | Cache Policy | Interfaces
-|-|-
LayeredCache | [LayeredCachePolicy](#LayeredCachePolicy) | [ICache](Cache-Usage#ICache)
LayeredScopedCache | [LayeredScopedCachePolicy](#LayeredScopedCachePolicy) | [IScopedCache](Scoped-Cache#IScopedCache)

***

NuGet Package Name | Target
-|-
[PubComp.Caching.Core](https://www.nuget.org/packages/PubComp.Caching.Core) | .NET Standard (v2.0)

## Configuration

Can be created programmatically:
~~~csharp
ICache level1Cache = new InMemoryCache(
    name: "localFastestCache", 
    policy: new InMemoryPolicy {
        SyncProvider ="redisNotifier",
        ExpirationFromAdd = TimeSpan.FromMinutes(20),
        OnSyncProviderFailure = new InMemoryFallbackPolicy {
            ExpirationFromAdd = TimeSpan.FromSeconds(1)
        }});
ICache level2Cache = new RedisCache(
    name: "sharedFastLRUCache", 
    policy: new RedisCachePolicy { 
        ConnectionString = "127.0.0.1:6379,serviceName=mymaster",
        SlidingExpiration = TimeSpan.FromMinutes(15)
    });

ICache layeredCache = new LayeredCache(
    name: "hybridCache",
    level1: level1Cache,
    level2: level2Cache);

// or via registered name
CacheManager.SetCache("localFastestCache", level1Cache);
CacheManager.SetCache("sharedFastLRUCache", level2Cache);

ICache layeredCache = new LayeredCache(
    name: "hybridCache",
    policy: new LayeredCachePolicy {
        Level1CacheName = "localFastestCache",
        Level2CacheName = "sharedFastLRUCache",
        InvalidateLevel1OnLevel2Upsert = true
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
        <!-- Level1 Local Cache -->
        <add name="localFastestCache" 
         assembly="PubComp.Caching.SystemRuntime" 
             type="PubComp.Caching.SystemRuntime.InMemoryCache"
           policy="{'ExpirationFromAdd':'00:20:00'}" />
        <!-- Level2 Local Cache -->
        <add name="sharedFastLRUCache" assembly="PubComp.Caching.RedisCaching" 
             type="PubComp.Caching.RedisCaching.RedisCache"
           policy="{'ConnectionString': '127.0.0.1:6379,serviceName=mymaster', 'SlidingExpiration':'00:15:00'}" />

        <!-- Layered Hybrid Cache -->
        <add name="hybridCache" assembly="PubComp.Caching.Core" 
             type="LayeredCache" 
             policy="{'Level1CacheName':'localFastestCache', 'Level2CacheName':'sharedFastLRUCache'}" />
    </CacheConfig>
</PubComp>
~~~

## LayeredCachePolicy

Name | Type | Description
-|-|-
`Level1CacheName` | `string` | Local cache registered name
`Level2CacheName` | `string` | Shared cache registered name
`InvalidateLevel1OnLevel2Upsert` | `bool` | Indicates whether to automatically invalidate level1 on other instances when level2.set is invoked.<br>`Default` value is `false`

> Referenced caches must implement [ICache](Cache-Usage#ICache) or [IScopedCache](Scoped-Cache#IScopedCache)

## LayeredScopedCachePolicy
Name | Type | Description
-|-|-
`Level1CacheName` | `string` | Local **scoped** cache registered name
`Level2CacheName` | `string` | Shared **scoped** cache registered name
`InvalidateLevel1OnLevel2Upsert` | `bool` | Indicates whether to automatically invalidate level1 on other instances when level2.set is invoked.<br>`Default` value is `false`

> Referenced caches must implement [IScopedCache](Scoped-Cache#IScopedCache)