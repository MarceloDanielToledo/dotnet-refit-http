# Consuming APIs (Usage)

## Handling `ApiResponse<T>`

When using `Task<ApiResponse<T>>`, you get a wrapper that contains the HTTP response details and the deserialized content (if successful).

### Basic Usage Pattern

ALWAYS check `IsSuccessStatusCode` before accessing `Content`.

```csharp
var response = await _userApi.GetUserAsync("123", ct);

if (response.IsSuccessStatusCode)
{
    // Happy path: Content is not null here
    UserDto user = response.Content!;
    Console.WriteLine($"Found user: {user.Name}");
}
else
{
    // Error path: Handle non-2xx responses
    await HandleErrorAsync(response);
}
```

### Accessing Headers

Headers are available on the `ApiResponse` object directly.

```csharp
if (response.IsSuccessStatusCode)
{
    // Access standard headers
    if (response.Headers.TryGetValues("X-Rate-Limit-Remaining", out var values))
    {
        var remaining = values.FirstOrDefault();
        Console.WriteLine($"Rate limit remaining: {remaining}");
    }
}
```

### Error Handling

Refit provides details about the error in the `Error` property, which is populated when `IsSuccessStatusCode` is false.

```csharp
private async Task HandleErrorAsync<T>(ApiResponse<T> response)
{
    // 1. Log the status code
    _logger.LogError("API Error: {StatusCode}", response.StatusCode);

    // 2. Read error content (if the API returns a structured error like ProblemDetails)
    if (response.Error?.Content != null) 
    {
        // Assuming the API returns a standard error string or JSON
        var errorBody = response.Error.Content; 
        _logger.LogError("Error details: {ErrorBody}", errorBody);
    }
    
    // 3. Handle specific codes
    switch (response.StatusCode)
    {
        case HttpStatusCode.NotFound:
            throw new NotFoundException("Resource not found");
        case HttpStatusCode.Unauthorized:
            // Token might be expired, trigger refresh flow or throw
            throw new UnauthorizedException();
        default:
            throw new ExternalApiException("Something went wrong", response.Error);
    }
}
```

### null vs. Unsuccessful

- `response.Content` will be `null` if the request failed (non-2xx).
- `response.Error` will be `null` if the request succeeded (2xx).

**Best Practice**: Do not use `response.Content` without checking `IsSuccessStatusCode`.
