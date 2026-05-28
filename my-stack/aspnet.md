# ASP.NET Core Deep Dive

<!-- last-reviewed: 2026-04-09 | next-review: 2026-05-09 | confidence: c -->

---

## Dependency Injection Lifetimes

### The three lifetimes

| Lifetime | Instance created | Disposed |
|---|---|---|
| `Singleton` | Once, app startup | App shutdown |
| `Scoped` | Once per HTTP request | End of request |
| `Transient` | Every time it's resolved | When consuming scope ends |

```csharp
builder.Services.AddSingleton<IEmailService, EmailService>();   // one instance ever
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();          // one per request
builder.Services.AddTransient<IOrderValidator, OrderValidator>(); // new every time
```

### Captive Dependency — the classic trap

Injecting a shorter-lived service into a longer-lived one. The short-lived service gets "captured" and lives longer than intended.

```csharp
// WRONG — DbContext (Scoped) injected into Singleton
public class MyCache
{
    private readonly AppDbContext _db; // captured forever
    public MyCache(AppDbContext db) { _db = db; }
}

builder.Services.AddSingleton<MyCache>(); // ← problem here
```

`DbContext` gets created once, never disposed. Accumulates tracked entities across all requests → stale data, entity conflicts, potential data corruption across users.

ASP.NET Core **throws at startup** in Development:
```
InvalidOperationException: Cannot consume scoped service 'AppDbContext'
from singleton 'MyCache'.
```

### The safe rule

```
Singleton  → can only depend on Singleton
Scoped     → can depend on Singleton or Scoped
Transient  → can depend on anything
```

---

## Middleware Pipeline

Middleware runs in the order it's registered. Each piece can short-circuit or pass to the next.

```csharp
app.UseExceptionHandler();   // 1 — outermost, catches everything below
app.UseHttpsRedirection();   // 2
app.UseAuthentication();     // 3 — who are you?
app.UseAuthorization();      // 4 — are you allowed? (must come after Authentication)
app.MapControllers();        // 5 — innermost, route to controller
```

Order matters. Authorization before Authentication = auth never runs.

### Custom middleware

```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;

    public RequestLoggingMiddleware(RequestDelegate next) { _next = next; }

    public async Task InvokeAsync(HttpContext context)
    {
        Console.WriteLine($"→ {context.Request.Method} {context.Request.Path}");
        await _next(context);  // call next middleware
        Console.WriteLine($"← {context.Response.StatusCode}");
    }
}

// Register
app.UseMiddleware<RequestLoggingMiddleware>();
```

---

## Middleware — How the Chain Actually Works

Middleware is a chain of nested delegates. `RequestDelegate = Func<HttpContext, Task>`.

Each `app.Use()` wraps the current chain in a new function. The last registered runs first:

```csharp
// app.Run() = terminal, never calls next
// app.Use()  = calls next, continues chain
// app.Map()  = branches on path prefix

app.Use(async (ctx, next) =>
{
    // before — runs on the way IN
    await next(ctx);
    // after  — runs on the way OUT (after everything below finished)
});
```

Two ways to write middleware:

```csharp
// 1. Convention-based — Singleton, RequestDelegate injected via constructor
public class LoggingMiddleware
{
    private readonly RequestDelegate _next;
    public LoggingMiddleware(RequestDelegate next) => _next = next;
    public async Task InvokeAsync(HttpContext ctx) => await _next(ctx);
}

// 2. IMiddleware — resolved from DI per request, can use Scoped services safely
public class LoggingMiddleware : IMiddleware
{
    private readonly ILogger<LoggingMiddleware> _logger; // Scoped — works here
    public async Task InvokeAsync(HttpContext ctx, RequestDelegate next)
    {
        _logger.LogInformation("Before");
        await next(ctx);
        _logger.LogInformation("After {Status}", ctx.Response.StatusCode);
    }
}
// Must register: services.AddScoped<LoggingMiddleware>();
```

---

## Filters

Filters live *inside* the MVC layer — they only run for controller actions. Middleware runs for every request.

```
Middleware pipeline  ← every request (static files, 404s, health checks)
  └── MapControllers
        └── Filter pipeline  ← only controller requests
              Authorization filter
                Action filters   ← OnActionExecuting / OnActionExecuted
                  Action method
                Result filters   ← OnResultExecuting / OnResultExecuted
              Exception filters  ← only if exception thrown
```

| Filter | Runs when |
|---|---|
| `IAuthorizationFilter` | Before model binding — can short-circuit with 401 |
| `IActionFilter` | Before / after action method — your `[ValidationFilter]` |
| `IResultFilter` | Before / after IActionResult.ExecuteResult() |
| `IExceptionFilter` | Unhandled exception in the filter pipeline |

```csharp
// Sync version
public class ValidationFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.ModelState.IsValid)
            context.Result = new BadRequestObjectResult(context.ModelState);
            // setting Result here skips the action entirely
    }
    public void OnActionExecuted(ActionExecutedContext context) { }
}

// Async version — use this when you need async work or DI services
public class ValidationFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)  // same delegate pattern as middleware
    {
        if (!context.ModelState.IsValid)
        {
            context.Result = new UnprocessableEntityObjectResult(context.ModelState);
            return; // don't call next — action skipped
        }
        await next(); // run the action
    }
}

// Register globally
builder.Services.AddControllers(options =>
    options.Filters.Add<ValidationFilter>());

// Or per action/controller with attribute
[ValidationFilter]
public class OrdersController : ControllerBase { }
```

---

## Controllers & Routing

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;

    public OrdersController(IMediator mediator) { _mediator = mediator; }

    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetById(
        Guid id,
        CancellationToken cancellationToken)
    {
        var result = await _mediator.Send(new GetOrderByIdQuery(id), cancellationToken);
        return result.IsSuccess ? Ok(result.Value) : NotFound();
    }

    [HttpPost]
    public async Task<IActionResult> Create(
        CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        var result = await _mediator.Send(new CreateOrderCommand(request), cancellationToken);
        return result.IsSuccess
            ? CreatedAtAction(nameof(GetById), new { id = result.Value }, result.Value)
            : BadRequest(result.Error);
    }
}
```

`[ApiController]` enables: automatic model validation, binding source inference, ProblemDetails responses.

---

## Configuration

```csharp
// appsettings.json
{
  "ConnectionStrings": {
    "Default": "Server=...;Database=...;"
  },
  "Jwt": {
    "Secret": "...",
    "Issuer": "my-api"
  }
}

// Strongly typed config
public class JwtSettings
{
    public string Secret { get; init; } = string.Empty;
    public string Issuer { get; init; } = string.Empty;
}

builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection("Jwt"));

// In service — inject IOptions<JwtSettings>
public class JwtService(IOptions<JwtSettings> options)
{
    private readonly JwtSettings _settings = options.Value;
}
```

Environment overrides: `appsettings.Development.json` → environment variables → command line args (each overrides the previous).

---

## Minimal APIs (vs Controllers)

```csharp
// Controller approach
[HttpGet("{id}")]
public async Task<IActionResult> Get(Guid id) { ... }

// Minimal API approach
app.MapGet("/api/orders/{id}", async (Guid id, IMediator mediator) =>
{
    var result = await mediator.Send(new GetOrderByIdQuery(id));
    return result.IsSuccess ? Results.Ok(result.Value) : Results.NotFound();
});
```

Minimal APIs are lighter — no controller overhead. Good for small services or microservices. Controllers are better for larger APIs with filters, versioning, Swagger.

---

## Infrastructure Around Your API

```
Internet
  → CDN (static assets — never reach your server)
  → Load Balancer
  → Reverse Proxy (nginx / YARP)
      ← terminates TLS/SSL
      ← rewrites X-Forwarded-For, X-Forwarded-Proto headers
      ← can serve static files from disk
      ← load balances across multiple Kestrel instances
  → Kestrel (built-in .NET web server)
  → ASP.NET Core middleware pipeline
```

**Reverse proxy:** sits in front of your server. Clients talk to it, it forwards to Kestrel. On Render/Railway/Fly.io this is already done for you.

**API Gateway:** reverse proxy + routing to multiple services. Only needed in microservices. YARP is the .NET option — a reverse proxy written as a .NET library (C# config instead of nginx config).

**Required when using a reverse proxy:**
```csharp
// Before UseAuthentication — tells ASP.NET Core to trust X-Forwarded-* headers
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

## Gaps to Fill Next

- [ ] SignalR (real-time)
- [ ] Rate limiting (ASP.NET Core 7+ built-in)
- [ ] Output caching middleware
- [ ] Health checks endpoint
- [ ] API versioning strategies

---

## Connected To

- `mid/clean-architecture.md` — controllers are the outermost layer, thin by convention
- `mid/cqrs.md` — controllers dispatch to MediatR, nothing else
- `mid/authentication.md` — UseAuthentication / UseAuthorization middleware order
