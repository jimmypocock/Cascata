# RightHook 🥊

## Professional Webhook Delivery Service Built in Rust

### Executive Summary

Build a production-grade webhook delivery service that guarantees reliable event delivery with automatic retries, exponential backoff, and unique database trigger capabilities. RightHook combines traditional HTTP webhook ingestion with PostgreSQL LISTEN/NOTIFY for automatic database-driven webhooks - a feature rarely found in existing solutions.

**Core Value Proposition:** Never lose an event. Automatic webhooks from database changes. Zero vendor lock-in. One simple binary.

**Tagline:** "Webhooks that land every time" 🥊

---

## Project Context & Problem Space

### The Problem

- **Webhook implementations suck**: Most companies build unreliable webhook systems
- **No retry logic**: Single failure = lost event
- **No monitoring**: Can't tell if webhooks are failing
- **Database disconnection**: Apps write to DB but webhooks require separate API calls
- **Vendor lock-in**: Existing services are expensive SaaS products

### The RightHook Solution

- **Guaranteed delivery**: Exponential backoff with configurable retries
- **Database triggers**: Automatic webhooks from PostgreSQL changes (killer feature!)
- **Single binary**: Deploy anywhere, no complex infrastructure
- **Open source**: Free, self-hosted, no vendor lock-in
- **Professional grade**: HMAC signatures, rate limiting, ordering guarantees

### Target Users

- **Primary**: Developers building SaaS products who need webhooks
- **Secondary**: Teams wanting to trigger webhooks from database changes
- **Tertiary**: Open source community looking for Stripe-quality webhooks

---

## Technical Architecture

### System Overview

```
┌─────────────────────┐         ┌───────────────────────────┐
│   HTTP Clients      │────────▶│                           │
│   (Your Apps)       │  POST   │       RightHook          │
└─────────────────────┘         │    (Single Binary)       │
                                │                           │
┌─────────────────────┐         │  ┌───────────────────┐   │
│    PostgreSQL       │────────▶│  │   HTTP Server     │   │
│  Database Events    │ LISTEN  │  │   (Axum)          │   │
│  (Your Database)    │         │  ├───────────────────┤   │
└─────────────────────┘         │  │   Queue Worker    │   │
                                │  │   (Background)     │   │
┌─────────────────────┐         │  ├───────────────────┤   │
│    CLI Client       │────────▶│  │   DB Listener     │   │
│   (Management)      │         │  │   (LISTEN/NOTIFY)  │   │
└─────────────────────┘         │  ├───────────────────┤   │
                                │  │   Storage Layer   │   │
                                │  │   (PostgreSQL)     │   │
                                │  └───────────────────┘   │
                                │                           │
                                └────────────┬──────────────┘
                                             │
                                             ▼
                                ┌────────────────────────┐
                                │   Target Endpoints     │
                                │   (Customer Webhooks)  │
                                └────────────────────────┘
```

### Component Communication

Understanding how components interact is crucial for implementation:

```
INTERNAL COMPONENT COMMUNICATION:

1. HTTP Server → Shared Database
   - Receives event via POST /events
   - Writes to `events` table with unique ID
   - Creates `webhook_deliveries` record with status="pending"
   - Returns event ID to caller immediately

2. Delivery Worker → Shared Database
   - Polls `webhook_deliveries` WHERE status IN ('pending', 'retrying')
   - Orders by next_retry_at to maintain delivery order
   - Attempts HTTP delivery to endpoint URL
   - Updates status: 'delivered' on success, 'retrying' on failure
   - Calculates next_retry_at using exponential backoff

3. Database Listener → Shared Database
   - LISTEN on 'webhook_event' PostgreSQL channel
   - Receives NOTIFY from database triggers (e.g., order status changes)
   - Parses notification payload to extract table, action, and data
   - Creates event in `events` table with type like "orders.update"
   - Creates delivery records for all matching endpoints

IMPORTANT: All three components run in the SAME PROCESS as separate Tokio tasks!
They share the same database connection pool and configuration.
```

### Core Components

```rust
// Main components structure
src/
├── server/          // HTTP server (Axum)
│   ├── routes.rs    // API endpoints
│   └── middleware.rs // Auth, rate limiting
├── worker/          // Background delivery worker
│   ├── delivery.rs  // Webhook delivery logic
│   └── retry.rs     // Exponential backoff
├── listener/        // Database event listener
│   ├── postgres.rs  // LISTEN/NOTIFY handler
│   └── parser.rs    // Event extraction
├── storage/         // Data persistence
│   ├── models.rs    // Domain models
│   └── queries.rs   // SQL operations
└── cli/            // CLI management tool
    └── commands.rs  // Admin commands
```

---

## Data Structures

### Event Model

```rust
// Core event structure
#[derive(Serialize, Deserialize, Debug)]
pub struct Event {
    pub id: Uuid,                    // Unique event ID
    pub event_type: String,          // e.g., "order.completed"
    pub data: serde_json::Value,     // Flexible JSON payload
    pub metadata: Option<Metadata>,  // Optional metadata
    pub created_at: DateTime<Utc>,
}

#[derive(Serialize, Deserialize, Debug)]
pub struct Metadata {
    pub source: String,              // "http" or "database"
    pub correlation_id: Option<String>,
    pub user_id: Option<String>,
    pub custom: Option<serde_json::Value>,
}
```

### Webhook Configuration

```rust
#[derive(Debug, Clone)]
pub struct WebhookEndpoint {
    pub id: Uuid,
    pub url: String,
    pub secret: Option<String>,      // For HMAC signatures
    pub event_types: Vec<String>,    // Events to receive
    pub active: bool,
    pub max_retries: u32,
    pub timeout_seconds: u32,
    pub created_at: DateTime<Utc>,
}

#[derive(Debug)]
pub struct WebhookDelivery {
    pub id: Uuid,
    pub event_id: Uuid,
    pub endpoint_id: Uuid,
    pub status: DeliveryStatus,
    pub attempts: u32,
    pub next_retry_at: Option<DateTime<Utc>>,
    pub response_code: Option<u16>,
    pub response_body: Option<String>,
    pub delivered_at: Option<DateTime<Utc>>,
}

#[derive(Debug, PartialEq)]
pub enum DeliveryStatus {
    Pending,
    Delivered,
    Failed,
    Retrying,
}
```

### Database Schema

```sql
-- Events table
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type VARCHAR(255) NOT NULL,
    data JSONB NOT NULL,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_event_type (event_type),
    INDEX idx_created_at (created_at)
);

-- Webhook endpoints
CREATE TABLE webhook_endpoints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    url TEXT NOT NULL,
    secret TEXT,
    event_types TEXT[] NOT NULL,
    active BOOLEAN DEFAULT true,
    max_retries INTEGER DEFAULT 5,
    timeout_seconds INTEGER DEFAULT 30,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Delivery attempts
CREATE TABLE webhook_deliveries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID REFERENCES events(id),
    endpoint_id UUID REFERENCES webhook_endpoints(id),
    status VARCHAR(20) NOT NULL,
    attempts INTEGER DEFAULT 0,
    next_retry_at TIMESTAMPTZ,
    response_code INTEGER,
    response_body TEXT,
    delivered_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_status_retry (status, next_retry_at),
    INDEX idx_event_endpoint (event_id, endpoint_id)
);

-- Database trigger for automatic webhooks
CREATE OR REPLACE FUNCTION notify_event() RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        'webhook_event',
        json_build_object(
            'table', TG_TABLE_NAME,
            'action', TG_OP,
            'data', row_to_json(NEW)
        )::text
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Example: Auto-webhook when orders complete
CREATE TRIGGER order_completed_webhook
    AFTER UPDATE ON orders
    WHEN (OLD.status != 'completed' AND NEW.status = 'completed')
    EXECUTE FUNCTION notify_event();
```

---

## Technology Stack

### Core Dependencies

#### **Rust** (Latest Stable)

The language choice for performance, safety, and learning.

- **Why:** Memory safety, zero-cost abstractions, excellent async support
- **Version:** 1.75+ (latest stable)
- **Resources:**
  - [Rust Book](https://doc.rust-lang.org/book/)
  - [Async Book](https://rust-lang.github.io/async-book/)

#### **Tokio** (Async Runtime)

The async runtime powering all concurrent operations.

- **Why:** Industry standard, comprehensive ecosystem, excellent performance
- **Features:** Multi-threaded runtime, timers, async I/O
- **Resources:**
  - [Tokio Tutorial](https://tokio.rs/tokio/tutorial)
  - [Mini-Redis Example](https://github.com/tokio-rs/mini-redis)

#### **Axum** (Web Framework)

Modern web framework built on Tokio and Tower.

- **Why:** Type-safe routing, excellent error handling, from Tokio team
- **Features:** Extractors, middleware, WebSockets
- **Resources:**
  - [Axum Documentation](https://docs.rs/axum/latest/axum/)
  - [Examples](https://github.com/tokio-rs/axum/tree/main/examples)

#### **SQLx** (Database Driver)

Compile-time checked SQL queries with async support.

- **Why:** SQL queries verified at compile time, pure Rust, async native
- **Features:** Migrations, connection pooling, prepared statements
- **Resources:**
  - [SQLx Book](https://github.com/launchbadge/sqlx)
  - [Query Examples](https://github.com/launchbadge/sqlx/tree/master/examples)

#### **Serde** (Serialization)

The standard serialization framework.

- **Why:** De facto standard, extensive format support, derive macros
- **Resources:**
  - [Serde Documentation](https://serde.rs/)

#### **Clap** (CLI Framework)

Command-line argument parsing.

- **Why:** Declarative, automatic help generation, subcommands
- **Resources:**
  - [Clap Documentation](https://docs.rs/clap/latest/clap/)

### Supporting Libraries

- **reqwest**: HTTP client for webhook delivery
- **tower**: Middleware and service composition
- **tracing**: Structured logging and diagnostics
- **uuid**: UUID generation and parsing
- **chrono**: Date/time handling
- **hmac & sha2**: Webhook signatures
- **config**: Configuration management
- **thiserror**: Error handling
- **anyhow**: Error handling in applications

---

## Feature Implementation

### Core Features (Week 1)

#### 1. Event Ingestion API

```rust
// POST /events
async fn create_event(
    State(app): State<AppState>,
    Json(payload): Json<CreateEventRequest>,
) -> Result<Json<Event>, AppError> {
    // Validate event
    // Store in database
    // Queue for delivery
    // Return event with ID
}
```

#### 2. Database Listener

```rust
// PostgreSQL LISTEN/NOTIFY handler
async fn listen_for_database_events(pool: PgPool) {
    let mut listener = PgListener::connect_with(&pool).await?;
    listener.listen("webhook_event").await?;
    
    while let Some(notification) = listener.recv().await? {
        let event: DatabaseEvent = serde_json::from_str(&notification.payload)?;
        // Convert to webhook event
        // Queue for delivery
    }
}
```

#### 3. Delivery Worker

```rust
// Background worker with exponential backoff
async fn delivery_worker(app: AppState) {
    loop {
        // Fetch pending deliveries
        // Attempt delivery
        // Handle success/failure
        // Schedule retries with exponential backoff
        
        tokio::time::sleep(Duration::from_secs(1)).await;
    }
}
```

#### 4. HMAC Signatures

```rust
// Generate signature like Stripe
fn generate_signature(payload: &[u8], secret: &str) -> String {
    let mut mac = Hmac::<Sha256>::new_from_slice(secret.as_bytes()).unwrap();
    mac.update(payload);
    format!("sha256={}", hex::encode(mac.finalize().into_bytes()))
}
```

### Professional Features (Week 2)

#### 5. Rate Limiting

```rust
// Per-endpoint rate limiting
#[derive(Clone)]
struct RateLimiter {
    limiters: Arc<DashMap<Uuid, Governor<NotKeyed, InMemoryState>>>,
}
```

#### 6. Ordering Guarantees

```rust
// Ensure events delivered in order per endpoint
struct OrderedDelivery {
    // Track last delivered event ID per endpoint
    // Queue events if previous not yet delivered
}
```

#### 7. CLI Management Tool

```bash
# Webhook management
righthook endpoint create --url https://api.example.com/webhook
righthook endpoint list
righthook endpoint delete <id>

# Event operations  
righthook event send --type "user.created" --data '{"id": 123}'
righthook event list --status failed
righthook event replay <event-id>

# Monitoring
righthook stats
righthook health
```

### Polish Features (Week 3)

#### 8. OpenAPI Documentation

```yaml
openapi: 3.0.0
info:
  title: RightHook API
  version: 1.0.0
paths:
  /events:
    post:
      summary: Create a webhook event
      # ... full OpenAPI spec
```

#### 9. Metrics Endpoint

```rust
// Prometheus-compatible metrics
async fn metrics() -> String {
    format!(
        "# HELP webhook_events_total Total webhook events\n\
         # TYPE webhook_events_total counter\n\
         webhook_events_total {}\n\
         # HELP webhook_deliveries_total Total delivery attempts\n\
         # TYPE webhook_deliveries_total counter\n\
         webhook_deliveries_total {}\n",
        EVENTS_COUNTER.get(),
        DELIVERIES_COUNTER.get()
    )
}
```

---

## Implementation Roadmap

### Week 1: Core Functionality

**Goal:** Working webhook delivery with database triggers

- **Day 1-2:** Project setup, database schema, basic Axum server
- **Day 3-4:** Event ingestion API, storage layer with SQLx
- **Day 5-6:** Delivery worker with retries and exponential backoff
- **Day 7:** Database LISTEN/NOTIFY implementation

### Week 2: Professional Features

**Goal:** Production-ready features

- **Day 8-9:** HMAC signatures and webhook verification
- **Day 10:** Rate limiting and ordering guarantees
- **Day 11-12:** CLI tool with Clap
- **Day 13:** Error handling and logging improvements
- **Day 14:** Integration testing

### Week 3: Open Source Ready

**Goal:** Polish for public release

- **Day 15-16:** Docker packaging and docker-compose
- **Day 17:** OpenAPI documentation
- **Day 18:** Metrics and health endpoints
- **Day 19:** README, examples, and documentation
- **Day 20-21:** Performance optimization and load testing

---

## Development Setup

### Quick Start

```bash
# Clone and setup
git clone https://github.com/yourusername/righthook
cd righthook

# Install Rust (if needed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Setup PostgreSQL
docker run -d \
  --name righthook-postgres \
  -e POSTGRES_PASSWORD=righthook \
  -e POSTGRES_DB=righthook \
  -p 5432:5432 \
  postgres:15

# Configure environment
cp .env.example .env
# Edit .env with your settings

# Run migrations
sqlx migrate run

# Build and run
cargo build --release
cargo run

# Or watch for changes during development
cargo install cargo-watch
cargo watch -x run
```

### Project Structure

```
righthook/
├── src/
│   ├── main.rs           // Entry point
│   ├── config.rs         // Configuration
│   ├── error.rs          // Error types
│   ├── server/           // HTTP server
│   ├── worker/           // Background worker
│   ├── listener/         // DB listener
│   ├── storage/          // Database layer
│   └── cli/              // CLI tool
├── migrations/           // SQL migrations
├── tests/               // Integration tests
├── benches/             // Performance benchmarks
├── Cargo.toml           // Dependencies
├── Dockerfile           // Container image
├── docker-compose.yml   // Local development
└── README.md            // Documentation
```

---

## Testing Strategy

### Unit Tests

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_exponential_backoff() {
        let delays = calculate_backoff_delays(5);
        assert_eq!(delays, vec![1, 2, 4, 8, 16]);
    }

    #[tokio::test]
    async fn test_hmac_signature() {
        let payload = b"test payload";
        let secret = "webhook_secret";
        let signature = generate_signature(payload, secret);
        assert!(verify_signature(payload, &signature, secret));
    }
}
```

### Integration Tests

```rust
// tests/integration.rs
#[tokio::test]
async fn test_webhook_delivery_flow() {
    // Start test server
    let app = create_test_app().await;
    
    // Create webhook endpoint
    let endpoint = create_endpoint(&app, "http://localhost:8080/webhook").await;
    
    // Send event
    let event = send_event(&app, "test.event", json!({"foo": "bar"})).await;
    
    // Verify delivery
    assert_delivery_successful(&app, event.id, endpoint.id).await;
}
```

### Load Testing

```bash
# Using drill for load testing
drill --benchmark drill.yml --stats

# drill.yml
concurrency: 100
base: 'http://localhost:8000'
iterations: 10000
plans:
  - name: Create Event
    request:
      method: POST
      url: /events
      body: '{"type": "load.test", "data": {}}'
```

---

## Deployment

### Docker Deployment

```dockerfile
# Multi-stage build for small image
FROM rust:1.75 as builder
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
COPY migrations ./migrations
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/righthook /usr/local/bin/
COPY --from=builder /app/migrations /migrations
EXPOSE 8000
CMD ["righthook"]
```

### Docker Compose

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: righthook
      POSTGRES_PASSWORD: righthook
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  righthook:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://postgres:righthook@postgres/righthook
    depends_on:
      - postgres
      
volumes:
  postgres_data:
```

### Production Deployment Options

#### Railway (Recommended for simplicity)

```bash
# Install Railway CLI
railway login
railway init
railway add
railway up
```

#### AWS ECS

```bash
# Build and push to ECR
aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_URI
docker build -t righthook .
docker tag righthook:latest $ECR_URI/righthook:latest
docker push $ECR_URI/righthook:latest
```

#### Kubernetes (Optional manifests provided)

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: righthook
spec:
  replicas: 3
  selector:
    matchLabels:
      app: righthook
  template:
    metadata:
      labels:
        app: righthook
    spec:
      containers:
      - name: righthook
        image: righthook:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: righthook-secrets
              key: database-url
```

---

## Configuration

### Environment Variables

```bash
# .env file
DATABASE_URL=postgres://postgres:password@localhost/righthook
SERVER_HOST=0.0.0.0
SERVER_PORT=8000
WORKER_THREADS=4
MAX_RETRIES=5
RETRY_BACKOFF_BASE=2
LOG_LEVEL=info
```

### Configuration File (Optional)

```toml
# righthook.toml
[server]
host = "0.0.0.0"
port = 8000

[database]
url = "postgres://localhost/righthook"
max_connections = 10

[worker]
threads = 4
batch_size = 100
poll_interval = 1

[delivery]
max_retries = 5
timeout_seconds = 30
backoff_multiplier = 2
```

---

## Monitoring & Operations

### Health Check

```rust
// GET /health
async fn health(State(app): State<AppState>) -> Json<HealthResponse> {
    Json(HealthResponse {
        status: "healthy",
        version: env!("CARGO_PKG_VERSION"),
        database: check_database(&app.pool).await,
        worker: app.worker_status(),
    })
}
```

### Logging

```rust
// Structured logging with tracing
tracing::info!(
    event_id = %event.id,
    endpoint_id = %endpoint.id,
    attempts = delivery.attempts,
    "Webhook delivery successful"
);
```

### Metrics

- Events received per second
- Delivery success rate
- Average delivery latency
- Queue depth
- Worker utilization
- Database connection pool stats

---

## API Reference

### Event Management

#### Create Event

```http
POST /events
Content-Type: application/json

{
  "type": "order.completed",
  "data": {
    "order_id": "12345",
    "amount": 99.99
  },
  "metadata": {
    "user_id": "user_123"
  }
}

Response: 201 Created
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "order.completed",
  "data": {...},
  "metadata": {...},
  "created_at": "2024-01-15T09:30:00Z"
}
```

#### List Events

```http
GET /events?type=order.completed&limit=10

Response: 200 OK
{
  "events": [...],
  "total": 150,
  "page": 1
}
```

### Endpoint Management

#### Register Webhook Endpoint

```http
POST /endpoints
Content-Type: application/json

{
  "url": "https://api.example.com/webhook",
  "event_types": ["order.completed", "order.cancelled"],
  "secret": "whsec_abc123"
}

Response: 201 Created
{
  "id": "660e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.example.com/webhook",
  "event_types": ["order.completed", "order.cancelled"],
  "active": true,
  "created_at": "2024-01-15T09:30:00Z"
}
```

---

## Security Considerations

### HMAC Signature Verification

Every webhook includes a signature header:

```
X-RightHook-Signature: sha256=3b15c5d50b8c2e0c91c58b3d5d1a5f8a7e9c4f2d6e8a1b3c5d7e9f1a3b5c7d9e
```

### Rate Limiting

- Per-endpoint: 100 requests per minute default
- Configurable per endpoint
- Returns 429 Too Many Requests when exceeded

### Authentication

- API key authentication for management endpoints
- Optional JWT support for advanced use cases

### Data Privacy

- No PII in logs by default
- Configurable data retention policies
- GDPR-compliant data deletion

---

## Performance Targets

### Benchmarks

- **Event ingestion**: 10,000 events/second
- **Delivery throughput**: 5,000 webhooks/second
- **Latency**: < 100ms p99 for event ingestion
- **Database queries**: < 10ms p99
- **Memory usage**: < 100MB for 10,000 concurrent deliveries

### Optimization Strategies

- Connection pooling for HTTP clients
- Batch processing for database operations
- Smart retry scheduling to avoid thundering herd
- Circuit breaker pattern for failing endpoints

---

## Learning Outcomes

### Rust Concepts Mastered

- **Async/Await**: Deep understanding of Tokio and futures
- **Error Handling**: Result types, custom errors, error propagation
- **Ownership**: Borrowing, lifetimes, smart pointers
- **Traits**: Define interfaces, implement for types
- **Testing**: Unit, integration, and performance testing
- **Performance**: Profiling, optimization, benchmarking

### Architectural Patterns

- **Clean Architecture**: Separation of concerns
- **Repository Pattern**: Abstract database access
- **Worker Pattern**: Background job processing
- **Circuit Breaker**: Fault tolerance
- **Exponential Backoff**: Retry strategies

### Production Skills

- **Database Integration**: PostgreSQL, migrations, connection pooling
- **HTTP Services**: REST APIs, middleware, routing
- **Observability**: Logging, metrics, tracing
- **Deployment**: Docker, CI/CD, cloud platforms
- **Documentation**: API docs, README, examples

---

## Success Metrics

### Technical Success

- ✅ Zero message loss
- ✅ 99.99% delivery success rate
- ✅ Sub-second event to delivery latency
- ✅ Handles 10,000+ events per second

### Open Source Success

- ✅ Comprehensive documentation
- ✅ Easy 5-minute setup
- ✅ GitHub stars and community adoption
- ✅ Production use by real companies

### Learning Success

- ✅ Deep understanding of async Rust
- ✅ Production-grade code quality
- ✅ Confidence to build more Rust projects
- ✅ Portfolio piece demonstrating expertise

---

## Resources & References

### Documentation

- [Repository](https://github.com/yourusername/righthook)
- [API Reference](./docs/api.md)
- [Architecture Guide](./docs/architecture.md)
- [Contributing Guide](./CONTRIBUTING.md)

### Rust Resources

- [Rust Book](https://doc.rust-lang.org/book/)
- [Async Book](https://rust-lang.github.io/async-book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Zero to Production in Rust](https://www.zero2prod.com/)

### Similar Projects (for inspiration)

- [Svix](https://github.com/svix/svix-webhooks) - Enterprise webhooks service
- [Convoy](https://github.com/frain-dev/convoy) - Golang webhook gateway
- [WebhookDB](https://github.com/webhookdb/webhookdb) - Webhook aggregator

---

## Final Notes

RightHook combines practical utility with comprehensive Rust learning. The database trigger feature sets it apart from existing solutions - most webhook services require explicit API calls, but RightHook can automatically generate webhooks from database changes, solving a real problem developers face.

The single-binary architecture keeps deployment simple while the async Rust implementation ensures high performance. Every feature teaches important Rust concepts while building toward a genuinely useful open-source tool.

Start with the basic HTTP webhook flow, then add the database listener, then layer on professional features. By week 3, you'll have a production-ready webhook service that could genuinely compete with commercial solutions.

**Ready to throw the right hook? Let's build it! 🥊**
