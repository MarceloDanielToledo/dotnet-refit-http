# HTTP Resilience (Polly)

## Overview

We use `Microsoft.Extensions.Http.Resilience` to provide standard, production-ready resilience patterns. This library is built on top of Polly V8.

## The Standard Handler

The `AddStandardResilienceHandler` adds a pipeline of strategies:
1.  **Rate Limiter**: Prevents flooding the downstream service.
2.  **Total Request Timeout**: Enforces an overall timeout.
3.  **Retry**: Exponential backoff with jitter.
4.  **Circuit Breaker**: Stops requests when failures exceed a threshold.
5.  **Attempt Timeout**: Limits individual attempt duration.

## Usage

```csharp
// In Program.cs
builder.Services.AddRefitClient<IMyApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("https://api.example.com"))
    .AddStandardResilienceHandler(options => 
    {
        // Customize Retry
        options.Retry.MaxRetryAttempts = 3;
        options.Retry.BackoffType = DelayBackoffType.Exponential;
        
        // Customize Circuit Breaker
        options.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
        options.CircuitBreaker.FailureRatio = 0.5; // Break if 50% fail
    });
```

## Custom Policies

If you need a specific policy (e.g., only retry on 503), define a custom pipeline:

```csharp
builder.Services.AddRefitClient<ICustomApi>()
    .AddResilienceHandler("custom-pipeline", builder => 
    {
        builder.AddRetry(new RetryStrategyOptions
        {
            ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
                .HandleResult(r => r.StatusCode == HttpStatusCode.ServiceUnavailable),
            MaxRetryAttempts = 5,
            Delay = TimeSpan.FromSeconds(1)
        });
        
        builder.AddTimeout(TimeSpan.FromSeconds(10));
    });
```

## Best Practices

- **Defaults First**: Start with `AddStandardResilienceHandler()`. It covers 90% of use cases.
- **Idempotency**: Ensure your `[Post]` and `[Put]` methods are idempotent if you enable retries on them. The standard handler retries idempotent methods (GET, HEAD, OPTIONS) by default, but you can configure it to retry others if safe.
