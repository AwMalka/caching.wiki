`IScopedCache` **extendes** [`ICache`](Cache-Usage#icache) by adding [CacheDirectives](Cache-Directives) support.

Where [`ICache`](Cache-Usage#icache) stores 
~~~js
{
    "Key": "key", // string
    "Value": 123  // Object
}
~~~

IScopedCache extend that with `ValueTimestamp`
~~~js
{
    "Key": "key", // string
    "Value": 123, // Object
    "ValueTimestamp": "2020-05-02T04:58:17.554211+00:00" // DateTimeOffset
}
~~~
> ValueTimestamp should represent value timestamp, not cache entry

so GetScoped/TryGetScoped will return `ScopedValue<TValue>` opposed to Get/TryGet which returns `TValue`
~~~csharp
namespace PubComp.Caching.Core
{
    public class ScopedValue<TValue>
    {
        public TValue Value { get; set; }
        public DateTimeOffset ValueTimestamp { get; set; }
    }
}
~~~

## `IScopedCache`
~~~csharp
IScopedCache myModelScopedCache = new InMemoryScopedCache(name: "MyApp:MyModel:v1", slidingExpiration: TimeSpan.FromMinutes(2));
CacheManager.SetCache("MyModel", myModelScopedCache);
~~~


> `IScopedCache` cache support all `ICache` features including AOP `Cache` and `CacheList`
~~~csharp
ICache       scopedCache1 = CacheManager.GetCache("MyModel");
IScopedCache scopedCache2 = CacheManager.GetScopedCache("MyModel");

(IScopedCache)scopedCache1 == scopedCache2
~~~

## Scopes
Each operation outcome is verified against `CacheDirectives.CurrentScope`

~~~csharp
// Get from cache if exists AND value was retrieved from main datasource in the last 20 miliseconds, otherwise, call getter
using (CacheDirectives.SetScope(CacheMethod.GetOrSet,
         minimumValueTimestamp: DateTimeOffset.UtcNow.AddMilliseconds(-20)))
{
    // First time so value will be fetched from dbContext and stored in cache
    value = Repository.Get("xyz");
    
    // already in cache so value will be fetched from cache
    value = Repository.Get("xyz");

    // value will be fetched from dbContext as DateTime.Now - valueTimestamp > 20ms
    Thread.Sleep(20);
    value = Repository.Get("xyz");
}

Class Repository
{
    [Cache("MyModelScopedCache")]
    MyModel Get(string productId)
    {
        return dbContext.Get(productId);
    }
}
~~~

> `CurrentScope` is using `AsyncLocal<ImmutableStack<DisposableScopedContext>>` so it is thread safe and support nested scopes

> more examples under: `Core.UnitTests.ScopedCacheInterfaceTests.cs`


### SetScoped / SetScopedAsync
~~~csharp
IScopedCache scopedCache = CacheManager.GetScopedCache("MyModel");

var valueTimestamp = DateTimeOffset.NowUtc;
var valueToCache = new MyModel { Id = 1234 };

// Add or update cache entry
CacheMethodTaken cacheMethodTaken = cache.SetScoped<MyModel>(
    key: "Customer:1234", 
    value: valueToCache,
    valueTimestamp: valueTimestamp);

// async
CacheMethodTaken cacheMethodTaken = await cache.SetScopedAsync<MyModel>(
    key: "Customer:1234", 
    value: valueToCache,
    valueTimestamp: valueTimestamp);
~~~

> Action taken depends on `CacheDirectives.CurrentScope.Method.`**HasFlag**`(CacheMethod.Set)`:

CacheDirectives.CurrentScope.Method|CacheMethodOutcome|Remarks
-|-|-
`Set`, `GetOrSet` | `CacheMethodTaken.`**`Set`** | will insert / update cache entry
`None`, `Get` | `CacheMethodTaken.`**`None`** | will skip cache operation


### TryGetScoped / TryGetScopedAsync
~~~csharp
IScopedCache scopedCache = CacheManager.GetScopedCache("MyModel");

// Get cache entry if exists
CacheMethodTaken cacheMethodTaken = scopedCache.TryGetScoped<MyModel>(key: "Customer:1234", out ScopedValue<MyModel> cachedValue);

// async
TryGetScopedResult<MyModel> result = await cache.TryGetAsync<MyModel>(key: "Customer:1234");
~~~

> Action taken depends on `CacheDirectives.CurrentScope.Method.`**HasFlag**`(CacheMethod.Get)`:

CacheDirectives.CurrentScope.Method|CacheMethodOutcome|Remarks
-|-|-
`Get`, `GetOrSet` | `CacheMethodTaken.`**`Get`** / `CacheMethodTaken.`**`GetMiss`** | will try to retrieve cache entry
`None`, `Set` | `CacheMethodTaken.`**`None`** | will skip cache operation

### GetScoped / GetScopedAsync (GetOrAdd)
~~~csharp
ICache cache = CacheManager.GetCache("MyModel");

MyModel cachedValue;
var valueTimestamp = DateTimeOffset.UtcNow;

// Func<TValue> getter will be invoked only on cache miss
cachedValue = cache.GetScoped<MyModel>(
    key: "Customer:1234", 
    getter: () => new ScopedValue<MyModel>(Customer.Get(1234), valueTimestamp);

// async: Func<Task<TValue>> getter will be invoked only on cache miss
cachedValue = await cache.GetScopedAsync<MyModel>(
    key: "Customer:1234",
    getter: async () => new ScopedValue<MyModel>(await Customer.Get(1234), valueTimestamp));
~~~

> Actions taken depends on `CacheDirectives.CurrentScope.Method.`**HasFlag**`(CacheMethod.GetOrSet)`
