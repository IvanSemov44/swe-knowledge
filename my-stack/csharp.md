# C# Deep Dive

## What it is
My primary backend language. C# is a statically typed, object-oriented language running on the .NET runtime (CLR). It's feature-rich, modern, and has excellent async support.

---

## OOP Fundamentals

### Encapsulation
Private state, public interface. Only expose what's necessary.
```csharp
public class Order
{
    private readonly List<OrderItem> _items = new();
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();
    public void AddItem(OrderItem item) => _items.Add(item); // controlled access
}
```

### Inheritance
Use sparingly. Prefer composition and interfaces.
```csharp
public abstract class Entity
{
    public Guid Id { get; protected set; } = Guid.NewGuid();
    // Shared behavior all entities need
}
public class Order : Entity { }
```

### Polymorphism
One interface, multiple implementations.
```csharp
IPaymentGateway gateway = paymentMethod == "stripe"
    ? new StripeGateway()
    : new PayPalGateway();
await gateway.ProcessAsync(order);
```

### Abstraction
Hide complexity behind an interface. Caller doesn't need to know the implementation.

---

## async/await

### How It Works
`await` suspends the current method without blocking a thread. Control returns to the caller. When the awaited task completes, execution resumes.

```csharp
// Synchronous: blocks thread for 2 seconds
Thread.Sleep(2000);

// Async: releases thread for 2 seconds, resumes after
await Task.Delay(2000);
```

### Task vs Task<T>
- `Task` — async operation with no return value
- `Task<T>` — async operation returning T
- `ValueTask<T>` — lighter weight, use when operation frequently completes synchronously

### ConfigureAwait
```csharp
// In libraries: use ConfigureAwait(false) to avoid deadlocks in non-async contexts
var result = await someTask.ConfigureAwait(false);
// In ASP.NET Core: not needed (no SynchronizationContext)
```

### CancellationToken
Always thread through `CancellationToken`:
```csharp
public async Task<Order?> GetOrderAsync(Guid id, CancellationToken ct = default)
{
    return await _context.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
}
```

### Parallel async
```csharp
// Sequential (total time = t1 + t2)
var product = await _uow.Products.GetByIdAsync(productId, ct);
var user = await _uow.Users.GetByIdAsync(userId, ct);

// Parallel (total time = max(t1, t2))
var productTask = _uow.Products.GetByIdAsync(productId, ct);
var userTask = _uow.Users.GetByIdAsync(userId, ct);
await Task.WhenAll(productTask, userTask);
var product = await productTask;
var user = await userTask;
```

### Anti-patterns
```csharp
// AVOID: async void (unhandled exceptions crash the process)
async void DoSomething() { }

// AVOID: .Result or .Wait() (can deadlock in non-async contexts)
var result = someTask.Result;

// AVOID: unnecessary async wrapping
async Task<int> GetValue() => await Task.FromResult(42); // just return Task.FromResult(42)
```

---

## LINQ

LINQ = Language Integrated Query. Query any IEnumerable<T> with SQL-like syntax.

```csharp
// Method syntax (preferred)
var activeProducts = products
    .Where(p => p.IsActive && p.Price > 10)
    .OrderByDescending(p => p.Price)
    .Select(p => new { p.Name, p.Price })
    .Take(10)
    .ToList();

// Deferred execution — no work done until .ToList(), .First(), etc.
var query = products.Where(p => p.IsActive); // not executed yet
var list = query.ToList(); // executed here

// Immediate execution operators: ToList, ToArray, Count, Sum, First, Any
// Deferred: Where, Select, OrderBy, Skip, Take
```

### Common LINQ Methods
```csharp
.Where(predicate)          // filter
.Select(selector)          // transform/project
.SelectMany(selector)      // flatten nested collections
.OrderBy / OrderByDescending
.ThenBy / ThenByDescending
.GroupBy(key)              // group into IGrouping<K, V>
.First / FirstOrDefault    // first match (throws if empty / returns default)
.Single / SingleOrDefault  // exactly one match
.Any(predicate)            // exists?
.All(predicate)            // all match?
.Count / Sum / Min / Max / Average
.Distinct()                // deduplicate
.Skip(n) / Take(n)         // pagination
.ToList / ToArray / ToDictionary / ToHashSet
.Zip(other, selector)      // pair elements from two sequences
```

### LINQ pitfalls
```csharp
// Multiple enumeration
var query = GetProducts().Where(p => p.IsActive);
var count = query.Count();  // enumerates once
var list = query.ToList();  // enumerates again
// FIX: call .ToList() once and reuse

// Select on EF IQueryable — project before materializing
var names = _context.Products
    .Where(p => p.IsActive)
    .Select(p => p.Name)  // SQL: SELECT Name FROM Products WHERE IsActive = 1
    .ToList();             // NOT: SELECT * then filter in memory
```

---

## Generics

```csharp
// Generic class
public class Result<T>
{
    public T? Value { get; }
    public bool IsSuccess { get; }
    private Result(T? value, bool success) { Value = value; IsSuccess = success; }
    public static Result<T> Success(T value) => new(value, true);
    public static Result<T> Failure() => new(default, false);
}

// Generic constraints
public T GetById<T>(Guid id) where T : Entity, new() { }
public void Process<T>(T item) where T : class, IProcessable { }
public T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
```

---

## Delegates, Func, Action, Events

A delegate is a variable that holds a method. The same idea as JavaScript first-class functions — you can store, pass, and call methods as values.

```csharp
// Declare a delegate TYPE (defines the method shape it accepts)
delegate int MathOperation(int a, int b);

// Any method matching that shape can be stored
int Add(int a, int b) => a + b;
MathOperation op = Add;
op(3, 5); // 8
```

In practice, you almost never declare your own delegate type. Use the built-in ones:

```csharp
// Func<inputs..., output> — returns something
Func<int, bool>      isEven = n => n % 2 == 0;
Func<string, int>    length = s => s.Length;
Func<int, int, int>  add    = (a, b) => a + b;

// Action<inputs> — returns void
Action<string>  log   = msg => Console.WriteLine(msg);
Action          greet = () => Console.WriteLine("hi");

// Predicate<T> — shorthand for Func<T, bool>
Predicate<int>  isEven2 = n => n % 2 == 0;
```

Reading `Func<A, B, C>`: **last type = return type**, everything before = inputs.

### Every Lambda Is a Delegate

```csharp
// These are identical:
users.Where(u => u.Age > 18);

bool IsAdult(User u) => u.Age > 18;
users.Where(IsAdult);
```

The lambda `u => u.Age > 18` is a `Func<User, bool>` delegate written inline.

### Expression<Func<T>> — Code as Data (EF Core)

```csharp
// Func<User, bool> — runs AS CODE in memory
IEnumerable<User> result = users.Where(u => u.Age > 18);
// loads ALL users, filters in C#

// Expression<Func<User, bool>> — stored as DATA, translated to SQL
IQueryable<User> result = _context.Users.Where(u => u.Age > 18);
// SQL: SELECT * FROM Users WHERE Age > 18
```

EF Core doesn't execute the lambda — it reads its expression tree and generates SQL.
`IQueryable` uses `Expression<Func<>>`. `IEnumerable` uses `Func<>`. Same syntax, different behaviour.

### Delegates In Your Project

```csharp
// MediatR — RequestHandlerDelegate<T> = Func<Task<T>>
// "next" holds the entire remaining pipeline as one callable thing
public async Task<TResponse> Handle(TRequest request,
    RequestHandlerDelegate<TResponse> next, CancellationToken ct)
{
    // before
    var response = await next(); // calls everything after this behavior
    // after
    return response;
}

// ASP.NET Core — RequestDelegate = Func<HttpContext, Task>
app.Use(async (context, next) =>
{
    // before
    await next(context); // calls next middleware
    // after
});
```

Both use the same pattern: a chain of delegates where each one wraps and calls the next.

### How the Chain Is Built

```csharp
// MediatR builds this internally (simplified):
RequestHandlerDelegate<TResponse> pipeline = () => handler.Handle(request, ct);

foreach (var behavior in behaviors.Reverse())
{
    var next = pipeline;   // capture BEFORE overwriting (closure rule)
    pipeline = () => behavior.Handle(request, next, ct);
}

await pipeline(); // runs: Logging → Validation → Transaction → Handler
```

The `var next = pipeline` capture is critical. Without it, all behaviors reference the same variable and call themselves infinitely.

### Events

Events are delegates with two restrictions: only the owning class can invoke them; outside callers can only subscribe/unsubscribe.

```csharp
public event EventHandler<OrderPlacedEventArgs>? OrderPlaced;
// EventHandler = delegate void EventHandler(object sender, EventArgs e)

OrderPlaced?.Invoke(this, args); // only inside the class
order.OrderPlaced += OnOrderPlaced; // outside: subscribe only
```

### The Full Family

```
delegate                         raw concept — variable holding a method
  Func<T, R>                     returns something
  Action<T>                      returns void
  Predicate<T>                   Func<T, bool> shorthand
  Expression<Func<T, R>>         code as data (EF Core SQL generation)
  RequestDelegate                ASP.NET Core: Func<HttpContext, Task>
  RequestHandlerDelegate<T>      MediatR: Func<Task<T>>
  EventHandler                   C# events: delegate void(object, EventArgs)
```

---

## Records

Immutable reference types with value semantics. Perfect for Value Objects, DTOs.

```csharp
// Record: immutable, auto-generated Equals/GetHashCode/ToString
public record Money(decimal Amount, string Currency);

var price = new Money(99.99m, "USD");
var doubled = price with { Amount = price.Amount * 2 }; // non-destructive mutation

// Record struct: value type (stack allocated for small structs)
public record struct Point(int X, int Y);
```

---

## Pattern Matching

```csharp
// switch expression
var message = order.Status switch
{
    OrderStatus.Pending => "Your order is being processed",
    OrderStatus.Shipped => "Your order is on the way",
    OrderStatus.Delivered => "Your order has been delivered",
    _ => "Unknown status"
};

// Type patterns
if (shape is Circle c) { Console.WriteLine(c.Radius); }

// Property patterns
if (order is { Status: OrderStatus.Pending, Total: > 100 })
    ApplyDiscount(order);

// Positional patterns with records
if (point is (0, 0)) Console.WriteLine("Origin");
```

---

## IDisposable and using

```csharp
// Always dispose IDisposable objects
using var connection = new SqlConnection(connectionString);
// connection.Dispose() called automatically at end of scope

// Implement IDisposable for classes holding unmanaged resources
public class FileProcessor : IDisposable
{
    private FileStream? _stream;
    private bool _disposed;

    public void Dispose()
    {
        if (_disposed) return;
        _stream?.Dispose();
        _disposed = true;
        GC.SuppressFinalize(this);
    }
}
```

---

## Common Interview Questions

1. What is the difference between `Task` and `ValueTask`?
2. What happens if you call `.Result` on a Task in an async context?
3. What is deferred execution in LINQ?
4. What is the difference between `First()` and `FirstOrDefault()`?
5. What are generic constraints and why use them?
6. What is the difference between a `class` and a `record`?

---

## My Confidence Level
- `[c]` OOP (classes, interfaces, inheritance, polymorphism)
- `[c]` async/await, Task
- `[c]` LINQ
- `[b]` Generics
- `[b]` Delegates, events, Func/Action
- `[b]` IDisposable, using pattern
- `[~]` Span<T>, Memory<T>
- `[ ]` Source generators

## My Notes
<!-- Personal notes — things you always forget, aha moments -->
