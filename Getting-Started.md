[PubComp.Caching.Core]: https://www.nuget.org/packages/PubComp.Caching.Core
[PubComp.Caching.AopCaching]: https://www.nuget.org/packages/PubComp.Caching.AopCaching
[PubComp.Caching.SystemRuntime]: https://www.nuget.org/packages/PubComp.Caching.SystemRuntime
[PubComp.Caching.RedisCaching]: https://www.nuget.org/packages/PubComp.Caching.RedisCaching
[PubComp.Caching.MongoDbCaching]: https://www.nuget.org/packages/PubComp.Caching.MongoDbCaching
[PubComp.Caching.WebApiExtended]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended
[PubComp.Caching.WebApiExtended.Swashbuckle]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.Swashbuckle
[PubComp.Caching.WebApiExtended.NETCore]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.NETCore
[PubComp.Caching.WebApiExtended.NETCore.Swashbuckle]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.NETCore.Swashbuckle

# The Basics

## Basic Configuration

A cache can be created programmatically:

~~~csharp
ICache localCache = new InMemoryCache("localCache", slidingExpiration: TimeSpan.FromMinutes(2));
CacheManager.SetCache("localCache", localCache);
~~~

or via config file (`System.Configuration.ConfigurationManager`):

~~~xml
  <configSections>
    <sectionGroup name="PubComp">
      <section
        name="CacheConfig"
        type="PubComp.Caching.Core.CacheConfigurationHandler, PubComp.Caching.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"
        allowLocation="true"
        allowDefinition="Everywhere"
      />
    </sectionGroup>
  </configSections>
  
  <PubComp>
    <CacheConfig>
      <!-- Each cache type can have various policies e.g. ExpirationFromAdd, SlidingExpiration -->
      <!-- You can create your own cache type, just direct the config to your assembly and class -->
      <add  name="localCache" assembly="PubComp.Caching.SystemRuntime" 
            type="PubComp.Caching.SystemRuntime.InMemoryCache"
            policy="{'ExpirationFromAdd':'01:00:00'}" />
      <add name="distributedCacheLRU" assembly="PubComp.Caching.RedisCaching" 
            type="PubComp.Caching.RedisCaching.RedisCache"
            policy="{'SlidingExpiration':'00:15:00'}" />
      <!--  policy="{&quot;ExpirationFromAdd&quot;:&quot;'01:00:00&quot;}" would work too -->
    </CacheConfig>
  </PubComp>
~~~

✔️ .NetStandard's `Microsoft.Extensions.Configuration` is also supported

## Using A Defined Cache

You can request a cache, by name, from the `CacheManager`:
~~~csharp
ICache cache = CacheManager.GetCache("localCache");
~~~

or via AOP ([PubComp.Caching.AopCaching]):
~~~csharp
[Cache("localCache")]
private List<Item> MethodToCache()
{
    // data retrieval goes here
}
~~~
❕ When using AOP, the aspect only requests the cache from CacheManager once, for optimization, therefore changing the registeration of the cache (using SetCache won't have an effect later on).

## Basic Usage

### Using ICache interface:

~~~csharp
ICache cache = CacheManager.GetCache("myCache");
// or ICache cache = new InMemoryCache("myCache", new InMemoryCachePolicy());

// TryGet & Set
MyData data;
if (!cache.TryGet("myKey", out data))
{
    data = FallbackMethodToRun();
    cache.Set("myKey", data);
}

// GetOrSet (same as above, but in one line)
MyData data2 = cache.Get("myKey2", () => FallbackMethodToRun());
~~~

### Using AOP Wrapper:

~~~csharp
[Cache("myCache")]
MyData AMethodThatNeedsCaching(string parameter1, int parameter2)
{
    // Some long running operation
}
~~~
calling the above method (e.g. with parameter values "one", 2) will be equivalent to calling a non aspect declared methid with:
~~~csharp
var key = "{\"ClassName\":\"MyNameSpace.MyClassName\",\"MethodName\":\"MyMethod\",\"ParameterTypeNames\":[\"System.String\",\"System.Int32\"],\"ParmaterValues\":[\"one\",2]}\";\"System.Int32\"],\"ParmaterValues\":[\"one\",2]}";
MyData result = myCache.Get(key, () => MyMethod("one", 2));
~~~

### Clear Items
You can clear a specific item from the cache:
~~~csharp
myCache.Clear("myKey");
~~~
or clear the entire cache (all items):
~~~csharp
myCache.ClearAll();
~~~

If you have multiple caches, clearing one will NOT affect the other e.g.
~~~csharp
ICache cache1 = new InMemoryCache("myLocalCache", new InMemoryPolicy());
ICache cache2 = new InMemoryCache("myLocalCache", new InMemoryPolicy());

cache1.ClearAll(); // Only cache1 is cleared
~~~

## PubComp.Caching NuGet Packages

### .NET Standard (v2.0)
Package Name | Main Features
-|-|-
[PubComp.Caching.Core] | Shared Interfaces, CacheManager, LayeredCache, LayeredScoped, ...
[PubComp.Caching.AopCaching] | AOP Wrappers
[PubComp.Caching.SystemRuntime] | InMemoryCache, ...
[PubComp.Caching.RedisCaching] | RedisCache, ...
[PubComp.Caching.MongoDbCaching] | MongoDbCache, ...

### ASP.NET (v4.6.1)
Package Name | Main Features
-|-|-
[PubComp.Caching.WebApiExtended] | CacheController, ...
[PubComp.Caching.WebApiExtended.Swashbuckle] | Swagger Support

### .NETCore (v2.1)
Package Name | Main Features
-|-|-
[PubComp.Caching.WebApiExtended.NETCore] | CacheController, ...
[PubComp.Caching.WebApiExtended.NETCore.Swashbuckle] | Swagger Support
