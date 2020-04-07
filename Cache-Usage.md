All cache types implement `ICache` while most of them also implement `ICacheV2`

## `ICache`

~~~csharp
ICache myModelCache = new InMemoryCache(name: "MyApp:MyModel:v1", slidingExpiration: TimeSpan.FromMinutes(2));
CacheManager.SetCache("MyModel", myModelCache);
~~~

### Name
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

// Get cache internal name (i.e. "MyApp:MyModel:v1")
string cacheName = cache.Name;
~~~

### Set / SetAsync
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

var valueToCache = new MyModel { Id = 1234 };

// Add or update cache entry
cache.Set<MyModel>(key: "Customer:1234", value: valueToCache);

// async
await cache.SetAsync<MyModel>(key: "Customer:1234", value: dataToCache);
~~~

### TryGet / TryGetAsync
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

// Get cache entry if exists
bool wasFound = cache.TryGet<MyModel>(key: "Customer:1234", out MyModel cachedValue);

// async: TryGetResult<TValue> { bool WasFound, TValue value }
TryGetResult<MyModel> result = await cache.TryGetAsync<MyModel>(key: "Customer:1234");
~~~

### Get / GetAsync (GetOrAdd)
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

MyModel cachedValue;

// Func<TValue> getter will be invoked only on cache miss
cachedValue = cache.Get<MyModel>(key: "Customer:1234", getter: () => Customer.Get(1234));

// async: Func<Task<TValue>> getter will be invoked only on cache miss
cachedValue = await cache.GetAsync<MyModel>(key: "Customer:1234",
                                         getter: async () => await Customer.Get(1234));

// Behind the scene:
if (!cache.TryGet<MyModel>("Customer:1234", out cachedValue))
{
    MyModel value = Customer.Get(1234);
    cache.Set("Customer:1234", value);
    cachedValue = value;
}
~~~

### Clear / ClearAsync
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

// Remove specific entry from cache
cache.Clear(key: "Customer:1234");

// async: Remove specific entry from cache
await cache.ClearAsync(key: "Customer:1234");
~~~

### ClearAll / ClearAllAsync
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

// Remove all entries from cache
cache.ClearAll();

// async: Remove all entries from cache
await cache.ClearAllAsync();
~~~

## CacheExtensions - ICache Extensions
### IsUseable
~~~csharp
ICache cache = CacheManager.GetCache("myCache");

// Checks cache provider's state (i.e. redis connection state)
// Used in AOP to avoid excpetions when provider is down
bool isUseable = cache.IsUseable();
~~~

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
bool result = await cache.TryNotifySyncProviderAsync(key: "Customer:1234", CacheItemActionTypes.Updated);
~~~
## `ICacheV2 : ICache`

Most PubComp.Caching cache types implements ICacheV2 which extend ICache with:
~~~csharp
ICacheV2 cacheV2 = (CacheManager.GetCache("MyModel")) as ICacheV2 
    ?? throw new ApplicationException($"Cache MyModel does not implement ICacheV2");
~~~

### IsActive
~~~csharp
// Checks cache provider's state (i.e. redis connection state)
// Can be invoked by ICache.IsUseable extension for simplicity (ICache -> ICacheV2)
bool isActive = cache.IsActive;
~~~

### GetDetails
Based on the cache type, retrieves cache details while excluding restricted properties like connection string.

~~~csharp
// Dynamic object based on cache type { SyncProvider, ExpirationPolicy, ...}
// Used by CacheController for verification.
object cacheDetails = cache.GetDetails();
~~~
