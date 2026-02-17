# Testing Refit Clients

## Unit Testing

Since Refit clients are interfaces, they are trivial to mock using `Moq` or `NSubstitute`.

### Using Moq

```csharp
[Fact]
public async Task GetUser_ReturnsUser_WhenApiSucceeds()
{
    // Arrange
    var mockApi = new Mock<IUserApi>();
    var expectedUser = new UserResponse("1", "John");
    
    // Mock specific method
    mockApi.Setup(x => x.GetUserAsync("1", It.IsAny<CancellationToken>()))
           .ReturnsAsync(new ApiResponse<UserResponse>(
               new HttpResponseMessage(HttpStatusCode.OK), 
               expectedUser, 
               new RefitSettings()));

    var service = new MyService(mockApi.Object);

    // Act
    var result = await service.GetUser("1");

    // Assert
    Assert.Equal("John", result.Name);
}
```

## Integration Testing (MockHttp)

For more advanced scenarios where you want to simulate HTTP responses without a real server, use `RichardSzalay.MockHttp`.

```csharp
// Arrange
var mockHttp = new MockHttpMessageHandler();
mockHttp.When("https://api.example.com/users/1")
        .Respond("application/json", "{ \"id\": \"1\", \"name\": \"John\" }");

var client = mockHttp.ToHttpClient();
client.BaseAddress = new Uri("https://api.example.com");

var api = RestService.For<IUserApi>(client);

// Act
var response = await api.GetUserAsync("1", CancellationToken.None);

// Assert
Assert.True(response.IsSuccessStatusCode);
Assert.Equal("John", response.Content.Name);
```
