# Architecture Document - test-ci-2

## System Overview

**test-ci-2** is a minimal REST API service built with Express and TypeScript. The system exposes a single health-check endpoint (`GET /hello`) that returns a JSON response confirming API availability. The architecture follows a lightweight, single-component design pattern optimized for simplicity, maintainability, and quick deployment.

**Key Characteristics:**
- Single-file server implementation
- Type-safe codebase with strict TypeScript configuration
- Environment-configurable port binding
- Graceful shutdown support
- Minimal external dependencies

## Components

### 1. Server Entry Point (`src/index.ts`)
**Responsibility:**
- Initialize Express application
- Configure middleware
- Define routes
- Handle server lifecycle (startup, shutdown)
- Manage port configuration from environment variables

**Interfaces:**
- `createApp(): Express` - Factory function to create configured Express instance
- `start(port: number): Promise<Server>` - Starts HTTP server
- `shutdown(server: Server): Promise<void>` - Graceful shutdown handler

**Dependencies:**
- Express framework
- Node.js http module (for Server type)

### 2. Route Handler (`src/routes/hello.ts`)
**Responsibility:**
- Implement GET /hello endpoint logic
- Return standardized JSON response

**Interfaces:**
- `helloHandler(req: Request, res: Response): void` - Request handler function

**Dependencies:**
- Express types (Request, Response)

### 3. Error Handler (`src/middleware/errorHandler.ts`)
**Responsibility:**
- Handle 404 for undefined routes
- Handle 405 for unsupported HTTP methods on /hello
- Handle 400 for malformed requests
- Log errors to console

**Interfaces:**
- `notFoundHandler(req: Request, res: Response): void` - 404 handler
- `methodNotAllowedHandler(req: Request, res: Response): void` - 405 handler
- `globalErrorHandler(err: Error, req: Request, res: Response, next: NextFunction): void` - Global error handler

## Data Model

This is a stateless API with no persistent data storage. The only data structures are request/response payloads.

### Response Entity: HelloResponse

| Field | Type | Description |
|-------|------|-------------|
| message | string | Fixed value: "Hello, World!" |

**Schema:**
```typescript
interface HelloResponse {
  message: string;
}
```

### Relationships
- No entity relationships (stateless endpoint)
- No database or external data sources

## API Contracts

### GET /hello

**Request:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| (none) | - | - | Endpoint accepts any query parameters (ignored) |

**Headers:**
| Header | Value | Required |
|--------|-------|----------|
| Accept | application/json | Optional (ignored) |

**Response (200 OK):**
```json
{
  "message": "Hello, World!"
}
```

| Field | Type | Description |
|-------|------|-------------|
| message | string | Fixed greeting message |

**Headers:**
| Header | Value |
|--------|-------|
| Content-Type | application/json; charset=utf-8 |
| Content-Length | (calculated) |

**Error Responses:**

| Status | Code | Response Body | Description |
|--------|------|---------------|-------------|
| 404 | Not Found | { "error": "Not Found" } | Unknown endpoint |
| 405 | Method Not Allowed | { "error": "Method Not Allowed" } | Non-GET method on /hello |
| 400 | Bad Request | { "error": "Bad Request" } | Malformed request |

### Endpoint Behavior Matrix

| Request | Expected Response |
|---------|-------------------|
| GET /hello | 200 OK, { "message": "Hello, World!" } |
| GET /hello?name=test | 200 OK, { "message": "Hello, World!" } |
| GET /helloo | 404 Not Found |
| POST /hello | 405 Method Not Allowed |
| PUT /hello | 405 Method Not Allowed |
| DELETE /hello | 405 Method Not Allowed |

## Technology Stack

| Technology | Version | Purpose | Justification |
|------------|---------|---------|---------------|
| Node.js | 18.x LTS | Runtime environment | LTS version ensures stability and long-term support |
| TypeScript | 5.x | Type-safe JavaScript | Provides compile-time type checking, improves maintainability, NFR-03 requirement |
| Express | 4.x | Web framework | Industry-standard, minimal overhead, extensive documentation, NFR-07 requirement |
| ts-node | 10.x | TypeScript execution | Enables development without pre-compilation, simplifies local testing |

### Configuration Files

| File | Purpose |
|------|---------|
| tsconfig.json | TypeScript compiler configuration with strict mode |
| package.json | Dependency management and scripts |
| .env.example | Environment variable template |

### Why This Stack?

1. **Express + TypeScript**: Combines Express's simplicity with TypeScript's type safety. Express has minimal learning curve while TypeScript prevents runtime errors.

2. **Single-file architecture**: Reduces complexity, easier to test and maintain for this scope.

3. **No database**: Stateless design eliminates data layer complexity, aligns with simple health-check use case.

4. **Minimal dependencies**: Reduces attack surface, faster startup, easier security audits.

## Data Flow

### Request Lifecycle

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ HTTP Request (GET /hello)
       ▼
┌─────────────────────────────────────┐
│         Node.js HTTP Server         │
│         (Express Framework)         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│      Route Matching Middleware      │
│      - Check path: /hello           │
│      - Check method: GET            │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│        helloHandler Route           │
│        - Generate response          │
│        - Set Content-Type header    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│         JSON Serialization          │
│         { "message": "..." }        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│      HTTP Response (200 OK)         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────┐
│   Client    │
└─────────────┘
```

### Server Startup Sequence

1. Node.js loads `src/index.ts`
2. Environment variables are read (PORT defaults to 3000)
3. Express app is created
4. Routes are registered
5. Error handlers are attached
6. HTTP server binds to configured port
7. Startup message logged to console
8. Server ready to accept requests

### Graceful Shutdown Sequence

1. SIGTERM or SIGINT signal received
2. Stop accepting new connections
3. Wait for in-flight requests to complete (max 30 seconds)
4. Close HTTP server
5. Log shutdown completion
6. Exit process with code 0

## Security Considerations

### Current Security Posture

| Area | Status | Notes |
|------|--------|-------|
| Authentication | Not Required | Per assumption #4, no auth needed |
| Authorization | Not Required | Public endpoint |
| Input Validation | Minimal | No user input accepted |
| Rate Limiting | Not Implemented | Low-risk endpoint |
| HTTPS | Not Required | Per assumption #9 |
| CORS | Not Required | Per assumption #7 |

### Security Best Practices Implemented

1. **Minimal Attack Surface**: Single endpoint reduces exposure
2. **No External Dependencies**: Reduces supply chain risks
3. **Type Safety**: TypeScript prevents many common vulnerabilities
4. **Error Handling**: Generic error messages prevent information leakage

### Recommended Future Enhancements

1. Add rate limiting middleware for production
2. Implement HTTPS with proper certificates
3. Add request size limits to prevent DoS
4. Configure CORS headers if cross-origin access needed
5. Add security headers (X-Content-Type-Options, X-Frame-Options, etc.)

## Scalability Notes

### Current Capacity

| Metric | Target |
|--------|--------|
| Concurrent Requests | 100+ (NFR-02) |
| Response Time | <100ms (NFR-01) |
| Throughput | ~1000 req/sec (estimated) |

### Scaling Strategies

#### Vertical Scaling (Current Design)
- Increase Node.js heap size via `NODE_OPTIONS`
- Use multi-core machines with PM2 or cluster module
- Optimize event loop performance

#### Horizontal Scaling (Future)
- Deploy multiple instances behind load balancer
- Use container orchestration (Kubernetes, Docker Swarm)
- Implement health checks for auto-scaling

### Bottlenecks to Monitor

1. **Event Loop Blocking**: Synchronous operations could block
   - Mitigation: Keep handlers async and non-blocking

2. **Memory Usage**: Node.js single-threaded model
   - Mitigation: Monitor heap usage, implement memory limits

3. **Connection Limits**: Default Node.js max connections
   - Mitigation: Adjust `server.maxRequestsPerSocket`

### Performance Optimization Recommendations

1. Enable gzip compression for responses
2. Use response caching headers where appropriate
3. Monitor with APM tools in production
4. Implement request logging for performance analysis

---

## Assumptions

1. **Port Configuration**: Default port 3000 unless PORT environment variable is set
2. **Node.js Version**: LTS 18.x or later
3. **Deployment**: Platform-agnostic deployment
4. **Security**: No authentication required (public endpoint)
5. **Logging**: Console logging sufficient
6. **Testing**: Tests will be created separately
7. **CORS**: Not required at this stage
8. **HTTPS**: HTTP only for now
9. **Single Instance**: No clustering required initially
10. **No Persistence**: Stateless design, no data storage
