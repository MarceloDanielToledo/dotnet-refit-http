# Refit Interface Definitions

## Core Rules

1.  **Return Types**: ALWAYS return `Task<ApiResponse<T>>`.
    *   `ApiResponse<T>` wraps both success and error states, preventing exceptions for non-2xx responses.
    *   Do NOT return raw `Task<T>` unless you are 100% sure the API never returns structured errors.

2.  **Parameters**:
    *   ALWAYS include `CancellationToken ct` as the last parameter.
    *   Use `[AliasAs("name")]` if the API parameter name differs from C# naming conventions (e.g., snake_case).

3.  **Attributes**:
    *   Use `[Get]`, `[Post]`, `[Put]`, `[Delete]`, `[Patch]`.
    *   Define routes relative to the `BaseAddress` configured in DI.

## Examples

### Basic GET

```csharp
public interface IUserApi
{
    [Get("/users/{id}")]
    Task<ApiResponse<UserResponse>> GetUserAsync(string id, CancellationToken ct);
}
```

### POST with Body

```csharp
public interface IOrderApi
{
    [Post("/orders")]
    Task<ApiResponse<OrderResponse>> CreateOrderAsync([Body] CreateOrderRequest request, CancellationToken ct);
}
```

### Query Parameters

Refit automatically serializes object properties as query parameters for `[Get]`.

```csharp

public class UserSearch
{
    [AliasAs("q")] 
    public string Query { get; set; }

    [AliasAs("page")] 
    public int Page { get; set; }

    [AliasAs("page_size")] 
    public int PageSize { get; set; }
}

public interface IUserApi
{
    [Get("/users/search")]
    Task<ApiResponse<UserListResponse>> SearchAsync([Query] UserSearch search, CancellationToken ct);
}
```

### Headers

Use `[Headers]` for static headers or `[Header]` for dynamic parameters.

```csharp
public interface ISecureApi
{
    [Get("/data")]
    [Headers("X-Api-Version: 1.0")]
    Task<ApiResponse<DataResponse>> GetDataAsync([Header("X-Tenant-Id")] string tenantId, CancellationToken ct);
}
```
