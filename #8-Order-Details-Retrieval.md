# 🛒 Order API Implementation - CQRS with Hybrid Cache

# Context

The user needs to consult the details of its order.

Story Link: https://github.com/users/leandrokuranaga/projects/4/views/1?pane=issue&itemId=107012532&issue=leandrokuranaga%7CEcommerce%7C8

## 📋 Project Structure

```
Ecommerce/
├── src/
│   ├── Ecommerce.Api/
│   │   ├── Controllers/
│   │   │   └── OrderController.cs
│   │   └── Program.cs
│   ├── Ecommerce.Application/
│   │   ├── Queries/
│   │   │   ├── GetOrderByIdQuery.cs
│   │   │   └── GetOrderByIdQueryHandler.cs
│   │   └── Interfaces/
│   │       └── IOrderQueryRepository.cs
│   ├── Ecommerce.Domain/
│   │   ├── Entities/
│   │   │   ├── Order.cs
│   │   │   └── OrderItem.cs
│   │   └── Enums/
│   │       └── StatusEnum.cs
│   └── Ecommerce.Infrastructure/
│       ├── Repositories/
│       │   └── OrderQueryRepository.cs
│       └── Cache/
│           └── HybridCacheService.cs
└── tests/
    ├── Ecommerce.Api.Tests/
    ├── Ecommerce.Application.Tests/
    └── Ecommerce.Domain.Tests/
```

---

## 🎯 Task 1: Create Controller 

### 📁 OrderController.cs - API Layer
- ✅ Add `[Authorize(Roles = "user,admin")]` annotation
- ✅ Use `HttpGet("{id:int:min(1)}")` for good practices
- ✅ Implement JWT Bearer Token validation
- ✅ Add rate limiting `[EnableRateLimiting("UserRateLimit")]`
- ✅ Include proper HTTP status codes (200, 404, 401, 403, 500)
- ✅ Add structured logging with correlation ID
- ✅ Handle exceptions gracefully

---

## 🎯 Task 2: Create Query and Handler

### 📁 GetOrderByIdQuery.cs - Application Layer
- ✅ Create query record with OrderId and UserId parameters
- ✅ Define OrderDto with proper properties
- ✅ Include OrderItemDto for nested items
- ✅ Add calculated properties (TotalAmount, Subtotal)

### 📁 GetOrderByIdQueryHandler.cs - Application Layer
- ✅ Implement IRequestHandler interface
- ✅ Integrate HybridCache (L1 + L2) following the pattern
- ✅ Use MongoDB for data retrieval on cache miss
- ✅ Ensure cache key includes user context for security
- ✅ Map domain entities to DTOs
- ✅ Handle cache expiration and invalidation

---

## 🎯 Task 3: Create Domain with Enum

### 📁 StatusEnum.cs - Domain Layer
- ✅ Create enum with meaningful values:
  - Created = 1
  - Shipped = 2  
  - Delivered = 3

### 📁 Order.cs - Domain Entity
- ✅ OrderId (int)
- ✅ Status (StatusEnum)
- ✅ UserId (string) for security
- ✅ CreatedAt, UpdatedAt (DateTime)
- ✅ OrderItems (List<OrderItem>)

### 📁 OrderItem.cs - Domain Entity  
- ✅ ProductId (int)
- ✅ ProductName (string)
- ✅ Quantity (int)
- ✅ Price (decimal)

---

## 🎯 Task 4: Create Repository

### 📁 IOrderQueryRepository.cs - Interface
- ✅ GetOrderByIdAsync(orderId, userId, cancellationToken)
- ✅ GetOrdersByUserAsync(userId, cancellationToken)
- ✅ OrderExistsAsync(orderId, cancellationToken)

### 📁 OrderQueryRepository.cs - MongoDB Implementation
- ✅ Use MongoDB driver for read operations
- ✅ Implement proper filtering by OrderId and UserId
- ✅ Add cancellation token support
- ✅ Use async/await pattern

---

## 🎯 Task 5: Inject Dependencies

### 📁 Program.cs - IoC Container
- ✅ Register MediatR for CQRS pattern
- ✅ Configure HybridCache with proper settings
- ✅ Setup MongoDB connection and database
- ✅ Register repositories with DI container
- ✅ Configure Keycloak JWT authentication
- ✅ Setup rate limiting policies
- ✅ Add Swagger with JWT support

### 🔧 Key Configurations:
- **HybridCache**: L1 (5min) + L2 Redis (30min)
- **Rate Limiting**: 100 req/min per authenticated user
- **JWT**: Bearer token with scope validation
- **MongoDB**: Read-only connection for queries
- **Logging**: Structured logging with correlation IDs

---

## 🎯 Task 6: Create Unit Tests

### 📁 Ecommerce.Api.Tests/OrderControllerTests.cs
- ✅ Test GetOrderById with valid ID returns 200
- ✅ Test GetOrderById with invalid ID returns 404
- ✅ Test unauthorized access returns 401
- ✅ Test forbidden access returns 403
- ✅ Test exception handling returns 500
- ✅ Mock MediatR and logger dependencies

### 📁 Ecommerce.Application.Tests/GetOrderByIdQueryHandlerTests.cs
- ✅ Test successful order retrieval
- ✅ Test cache hit scenario
- ✅ Test cache miss scenario
- ✅ Test user authorization validation
- ✅ Test mapping from domain to DTO
- ✅ Mock repository and cache dependencies

### 📁 Ecommerce.Domain.Tests/OrderTests.cs
- ✅ Test Order entity creation
- ✅ Test StatusEnum values
- ✅ Test OrderItem calculations
- ✅ Test domain validation rules
- ✅ Test entity relationships

---

## 🎯 Task 7: Test over Dev Environment

### 🐳 Infrastructure Setup
- ✅ Docker Compose with MongoDB, Redis, Keycloak
- ✅ MongoDB with proper indexes
- ✅ Redis cluster configuration
- ✅ Keycloak realm and client setup

### 📊 Performance Validation
- ✅ Cache Hit (L1): ≤ 5ms (95th percentile)
- ✅ Cache Hit (L2): ≤ 20ms (95th percentile)
- ✅ Cache Miss: ≤ 100ms (95th percentile)
- ✅ Total timeout: 5 seconds max
- ✅ Rate limiting: 100 req/min per user

### 🔒 Security Testing
- ✅ JWT token validation working
- ✅ Scope authorization (read:resource, admin:all)
- ✅ User isolation (can only see own orders)
- ✅ Rate limiting enforcement
- ✅ HTTPS/TLS 1.3 communication

### 📝 Integration Testing
- ✅ End-to-end API flow
- ✅ Cache behavior validation
- ✅ MongoDB connection and queries
- ✅ Error handling scenarios
- ✅ Performance under load

### 🚀 Load Testing with k6
- ✅ 100 concurrent users for 30 seconds
- ✅ Validate response times within SLA
- ✅ Check cache hit ratio > 85%
- ✅ Monitor error rates < 1%
- ✅ Verify graceful degradation




