NuGet Package Name | Target
-|-
[PubComp.Caching.AopCaching](https://www.nuget.org/packages/PubComp.Caching.AopCaching) | .NET Standard (v2.0)
[PubComp.Caching.Core](https://www.nuget.org/packages/PubComp.Caching.Core) | .NET Standard (v2.0)
PostSharp (>= 6.0.28) | .NET Standard (v2.0)

Using AOP (Aspect Oriented Programming), you can easily wrap a method with a lazy-loading cache:

~~~csharp
[Cache("localCache")]
private List<Item> MethodToCache()
{
    // data retrieval goes here
}
~~~

> both `ICache` and `IScopedCache` cache types are supported

The return value will be cached under a unique key, built from the class' full name (namespace and name), the method name, the parameter types and the parameter value.

so that the following methods will not have the same key:

~~~csharp
[Cache("localCache")]
private List<Item> MethodToCache(string x)
{
    // data retrieval goes here
}

[Cache("localCache")]
private List<Item> MethodToCache(int x)
{
    // data retrieval goes here
}

[Cache("localCache")]
private List<Item> MethodToCache(byte x)
{
    // data retrieval goes here
}
~~~

## Getting The Key
You can get the key used by the `Cache` aspect (`CacheAttribute`), in order to enable manual clearing of the data like so:

~~~csharp
var key = CacheKey.GetKey(() => service.MethodToCache("parameterValue"));
~~~

and then clear as usual:

~~~csharp
CacheManager.GetCache("localCache").Clear(key);
~~~

## Caching Multiple Items By Key
You can use the `CacheList` aspect (`CacheListAttribute`) to cache data item by item. When using this way, the underlaying method (e.g. DB access) is called only for keys missing in the cache (and only if any are missing).

Example:

~~~csharp
// Both IDs parameter and return type have to be of type IList<>
[CacheList(typeof(MockDataKeyConverter))]
public IList<MockData> GetItems(IList<string> keys)
{
    using (var context = new MyDbContext())
    {
        return content.MyData.Where(d => keys.Contains(d.Id)).ToList();
    }
}

// Example data type
public class MockData
{
    public string Id { get; set; }
    public string Value { get; set; }
}

// This class enables the aspect, given a result what its key (ID) is
public class MockDataKeyConverter : IDataKeyConverter<string, MockData>
{
    public string GetKey(MockData data)
    {
        return data.Id;
    }
}
~~~

If the keys are not the first parameter of the method, use keyParameterNumber to instruct the aspect which parameter to use (0-based):

~~~csharp
[CacheList(typeof(MockDataKeyConverter), keyParameterNumber = 1)]
public IList<MockData> GetItems(string parameter0, IList<string> keys)
{
    using (var context = new MyDbContext())
    {
        return content.MyData.Where(d => keys.Contains(d.Id)).ToList();
    }
}
~~~

## Ignoring Specific Parameters
You can instruct the aspects (`Cache` and `CacheList`) to ignore a specific parameter when generating the cache-key using the `DoNotIncludeInCacheKey` attribute (`DoNotIncludeInCacheKeyAttribute`):

~~~csharp
[Cache]
public string MethodToCache1(int id, [DoNotIncludeInCacheKey]object obj)
{
}
~~~
