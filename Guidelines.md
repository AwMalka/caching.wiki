## Cache Naming
- Use a convention like: `$"{domain}:{service}:{model}:v{version}"`.
- If needed, use cache group over cache type: "`myLocalCache`" vs "`myInMemoryCache`"
- Avoid naming multiple caches with the same name unless when used to differentiate expiration policies or partitioning.

## Muteable vs Immutable cache

### Mutable cache (i.e. InMemoryCache)
~~~csharp
// Arrange
short originalAgeValue = 17;
short newAgeValue = 18;

ICache cache = CacheManager.GetCache("myInMemoryCache");
var customer = new Customer(age: originalAgeValue);
cache.Set("Customer:1234", customer);

// Act
cache.TryGet("Customer:1234", out Customer cachedCustomer1);
cachedCustomer1.Age = newAgeValue;

cache.TryGet("Customer:1234", out Customer cachedCustomer2);

// Assert
Assert.AreEqual(expected: newAgeValue, actual: customer.Age);
Assert.AreEqual(expected: newAgeValue, actual: cachedCustomer1.Age);
Assert.AreEqual(expected: newAgeValue, actual: cachedCustomer2.Age);
~~~

### Immutable cache (i.e. InMemorySerializedCache)

~~~csharp
// Arrange
short originalAgeValue = 17;
short newAgeValue = 18;

ICache cache = CacheManager.GetCache("myInMemorySerializedCache");
var customer = new Customer(age: originalAgeValue);
cache.Set("Customer:1234", customer);

// Act
cache.TryGet("Customer:1234", out Customer cachedCustomer1);
cachedCustomer1.Age = newAgeValue;

cache.TryGet("Customer:1234", out Customer cachedCustomer2);

// Assert
Assert.AreEqual(expected: originalAgeValue, actual: customer.Age);
Assert.AreEqual(expected: newAgeValue, actual: cachedCustomer1.Age);
Assert.AreEqual(expected: originalAgeValue, actual: cachedCustomer2.Age);
~~~

## QA and Testing
- Use ICacheV2.GetDetails() or CacheContoller.GetRegisteredCacheNames(includeConfig: true) to verify configurations (i.e. `TimeSpan.Parse("24:00:00")` is parsed as 24 days instead of 24 hours)
