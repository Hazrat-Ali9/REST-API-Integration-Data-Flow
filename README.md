# 🔗 REST API Integration & Data Flow

---

## 📌 Overview

**REST API Integration & Data Flow** explores how modern applications communicate, exchange information, integrate external services, and transfer data reliably across different software systems.

REST APIs provide standardized communication between frontend applications, backend services, databases, mobile applications, third-party platforms, and distributed systems.

This repository focuses on understanding the complete journey of data—from an initial client request to server-side processing, database interaction, response transformation, and delivery to the consuming application.

### Core Areas

- REST API Fundamentals and HTTP Protocols
- API Integration Architecture
- Request and Response Lifecycle
- Client-Server Communication
- HTTP Methods and Status Codes
- JSON Serialization and Deserialization
- Data Transformation and Validation
- API Authentication and Authorization
- External API Integration
- Backend and Database Connectivity
- Error Handling and Retry Strategies
- Pagination, Filtering, and Sorting
- API Rate Limiting and Caching
- Asynchronous Data Processing
- API Testing and Debugging
- Security and Performance Optimization
- Distributed Application Communication

**Core philosophy:** Build predictable, secure, maintainable, and reliable data communication between independent software systems.

## 🎯 Objectives

- Understand RESTful API architecture.
- Design consistent API communication patterns.
- Follow data across frontend, backend, and database layers.
- Integrate external APIs into applications.
- Handle HTTP requests and responses correctly.
- Validate and transform incoming and outgoing data.
- Implement authentication and authorization.
- Manage API errors and network failures.
- Improve API performance and reliability.
- Build scalable application integration workflows.
- Test and debug real-world API communication.
- Understand distributed data exchange.

## 🌐 1. REST API Fundamentals

REST (Representational State Transfer) is an architectural style for designing network-based applications.

REST APIs commonly use HTTP methods to perform operations on resources.

### HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve resources | Get users |
| POST | Create a resource | Create a user |
| PUT | Replace a resource | Replace user data |
| PATCH | Partially update a resource | Update user email |
| DELETE | Remove a resource | Delete a user |

### HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Example REST API Endpoints

```text
GET     /api/v1/users
GET     /api/v1/users/:id
POST    /api/v1/users
PUT     /api/v1/users/:id
PATCH   /api/v1/users/:id
DELETE  /api/v1/users/:id

GET     /api/v1/products
POST    /api/v1/orders
GET     /api/v1/orders/:id
```

## 🔄 2. Complete REST API Data Flow

A typical API request travels through multiple application layers.

### Request-Response Architecture

```mermaid
flowchart TD
    A[Frontend / Mobile Client] --> B[HTTP Request]
    B --> C[API Gateway / Server]
    C --> D[Authentication Middleware]
    D --> E[Request Validation]
    E --> F[Controller]
    F --> G[Business Logic / Service]
    G --> H[Repository / Data Access]
    H --> I[(Database)]
    I --> H
    H --> G
    G --> F
    F --> J[Response Transformation]
    J --> K[HTTP Response]
    K --> L[Client Application]
```

### Data Flow Lifecycle

1. The client prepares a request.
2. The client sends an HTTP request.
3. The server receives the request.
4. Middleware processes authentication and validation.
5. The controller identifies the requested operation.
6. The service executes business logic.
7. The repository communicates with the database or external system.
8. The server transforms the result.
9. The API returns an HTTP response.
10. The client processes and displays the response.

## 📡 3. API Request and Response Structure

### Example Request

```http
POST /api/v1/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

```json
{
  "name": "Hazrat Ali",
  "email": "hazrat@example.com",
  "role": "developer"
}
```

### Example Response

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": 101,
    "name": "Hazrat Ali",
    "email": "hazrat@example.com",
    "role": "developer"
  }
}
```

The response structure is illustrative. Production APIs should define and document a consistent response contract.

## 💻 4. Frontend API Integration with JavaScript

The Fetch API provides a browser-native way to communicate with HTTP endpoints.

### GET Request

```javascript
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const users = await response.json();

    console.log("Users:", users);

    return users;
  } catch (error) {
    console.error("Failed to fetch users:", error.message);
    throw error;
  }
}

getUsers();
```

### POST Request

```javascript
async function createUser(userData) {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Accept": "application/json"
        },
        body: JSON.stringify(userData)
      }
    );

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("User creation failed:", error.message);
    throw error;
  }
}

createUser({
  name: "Hazrat Ali",
  email: "hazrat@example.com"
});
```

The JSONPlaceholder service is a testing API; it does not persist real production user records.

## ⚛️ 5. React API Integration

React applications frequently retrieve remote data and maintain loading, success, and error states.

### Example: Fetch API Data with React

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Unable to load users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchUsers();

    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <div>
      <h2>Users</h2>

      {users.map((user) => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}

export default Users;
```

## 🖥️ 6. Backend API Integration with Node.js and Express

The backend receives requests, validates input, executes application logic, and returns structured responses.

### Installation

```bash
npm init -y
npm install express
```

### Example REST API Server

```javascript
const express = require("express");

const app = express();

app.use(express.json());

const users = [
  {
    id: 1,
    name: "Hazrat Ali",
    email: "hazrat@example.com"
  }
];

// GET all users
app.get("/api/v1/users", (req, res) => {
  res.status(200).json({
    success: true,
    data: users
  });
});

// GET a user by ID
app.get("/api/v1/users/:id", (req, res) => {
  const user = users.find(
    (item) => item.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found"
    });
  }

  res.status(200).json({
    success: true,
    data: user
  });
});

// CREATE a user
app.post("/api/v1/users", (req, res) => {
  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    !name.trim() ||
    typeof email !== "string" ||
    !email.trim()
  ) {
    return res.status(400).json({
      success: false,
      message: "Valid name and email are required"
    });
  }

  const user = {
    id: users.length + 1,
    name: name.trim(),
    email: email.trim()
  };

  users.push(user);

  res.status(201).json({
    success: true,
    message: "User created successfully",
    data: user
  });
});

app.listen(5000, () => {
  console.log("API server running on port 5000");
});
```

Run:

```bash
node server.js
```

**Production note:** This demonstration uses an in-memory array. Data disappears when the process restarts. A real application needs persistent database storage, robust validation, authentication, unique ID generation, centralized error handling, and appropriate concurrency controls.

## 🐍 7. REST API Integration with Python

Python applications can consume REST APIs using the `requests` library.

### Installation

```bash
pip install requests
```

### GET Request

```python
import requests

API_URL = "https://jsonplaceholder.typicode.com/users"


def fetch_users():
    try:
        response = requests.get(
            API_URL,
            timeout=10
        )

        response.raise_for_status()

        return response.json()

    except requests.RequestException as error:
        print("API request failed:", error)
        return None


users = fetch_users()

if users:
    for user in users:
        print(user["name"], user["email"])
```

### POST Request

```python
import requests

API_URL = "https://jsonplaceholder.typicode.com/users"


def create_user(name, email):
    payload = {
        "name": name,
        "email": email
    }

    try:
        response = requests.post(
            API_URL,
            json=payload,
            timeout=10
        )

        response.raise_for_status()

        return response.json()

    except requests.RequestException as error:
        print("User creation failed:", error)
        return None


result = create_user(
    "Hazrat Ali",
    "hazrat@example.com"
)

print(result)
```

## 🔌 8. External API Integration

External API integration allows applications to consume services provided by independent platforms.

### Common Integration Examples

| Integration | Purpose |
|---|---|
| Payment APIs | Process payments |
| Maps APIs | Location and geospatial services |
| Weather APIs | Weather information |
| Email APIs | Transactional email delivery |
| Authentication APIs | Identity verification |
| Cloud Storage APIs | File management |
| AI APIs | AI-powered capabilities |
| Analytics APIs | Usage and performance insights |
| Shipping APIs | Delivery tracking |
| CRM APIs | Customer information synchronization |

### External API Integration Flow

```mermaid
sequenceDiagram
    participant Client
    participant Backend
    participant ExternalAPI
    participant Database

    Client->>Backend: Submit request
    Backend->>Backend: Validate input
    Backend->>ExternalAPI: Send API request
    ExternalAPI-->>Backend: Return response
    Backend->>Backend: Validate and transform data
    Backend->>Database: Persist required data
    Database-->>Backend: Confirm operation
    Backend-->>Client: Return response
```

### Example: Third-Party API Client

```javascript
async function getExternalData(endpoint) {
  const response = await fetch(endpoint, {
    headers: {
      Accept: "application/json"
    },
    signal: AbortSignal.timeout(10000)
  });

  if (!response.ok) {
    throw new Error(
      `External API returned ${response.status}`
    );
  }

  return response.json();
}

async function main() {
  try {
    const data = await getExternalData(
      "https://jsonplaceholder.typicode.com/posts/1"
    );

    console.log(data);
  } catch (error) {
    console.error("Integration error:", error.message);
  }
}

main();
```

## 🔄 9. Data Transformation and Validation

Data transformation converts information from one structure into another while maintaining the intended meaning.

### Common Data Transformation Operations

- JSON parsing and serialization.
- Field mapping.
- Data normalization.
- Date and time conversion.
- Type conversion.
- Data filtering.
- Data aggregation.
- Schema validation.
- Null and missing-value handling.
- Response formatting.

### Example: Transform API Response

```javascript
function transformUser(apiUser) {
  return {
    userId: apiUser.id,
    fullName: apiUser.name,
    contact: {
      email: apiUser.email,
      phone: apiUser.phone
    },
    location: {
      city: apiUser.address?.city ?? null,
      country: "Unknown"
    }
  };
}

const apiUser = {
  id: 101,
  name: "Hazrat Ali",
  email: "hazrat@example.com",
  phone: "+8801000000000",
  address: {
    city: "Dhaka"
  }
};

console.log(transformUser(apiUser));
```

### Data Flow Transformation

```mermaid
flowchart LR
    A[External JSON] --> B[Parse]
    B --> C[Validate]
    C --> D[Normalize]
    D --> E[Business Transformation]
    E --> F[Application Data Model]
    F --> G[Database or Client]
```

## 🔐 10. API Authentication and Authorization

Authentication verifies identity, while authorization determines which resources or operations that identity may access.

### Common Authentication Methods

- API keys.
- Bearer tokens.
- JSON Web Tokens (JWT).
- OAuth 2.0.
- OpenID Connect (OIDC).
- Session-based authentication.
- Mutual TLS for appropriate service-to-service scenarios.

### Bearer Token Request

```javascript
async function getProtectedData(accessToken) {
  const response = await fetch(
    "https://api.example.com/api/v1/profile",
    {
      headers: {
        Authorization: `Bearer ${accessToken}`,
        Accept: "application/json"
      }
    }
  );

  if (!response.ok) {
    throw new Error(
      `Authorization request failed: ${response.status}`
    );
  }

  return response.json();
}
```

Security principles:

- Never hardcode production secrets in source code.
- Use HTTPS for sensitive API communication.
- Store credentials in appropriate secret-management systems.
- Validate token signatures, issuer, audience, and expiration.
- Apply authorization checks on the server.
- Rotate credentials when necessary.
- Avoid exposing access tokens in logs or URLs.
- Apply least-privilege access policies.

## 🛡️ 11. API Error Handling

Reliable integrations must handle both HTTP errors and network-level failures.

### Common API Failure Scenarios

| Failure | Recommended Handling |
|---|---|
| Network unavailable | Handle connection failure |
| Request timeout | Apply bounded timeout |
| HTTP 400 | Correct invalid input |
| HTTP 401 | Reauthenticate when appropriate |
| HTTP 403 | Check authorization |
| HTTP 404 | Handle missing resource |
| HTTP 409 | Resolve resource conflict |
| HTTP 429 | Respect rate limits |
| HTTP 500 | Handle server failure |
| HTTP 503 | Retry according to policy |

### Example: Centralized API Client

```javascript
async function apiRequest(url, options = {}) {
  const response = await fetch(url, {
    ...options,
    headers: {
      Accept: "application/json",
      ...options.headers
    },
    signal: options.signal ?? AbortSignal.timeout(10000)
  });

  const contentType = response.headers.get("content-type");

  const data = contentType?.includes("application/json")
    ? await response.json()
    : await response.text();

  if (!response.ok) {
    const error = new Error(
      data?.message || `HTTP ${response.status}`
    );

    error.status = response.status;
    error.data = data;

    throw error;
  }

  return data;
}
```

## 📄 12. Pagination, Filtering and Sorting

Large datasets should be transferred efficiently rather than returning every record in a single response.

### Pagination Example

```http
GET /api/v1/products?page=2&limit=20
```

### Filtering Example

```http
GET /api/v1/products?category=electronics&status=active
```

### Sorting Example

```http
GET /api/v1/products?sortBy=price&order=asc
```

### Example Pagination Function

```javascript
async function fetchProducts(page = 1, limit = 20) {
  const params = new URLSearchParams({
    page: String(page),
    limit: String(limit)
  });

  const response = await fetch(
    `/api/v1/products?${params.toString()}`
  );

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

Pagination contracts should define page boundaries, maximum page size, ordering, and behavior when records change during traversal. Cursor pagination can be preferable for large or frequently changing datasets.

## ⚡ 13. API Performance Optimization

Performance improvements should be guided by measurement.

### Optimization Techniques

- Response caching.
- Database query optimization.
- Efficient serialization.
- Connection pooling.
- Pagination.
- Compression.
- CDN usage.
- Rate limiting.
- Asynchronous processing.
- Reduced payload sizes.
- Proper indexing.
- Request batching where appropriate.

### Example: Basic Response Cache

```javascript
const cache = new Map();

function getCachedData(key) {
  const entry = cache.get(key);

  if (!entry) return null;

  if (Date.now() > entry.expiresAt) {
    cache.delete(key);
    return null;
  }

  return entry.value;
}

function setCachedData(key, value, ttlMs = 30000) {
  cache.set(key, {
    value,
    expiresAt: Date.now() + ttlMs
  });
}
```

This is a simple in-memory example. Production caching requires memory limits, invalidation policies, appropriate cache keys, and potentially a distributed cache such as Redis.

## 🔁 14. Retry, Timeout and Rate Limiting

Network failures and temporary service unavailability are common in distributed systems.

### Integration Reliability Strategies

- Set explicit request timeouts.
- Retry transient failures selectively.
- Use exponential backoff and jitter.
- Respect `Retry-After` headers.
- Avoid retrying permanent client errors.
- Use idempotency keys for repeatable operations where supported.
- Apply circuit breakers when appropriate.
- Monitor failure rates and latency.

### Example: Exponential Backoff

```javascript
function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function retryRequest(operation, maxAttempts = 3) {
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      const finalAttempt = attempt === maxAttempts - 1;

      if (finalAttempt) {
        throw error;
      }

      const delay = Math.min(
        1000 * (2 ** attempt),
        8000
      );

      await sleep(delay + Math.random() * 250);
    }
  }
}
```

Use this only with an operation-specific retry policy. It should not blindly retry non-idempotent requests or permanent failures.

## 🗄️ 15. API and Database Integration

Backend applications commonly use a data-access layer to connect API operations with persistent storage.

### Database Integration Flow

```mermaid
flowchart TD
    A[Client Request] --> B[Express Route]
    B --> C[Controller]
    C --> D[Service Layer]
    D --> E[Repository Layer]
    E --> F[(PostgreSQL)]
    F --> E
    E --> D
    D --> G[Response DTO]
    G --> H[Client Response]
```

### Example: PostgreSQL Query with Node.js

Install:

```bash
npm install pg
```

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
  connectionTimeoutMillis: 5000
});

async function findUserById(userId) {
  const result = await pool.query(
    "SELECT id, name, email FROM users WHERE id = $1",
    [userId]
  );

  return result.rows[0] ?? null;
}

module.exports = {
  findUserById,
  pool
};
```

Use parameterized queries to reduce SQL injection risk. Production configuration should include secure connection settings, secret management, pool lifecycle management, and database migrations.

## 🧪 16. REST API Testing and Debugging

Testing verifies that an API behaves correctly across normal and failure scenarios.

### Testing Categories

| Testing Type | Purpose |
|---|---|
| Unit Testing | Validate individual functions |
| Integration Testing | Verify connected components |
| API Testing | Verify endpoints and contracts |
| Contract Testing | Verify consumer-provider compatibility |
| Load Testing | Evaluate performance under load |
| Security Testing | Identify vulnerabilities |
| End-to-End Testing | Validate complete workflows |

### Example: API Test with Jest and Supertest

Install:

```bash
npm install --save-dev jest supertest
```

```javascript
const request = require("supertest");
const express = require("express");

const app = express();

app.use(express.json());

app.get("/api/health", (req, res) => {
  res.status(200).json({
    success: true,
    message: "API is healthy"
  });
});

describe("Health API", () => {
  test("should return healthy response", async () => {
    const response = await request(app)
      .get("/api/health");

    expect(response.status).toBe(200);
    expect(response.body.success).toBe(true);
  });
});
```

This test demonstrates a small isolated Express application. A production test suite should import the actual application and test its real routes, middleware, and dependencies.

## 📊 17. API Monitoring and Observability

Observability helps engineers understand how API integrations behave in production.

### Important Metrics

- Request volume.
- Response latency.
- Error rate.
- HTTP status distribution.
- External service availability.
- Timeout frequency.
- Retry frequency.
- Database query duration.
- Rate-limit responses.
- Throughput.
- Resource utilization.

### Monitoring Architecture

```mermaid
flowchart TD
    A[API Application] --> B[Structured Logs]
    A --> C[Metrics]
    A --> D[Distributed Traces]
    B --> E[Observability Platform]
    C --> E
    D --> E
    E --> F[Dashboards]
    E --> G[Alerts]
    G --> H[Incident Response]
```

Consider OpenTelemetry for vendor-neutral traces, metrics, and logs instrumentation.

## 🏗️ 18. API Integration Architecture Patterns

| Pattern | Purpose |
|---|---|
| Direct Integration | Connect one service to another |
| API Gateway | Centralize API entry points |
| Backend for Frontend | Tailor APIs to client applications |
| Adapter Pattern | Normalize external service interfaces |
| Anti-Corruption Layer | Protect internal domain models |
| Webhook Integration | Receive event notifications |
| Event-Driven Integration | Communicate through events |
| API Aggregation | Combine multiple service responses |
| Service-to-Service Integration | Enable backend communication |

### Integration Architecture

```mermaid
flowchart TB
    A[Web Application]
    B[Mobile Application]
    C[External Consumer]

    A --> D[API Gateway]
    B --> D
    C --> D

    D --> E[User Service]
    D --> F[Order Service]
    D --> G[Payment Adapter]

    E --> H[(User Database)]
    F --> I[(Order Database)]
    G --> J[External Payment Provider]
```

## 📁 19. Recommended Repository Structure

```text
REST-API-Integration-Data-Flow/
│
├── README.md
│
├── 01-rest-api-fundamentals/
│   ├── rest-architecture.md
│   ├── http-methods.md
│   └── status-codes.md
│
├── 02-request-response/
│   ├── request-structure.md
│   ├── response-structure.md
│   └── lifecycle.md
│
├── 03-frontend-integration/
│   ├── fetch-api/
│   ├── react-integration/
│   └── error-states/
│
├── 04-backend-integration/
│   ├── node-express/
│   ├── python-requests/
│   └── service-layer/
│
├── 05-data-transformation/
│   ├── json-serialization.md
│   ├── validation.md
│   └── data-mapping.md
│
├── 06-authentication-security/
│   ├── api-keys.md
│   ├── jwt-authentication.md
│   ├── oauth2.md
│   └── api-security.md
│
├── 07-external-api-integration/
│   ├── payment-integration/
│   ├── third-party-services/
│   └── webhooks/
│
├── 08-database-integration/
│   ├── postgresql/
│   ├── mongodb/
│   └── data-access-layer/
│
├── 09-error-handling/
│   ├── retries.md
│   ├── timeout.md
│   └── rate-limiting.md
│
├── 10-testing-debugging/
│   ├── unit-testing/
│   ├── integration-testing/
│   └── api-contract-testing/
│
├── 11-performance-observability/
│   ├── caching.md
│   ├── optimization.md
│   └── monitoring.md
│
├── 12-projects/
│   ├── api-integration-platform/
│   ├── external-api-aggregator/
│   └── real-time-data-dashboard/
│
└── docs/
    ├── architecture.md
    ├── contribution.md
    └── resources.md
```

## 🚀 20. Real-World Project Ideas

1. **Multi-Source API Integration Platform** — Collect and normalize data from multiple external APIs.
2. **API Aggregation Service** — Combine responses from independent backend services.
3. **Payment API Integration** — Build a secure payment-provider integration workflow.
4. **Real-Time Data Dashboard** — Retrieve and display data from multiple services.
5. **API Synchronization Engine** — Synchronize information between separate applications.
6. **Webhook Processing System** — Receive, validate, and process external event notifications.
7. **API Monitoring Dashboard** — Track request latency, failures, and availability.
8. **External Service Adapter** — Normalize different third-party API response formats.
9. **API Gateway Implementation** — Centralize routing, authentication, and rate limiting.
10. **Data Transformation Pipeline** — Validate, normalize, and map data between systems.
11. **Resilient API Client Library** — Implement timeouts, retry policies, and structured errors.
12. **Backend Integration Testing Platform** — Verify API contracts and integration workflows.

## 🗺️ 21. Learning Roadmap

- [ ] REST API fundamentals
- [ ] HTTP methods and status codes
- [ ] Request and response structures
- [ ] JSON serialization and parsing
- [ ] JavaScript Fetch API
- [ ] React API integration
- [ ] Node.js and Express API development
- [ ] Python API consumption
- [ ] Backend and database integration
- [ ] External API integration
- [ ] Authentication and authorization
- [ ] Data transformation and validation
- [ ] API error handling
- [ ] Pagination, filtering, and sorting
- [ ] Timeout and retry strategies
- [ ] API security
- [ ] Caching and rate limiting
- [ ] API testing and debugging
- [ ] Monitoring and observability
- [ ] Distributed integration patterns
- [ ] Real-world integration projects

## 📚 22. Official Documentation & Learning Resources

- [MDN — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [MDN — Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN — HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [REST API Tutorial](https://restfulapi.net/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Swagger Documentation](https://swagger.io/docs/)
- [Postman Learning Center](https://learning.postman.com/)
- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [Python Requests Documentation](https://requests.readthedocs.io/)
- [OWASP API Security](https://owasp.org/www-project-api-security/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

## 🤝 Contributing

Contributions are welcome!

You can contribute by:

- Adding REST API integration examples.
- Improving request-response documentation.
- Sharing practical data flow diagrams.
- Contributing reusable API clients.
- Adding authentication examples.
- Improving error-handling strategies.
- Sharing API testing examples.
- Documenting real-world integration patterns.
- Adding performance and security improvements.

### Contribution Workflow

1. Fork this repository.
2. Create a feature branch.
3. Add your contribution.
4. Test code examples.
5. Update relevant documentation.
6. Commit with a meaningful message.
7. Submit a pull request.

## 👨‍💻 Author

**Hazrat Ali**  

Software Engineer | Full-Stack Developer | Backend Engineering Enthusiast | AI/ML Researcher

- GitHub: [@Hazrat-Ali9](https://github.com/Hazrat-Ali9)
- Portfolio: [hazratali.dev](https://hazratali.dev/)
- LinkedIn: [Hazrat Ali](https://www.linkedin.com/in/hazratali9/)

---

