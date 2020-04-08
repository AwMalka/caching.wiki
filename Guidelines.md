## Cache Naming
- Use a convention like: `$"{domain}:{service}:{model}:v{version}"`.
- If needed, use cache group over cache type: "`myLocalCache`" vs "`myInMemoryCache`"
- Avoid naming multiple caches with the same name unless when used to differentiate expiration policies or partitioning.

## QA and Testing
- Use ICacheV2.GetDetails() or CacheContoller.GetRegisteredCacheNames(includeConfig: true) to verify configurations (i.e. `TimeSpan.Parse("24:00:00")` is parsed as 24 days instead of 24 hours)
