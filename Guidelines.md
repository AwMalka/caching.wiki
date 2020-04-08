## Cache Naming
- Use a convention like: `$"{domain}:{service}:{model}:v{version}"`.
- If needed, use cache group over cache type: "`myLocalCache`" vs "`myInMemoryCache`"
- Avoid naming multiple caches with the same name unless when used to differentiate expiration policies or partitioning.

## Muteable vs Immutable cache
~~~csharp
short originalAgeValue = 17;
short newAgeValue = 18;

// Mutable cache (i.e. InMemoryCache)
ICache cache = CacheManager.GetCache("myInMemoryCache");

var customer = new Customer(age: originalAgeValue);
cache.Set("Customer:1234", customer);

customer.Age = newAgeValue;

cache.TryGet("Customer:1234", out Customer cachedCustomer);
Assert.AreEqual(
    expected: newAgeValue, 
    actual: cachedCustomer.Age,
    message: "cachedCustomer should reflect customer state - mutable");

// Immutable cache (i.e. InMemorySerializedCache)
ICache cache = CacheManager.GetCache("myInMemorySerializedCache");

var customer = new Customer(age: originalAgeValue);
cache.Set("Customer:1234", customer);

customer.Age = newAgeValue;

cache.TryGet("Customer:1234", out Customer cachedCustomer);
Assert.AreEqual(
    expected: originalAgeValue, 
    actual: cachedCustomer.Age,
    message: "cachedCustomer should reflect customer snapshot - immutable");

~~~

## QA and Testing
- Use ICacheV2.GetDetails() or CacheContoller.GetRegisteredCacheNames(includeConfig: true) to verify configurations (i.e. `TimeSpan.Parse("24:00:00")` is parsed as 24 days instead of 24 hours)
