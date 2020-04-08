`InMemoryCache` is a fast in-proc cache based on `System.Runtime.Caching.ObjectCache`.

Cache Type | Cache Policy | Interfaces | Description
-|-|-|-
InMemoryCache | [InMemoryPolicy](#InMemoryPolicy) | [ICache](Cache-Usage#ICache) | Mutable local in-memory cache
InMemorySerializedCache | [InMemoryPolicy](#InMemoryPolicy) | [ICache](Cache-Usage#ICache) | Immutable local in-memory cache
InMemoryScopedCache | [InMemoryPolicy](#InMemoryPolicy) | [IScopedCache](Scoped-Cache#IScopedCache) | Mutable scoped local in-memory cache
> `IScopedCache` : `ICache`

***

NuGet Package Name | Target
-|-
[PubComp.Caching.SystemRuntime](https://www.nuget.org/packages/PubComp.Caching.SystemRuntime) | .NET Standard (v2.0)

## InMemoryPolicy

### Expiration
Name | Type | Description
-|-|-
`AbsoluteExpiration` | `DateTimeOffset?` | Indicates whether a cache entry should be evicted at a specified time.
`ExpirationFromAdd` | `TimeSpan?` | Indicates whether a cache entry should be evicted within a given span of time since its addition.
`SlidingExpiration` | `TimeSpan?` | A span of time within which a cache entry must be accessed before the cache entry is evicted from the cache.
> Only **ONE** of the above options can be defined

### Concurrency
Name | Type | Description
-|-|-
`DoNotLock` | `bool` | Whether or not to lock on cache misses before calling underlying getter. <br>`Default` value is `false`, which indicates lock will be used.
`NumberOfLocks` | `ushort?` | For a given key, a locking mechanism is used to prevent, on cache misses, concurrent calls to the same getter. <br> This parameter enables defining how many different locks to use for enabling concurrent calls, for different keys in this specific cache. <br> * *Relevant only if* `DoNotLock` *was not set to* `true`. <br>`Default` value is `50`
`LockTimeoutMilliseconds` | `int?` | If set, used as a timeout for concurrency lock. <br>If not set, no timeout will be used.<br>* `PubComp.Caching.Core.Exceptions.CacheLockException` will be throw in case of timeout. <br> `Default` value is `null`/undefined.
`DoThrowExceptionOnTimeout` | `bool?` | Enables using `LockTimeoutMilliseconds` without exceptions. <br> `Default` value is `true`.

### Distributed
Name | Type | Description
-|-|-
[SyncProvider](SyncProvider) | `string` | Notifications provider name. <br>`Default` value is `null`/undefined.
OnSyncProviderFailure | `ImMemoryFallbackPolicy` | If set, override expiration policy in case where the sync provider is down <br>`Default` value is `null`/undefined.

> `InMemoryExpirationPolicy` contains the same options as listed under [Expiration](#Expiration) category above. 
<br>(i.e. `AbsoluteExpiration` / `ExpirationFromAdd` / `SlidingExpiration`)
