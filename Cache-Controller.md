`CacheController` expose `CacheManager` as `WebApi` endpoints.

Route|Description
-|-
[`/api/cache/v1`](#apicachev1)|Gets names and configuration of all registered cache instances
`/api/cache/v1/{cacheName}`|Gets keys of all registered cache items a specific in a named cache instance
`/api/cache/v1/clear/{cacheName}`|Clears all data from a named cache instance
`/api/cache/v1/clear/{cacheName}/{itemKey}`|Clears a specific cache item in a named cache instance by key
`/api/cache/v1/refresh/{cacheName}/{itemKey}`|Refreshes a specific registered cache item in a named cache instance by key


***
NuGet Package Name | Target
-|-
[PubComp.Caching.WebApiExtended] | ASP.NET (v4.6.1)
[PubComp.Caching.WebApiExtended.NETCore] | .NETCore (v2.1)
[NLog](https://www.nuget.org/packages/NLog) | .NET Standard (v2.0)

[PubComp.Caching.WebApiExtended]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended
[PubComp.Caching.WebApiExtended.NETCore]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.NETCore


## Configuration
~~~csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var cacheUtil = new CacheControllerUtil();
        cacheUtil.RegisterAllCaches();
    }
}
~~~

## /api/cache/v1
Gets names and configuration of all registered cache instances.

Parameter | Parameter Type | Data Type | Description
-|-|-|-
`includeConfig` | `query` | `bool?` | Indicates whether to include extra metadata

### GET `/api/cache/v1`
~~~json
[
  "Numbers",
  "MyApp.LocalCacheWithNotifierAndFallback.WithoutInvalidation",
  "MyApp.LocalCacheWithNotifierAndFallback",
  "ScopedNumbers-m",
  "ScopedNumbers",
  "Numbers-m",
  "mongoCache",
  "redisCache",
  "ScopedRedisCache"
]
~~~

### GET `/api/cache/v1?includeConfig=true`
~~~json
[
  {
    "Name": "Numbers",
    "Type": "LayeredCache",
    "IsActive": false,
    "Policy": {
      "InvalidateLevel1OnLevel2Upsert": false,
      "Level1CacheName": "Numbers-m",
      "Level2CacheName": "redisCache"
    }
  },
  {
    "Name": "Numbers-m",
    "Type": "InMemoryCache",
    "IsActive": true,
    "Policy": {
      "SyncProvider": "redisNotifier",
      "SyncProviderIsActive": false,
      "DoNotLock": false,
      "ExpirationFromAdd": "23:59:59"
    }
  },
  {
    "Name": "redisCache",
    "Type": "RedisCache",
    "IsActive": false,
    "Policy": {
      "ConnectionName": "localRedis",
      "ExpirationFromAdd": "00:10:00",
      "UseSlidingExpiration": false,
      "ExpireWithin": "00:10:00"
    }
  }]
~~~
> Restricted details are omited (i.e. connection strings)
