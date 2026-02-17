# Configuration & DI

## Dependency Injection

All Refit clients should be registered in `Program.cs` (or a `ServiceCollectionExtensions` class).

### Basic Registration

```csharp
builder.Services.AddRefitClient<IUserApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri(builder.Configuration["Apis:UserApi:Url"]));
```

### Authorization (Bearer Tokens)

Use a `DelegatingHandler` to dynamically inject tokens.

```csharp
public class AuthHeaderHandler : DelegatingHandler
{
    private readonly ITokenService _tokenService;

    public AuthHeaderHandler(ITokenService tokenService)
    {
        _tokenService = tokenService;
    }

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        var token = await _tokenService.GetTokenAsync();
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return await base.SendAsync(request, ct);
    }
}

// Registration
builder.Services.AddTransient<AuthHeaderHandler>();

builder.Services.AddRefitClient<ISecureApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("..."))
    .AddHttpMessageHandler<AuthHeaderHandler>();
```


### Refit Settings (Serialization)

Use `RefitSettings` to customize JSON serialization globally for a client.

#### Standard: System.Text.Json (Recommended)

```csharp
var settings = new RefitSettings
{
    ContentSerializer = new SystemTextJsonContentSerializer(new JsonSerializerOptions
    {
        PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,
        WriteIndented = true
    })
};

builder.Services.AddRefitClient<IApi>(settings);
```

#### Alternative: Newtonsoft.Json (Legacy Support)

If you need features specific to `Newtonsoft.Json` or are migrating legacy systems:

1.  Isntall package: `Refit.Newtonsoft.Json`
2.  Configure settings:

```csharp
var settings = new RefitSettings
{
    ContentSerializer = new NewtonsoftJsonContentSerializer(new JsonSerializerSettings
    {
        ContractResolver = new CamelCasePropertyNamesContractResolver(),
        NullValueHandling = NullValueHandling.Ignore
    })
};

builder.Services.AddRefitClient<ILegacyApi>(settings);
```
