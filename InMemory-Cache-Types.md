`InMemoryCache` is a fast in-proc cache based on `System.Runtime.Caching.ObjectCache`.

Cache Type | Cache Policy | Interfaces | Description
-|-|-|-
InMemoryCache | [InMemoryPolicy](#InMemoryPolicy) | [ICache](Cache-Usage#ICache) | [Mutable](Guidelines#muteable-vs-immutable-cache) local in-proc memory cache
InMemorySerializedCache | [InMemoryPolicy](#InMemoryPolicy) | [ICache](Cache-Usage#ICache) | [Immutable](Guidelines#muteable-vs-immutable-cache) local in-proc memory cache
InMemoryScopedCache | [InMemoryPolicy](#InMemoryPolicy) | [IScopedCache](Scoped-Cache#IScopedCache) | [Mutable](Guidelines#muteable-vs-immutable-cache) scoped local in-proc memory cache

***

NuGet Package Name | Target
-|-
[PubComp.Caching.SystemRuntime](https://www.nuget.org/packages/PubComp.Caching.SystemRuntime) | .NET Standard (v2.0)

## Cache Configuration

Can be created programmatically:
~~~csharp
ICache localCache = new InMemoryCache(
    name: "localCache", 
    policy: new InMemoryPolicy {
        SyncProvider ="redisNotifier",
        ExpirationFromAdd = TimeSpan.FromMinutes(20),
        OnSyncProviderFailure = new InMemoryFallbackPolicy {
            ExpirationFromAdd = TimeSpan.FromSeconds(1)
        }});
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
        <add name="localCache" 
         assembly="PubComp.Caching.SystemRuntime" 
             type="PubComp.Caching.SystemRuntime.InMemoryCache"
           policy="{'ExpirationFromAdd':'01:00:00'}" />

        <add name="localCacheLRU" 
         assembly="PubComp.Caching.SystemRuntime" 
             type="PubComp.Caching.SystemRuntime.InMemoryCache"
           policy="{'SlidingExpiration':'00:15:00'}" />
        <!-- policy="{&quot;ExpirationFromAdd&quot;:&quot;'01:00:00&quot;}" would work too -->
    </CacheConfig>
</PubComp>
~~~

## InMemoryPolicy

### Expiration
Name | Type | Description
-|-|-
`AbsoluteExpiration` | `DateTimeOffset?` | Indicates whether a cache entry should be evicted at a specified time.
`ExpirationFromAdd` | `TimeSpan?` | Indicates whether a cache entry should be evicted within a given span of time since its addition.
`SlidingExpiration` | `TimeSpan?` | A span of time within which a cache entry must be accessed before the cache entry is evicted from the cache.
> Only **ONE** of the above options can be defined per cache.

### Concurrency
For a given key, a locking mechanism is used to prevent, on cache misses, concurrent calls to the same getter.

Name | Type | Description
-|-|-
`DoNotLock` | `bool` | Indicates whether or not to lock on cache misses before calling underlying getter. <br>`Default` value is `false`, which indicates lock will be used.
`NumberOfLocks` | `ushort?` | Indicates how many different locks to use for enabling concurrent calls, for different keys in this specific cache. <br> * *Relevant only if* `DoNotLock` *was not set to* `true`. <br>`Default` value is `50`
`LockTimeoutMilliseconds` | `int?` | Optional timeout for concurrency lock. <br>`Default` value is `null`/undefined.
`DoThrowExceptionOnTimeout` | `bool?` | Enables using `LockTimeoutMilliseconds` without exceptions.<br>`Default` value is `true`.

> If defined, `PubComp.Caching.Core.Exceptions.CacheLockException` will be thrown in case of timeout.

### Distributed
Name | Type | Description
-|-|-
[SyncProvider](SyncProvider) | `string` | Notifications provider name. <br>`Default` value is `null`/undefined.
[OnSyncProviderFailure](SyncProvider#OnSyncProviderFailure) | [`ImMemoryFallbackPolicy`](#Expiration) | If set, override expiration policy in case where the sync provider is down <br>`Default` value is `null`/undefined.

> `InMemoryExpirationPolicy` contains the same options as listed under [Expiration](#Expiration) category above. 
<br>(i.e. `AbsoluteExpiration` / `ExpirationFromAdd` / `SlidingExpiration`)
