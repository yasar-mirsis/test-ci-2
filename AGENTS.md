# AGENTS.md — test-ci-2

This file describes the project for AI agents working on implementation issues.

## Project Context

## Stakeholders

| Role | Responsibility |
|------|----------------|
| Backend Developer | Implement the REST API endpoint |
| DevOps Engineer | Configure deployment and environment |
| QA Engineer | Test the endpoint functionality |
| Project Manager | Track progress and requirements |

## User Stories

### US-1: Implement Hello Endpoint
**As a** developer  
**I want** to expose a GET /hello endpoint  
**So that** I can verify the API is working correctly

**Acceptance Criteria:**
- [ ] GET /hello returns HTTP 200 status code
- [ ] Response body contains JSON with key "message"
- [ ] The "message" value is exactly "Hello, World!"
- [ ] Response Content-Type header is application/json
- [ ] Endpoint is accessible on the configured port

### US-2: Setup Express Server with TypeScript
**As a** developer  
**I want** to use Express with TypeScript  
**So that** I can have type-safe server code

**Acceptance Criteria:**
- [ ] Project is initialized with TypeScript configuration
- [ ] Express is installed as a dependency
- [ ] Server compiles without TypeScript errors
- [ ] Server starts successfully and listens on configured port

## Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | System must expose a single GET endpoint at path /hello | Must |
| FR-02 | GET /hello must return JSON response { "message": "Hello, World!" } | Must |
| FR-03 | Server must use Express framework | Must |
| FR-04 | Code must be written in TypeScript | Must |
| FR-05 | Server entry point must be a single file | Must |
| FR-06 | Server must listen on a configurable port (default: 3000) | Should |
| FR-07 | Server must handle graceful shutdown | Could |

## Non-Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-01 | Response time for GET /hello must be under 100ms | Must |
| NFR-02 | Server must handle at least 100 concurrent requests | Should |
| NFR-03 | Code must follow TypeScript best practices (strict mode enabled) | Must |
| NFR-04 | Project must include proper dependency management (package.json) | Must |
| NFR-05 | Server must log startup and error messages | Should |
| NFR-06 | Code must be maintainable and readable | Should |
| NFR-07 | Minimal external dependencies (only Express and TypeScript) | Should |

## Edge Cases

| ID | Edge Case | Expected Behavior |
|----|-----------|-------------------|
| EC-01 | Request with additional query parameters (e.g., /hello?name=test) | Route should still match and return standard response |
| EC-02 | Request to non-existent endpoints (e.g., /helloo) | Return 404 Not Found |
| EC-03 | Request with unsupported HTTP method to /hello (e.g., POST /hello) | Return 405 Method Not Allowed |
| EC-04 | Server receives request while shutting down | Complete in-flight requests before shutdown |
| EC-05 | Port already in use | Log error and exit gracefully |
| EC-06 | Invalid JSON in Accept header | Still return JSON response (ignore Accept header

[... truncated for brevity ...]

## Architecture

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
| C

[... truncated for brevity ...]

## Working Guidelines

- Read this file and README.md before starting any work
- Follow existing code patterns and conventions
- Write clean, production-quality code with proper error handling
- Create or update tests if a testing setup exists
- Do NOT run git commands — the pipeline handles commits and pushes
- Do NOT ask questions — you are running in an automated pipeline