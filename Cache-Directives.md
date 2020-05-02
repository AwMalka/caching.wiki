Cache for microservices architectures:
> Different business flow = different acceptance criteria

![](MicroServices.jpg?nc)

By using [`IScopedCache`](Scoped-Cache) caches which adds `ValueTimestamp` to cache entries, you can support different invalidation policies per business flow via `CacheDirectvies`.

This allows you to create single entry point which serves unlimited business flows each with it's own different minimum acceptance criterias.

## Configuration

~~~csharp
// 1. Register IScopedCache cache
IScopedCache myModelCache = new InMemoryScopedCache(name: "MyApp:MyModel:v1", slidingExpiration: TimeSpan.FromMinutes(2));
CacheManager.SetCache("MyModelCache", myModelCache);

// 2.1. Decorate endpoint with CacheableActionFilter attribute
[HttpGet]
[Route("{id}")]
[CacheableActionFilter]
public IHttpActionResult Get(string id)
{
    var result = exampleService.Get(id);
    return Ok(result);
}

    // 2.2. or directly
    [HttpGet]
    [Route("{id}")]
    public IHttpActionResult Get(string id, CacheDirectives cacheDirectives)
    {
        using (CacheDirectives.SetScope(cacheDirectives))
        {
            var result = exampleService.Get(id);
            return Ok(result);
        }
    }

// 3.1. Decorate service method with Cache AOP attribute
[Cache("MyModelCache")]
private MyModel Get(string id)
{
    return ExampleRepository.Get(id));
}

    // 3.2. or directly
    private MyModel Get(string id)
    {
        ICache cache = CacheManager.GetCache("MyModelCache");
        return cache.Get<MyModel>(key: id, getter: () => ExampleRepository.Get(id));
    }
~~~

## Usage
When using `CacheableActionFilter`
~~~bash
# NoCache - Login flow, check if customer is not blocked
curl -X GET 
    --header 'Accept: application/json' 
    --header 'X-CacheDirectives: {"Method":"None" }' 
    'http://customerservice/api/example/v2/123'

# GetOrSet - Event based business flow, CacheTimestamp > EventTimestamp
curl -X GET 
    --header 'Accept: application/json' 
    --header 'X-CacheDirectives: {"Method":"GetOrSet", "MinimumValueTimestamp":"2020-05-02T04:58:17.554211+00:00" }' 
    'http://customerservice/api/example/v2/123'
~~~

## CacheMethod
~~~csharp
namespace PubComp.Caching.Core
{
    [Flags]
    public enum CacheMethod
    {
        None = 0b_0000_0000,// 0
        Set = 0b_0000_0001, // 1
        Get = 0b_0000_0010, // 2
        IgnoreMinimumValueTimestamp = 0b_0001_0000, // 16
        GetOrSet = Get | Set // 3
    }
}
~~~

CacheMethod | Description
-|-
`None`|Ignore `Set` requests and consider `Get` as cache miss.
`Set`|Allowed to set in cache
`Get`|Allowed to retrieve from cache
`IgnoreMinimumValueTimestamp`|Wheter or not to ignore ValueTimestamp validation<br>`Default` value is `false`

## CacheMethodTaken
~~~csharp
namespace PubComp.Caching.Core
{
    [Flags]
    public enum CacheMethodTaken
    {
        None = 0b_0000_0000,// 0
        Set = 0b_0000_0001, // 1
        Get = 0b_0000_0010, // 2
        GetMiss = 0b_0000_0100 // 4
    }
}
~~~

CacheMethodTaken | Description
-|-
`None`|Cache was bypassed / disabled / unusable
`Set`|Invoked `set` on cache
`Get`|Value has been retrieved from cache
`GetMiss`|Cache miss

