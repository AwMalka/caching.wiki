`RedisCache` is a shared cache implementation using Redis, based on `StackExchange.Redis`.

Cache Type | Cache Policy | Interfaces | Description
-|-|-|-
RedisCache | [RedisCachePolicy](#RedisCachePolicy) | [ICache](Cache-Usage#ICache) | [Immutable](Guidelines#muteable-vs-immutable-cache) shared cache 
RedisScopedCache | [RedisCachePolicy](#RedisCachePolicy) | [IScopedCache](Scoped-Cache#IScopedCache) | [Immutable](Guidelines#muteable-vs-immutable-cache) shared scoped cache

***

NuGet Package Name | Target
-|-
[PubComp.Caching.RedisCaching](https://www.nuget.org/packages/PubComp.Caching.RedisCaching) | .NET Standard (v2.0)
[StackExchange.Redis](https://www.nuget.org/packages/StackExchange.Redis) | .NET Standard (v2.0)
[NLog](https://www.nuget.org/packages/NLog) | .NET Standard (v2.0)

## Configuration


Can be created programmatically:
~~~csharp
ICache sharedLRUCache = new RedisCache(
    name: "sharedLRUCache", 
    policy: new RedisCachePolicy { 
        ConnectionString = "127.0.0.1:6379,serviceName=mymaster",
        SlidingExpiration = TimeSpan.FromMinutes(15)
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
        <add name="sharedLRUCache" assembly="PubComp.Caching.RedisCaching" 
            type="PubComp.Caching.RedisCaching.RedisCache"
            policy="{'ConnectionString': '127.0.0.1:6379,serviceName=mymaster', 'SlidingExpiration':'00:15:00'}" />
    </CacheConfig>
</PubComp>
~~~

> See [Redis Cache Configuration](Redis-ConnectionString#RedisCacheConfiguration) under [Redis ConnectionString](Redis-ConnectionString) page for an example of configuration with `ConnectionName`.

## RedisCachePolicy

### Expiration
Name | Type | Description
-|-|-
`AbsoluteExpiration` | `DateTimeOffset?` | Indicates whether a cache entry should be evicted at a specified time.
`ExpirationFromAdd` | `TimeSpan?` | Indicates whether a cache entry should be evicted within a given span of time since its addition.
`SlidingExpiration` | `TimeSpan?` | A span of time within which a cache entry must be accessed before the cache entry is evicted from the cache.
> Only **ONE** of the above options can be defined per cache.

### Redis

Name | Type | Description
-|-|-
`Converter` | `string` | Redis converter. Currently supports "`json`", "`bson`", "`deflate`" or "`gzip`".<br>`Default` value is "`json`".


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
