
## Cache Manager
Using [`CacheController`](Cache-Controller) you can expose CacheManager through WebAPI

NuGet Package Name | Target
-|-
[PubComp.Caching.WebApiExtended] | ASP.NET (v4.6.1)
[PubComp.Caching.WebApiExtended.NETCore] | .NETCore (v2.1)
[NLog](https://www.nuget.org/packages/NLog) | .NET Standard (v2.0)

[PubComp.Caching.WebApiExtended]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended
[PubComp.Caching.WebApiExtended.NETCore]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.NETCore

## Cache Directives
To add support for [`CacheDirectives`](Cache-Directives) enabled endpoints in Swagger you'll need:
### 1. One of the following NuGets:
NuGet Package Name | Target
-|-
[PubComp.Caching.WebApiExtended.Swashbuckle] | ASP.NET (v4.6.1)
[PubComp.Caching.WebApiExtended.NETCore.Swashbuckle] | .NETCore (v2.1)

[PubComp.Caching.WebApiExtended.Swashbuckle]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.Swashbuckle
[PubComp.Caching.WebApiExtended.NETCore.Swashbuckle]: https://www.nuget.org/packages/PubComp.Caching.WebApiExtended.NETCore.Swashbuckle

### 2. Configuration
Decorate Controller/Action with `CacheableSwaggerOperationalFilter` attribute
~~~csharp
[RoutePrefix("api/example/v2")]
[SwaggerOperationFilter(typeof(CacheableSwaggerOperationalFilter))]
public class ExampleV2Controller : ApiController
{
}
~~~

or system wide using `httpConfiguration`
~~~csharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var httpConfiguration = new HttpConfiguration();
        httpConfiguration
            .EnableSwagger(c =>
            {
                c.SingleApiVersion("v2", "ExampleService"));
                c.OperationFilter(() => new CacheableSwaggerOperationalFilter());
            })
            .EnableSwaggerUi();
    }
}
~~~

