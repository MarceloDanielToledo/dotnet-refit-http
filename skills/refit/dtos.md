# Data Transfer Objects (DTOs)

## Core Rules

1.  **Immutability**: ALWAYS use `public record` for DTOs.
2.  **Serialization**: Use `[JsonPropertyName]` to map external names to clean C# PascalCase properties.
3.  **No Logic**: DTOs should be pure data containers.

## Example

### Response DTO

```csharp
using System.Text.Json.Serialization;

public record UserDto(
    [property: JsonPropertyName("id")] string Id,
    [property: JsonPropertyName("first_name")] string FirstName,
    [property: JsonPropertyName("last_name")] string LastName,
    [property: JsonPropertyName("is_active")] bool IsActive
);
```

### Request DTO

```csharp
public record CreateUserRequest(
    [property: JsonPropertyName("email")] string Email,
    [property: JsonPropertyName("password")] string Password
);
```

## Handling Enums

Use `[JsonConverter(typeof(JsonStringEnumConverter))]` if the API expects strings for enums.

```csharp
[JsonConverter(typeof(JsonStringEnumConverter))]
public enum UserStatus
{
    Active,
    Suspended,
    Deleted
}
```

## Partial Updates (PATCH)

For PATCH requests, you might need to differentiate between "null" (set to null) and "undefined" (do not change).

*Option A: Nullable Types (Simple)*
```csharp
public record PatchUserRequest(
    string? Name = null,
    string? Email = null
);
```
*Note: This doesn't distinguish between "set to null" and "ignore". If you need that distinction, consider a custom `Optional<T>` wrapper or specific instructions using `JsonIgnoreCondition`.*
