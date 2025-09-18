# RightHook Setup Guide 🥊

## From Zero to Working Webhook Service

This guide will take you from a fresh macOS system to a running RightHook webhook service with both HTTP ingestion and database triggers working.

---

## Prerequisites & Installation

### 1. Install Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Rust

We'll use rustup, the official Rust installer:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Choose option 1 (default installation). After installation:

```bash
source "$HOME/.cargo/env"  # Add Rust to your current shell
rustc --version            # Verify installation (should show 1.75+)
```

### 3. Install Docker Desktop

```bash
brew install --cask docker
```

Open Docker Desktop from Applications and complete the setup. Verify with:

```bash
docker --version
docker compose version
```

### 4. Install Development Tools

```bash
# Essential tools
brew install git make

# PostgreSQL client (for debugging)
brew install postgresql@16

# HTTP testing tools
brew install httpie curl

# JSON processing
brew install jq
```

### 5. VSCode Setup

If you don't have VSCode:
```bash
brew install --cask visual-studio-code
```

Install these VSCode extensions:
```bash
code --install-extension rust-lang.rust-analyzer
code --install-extension vadimcn.vscode-lldb
code --install-extension tamasfe.even-better-toml
code --install-extension serayuzgur.crates
code --install-extension swellaby.vscode-rust-test-lens
```

### 6. Install Cargo Tools

```bash
# Watch for file changes and auto-rebuild
cargo install cargo-watch

# Better error messages
cargo install cargo-nextest

# SQLx CLI for database migrations
cargo install sqlx-cli --no-default-features --features postgres,rustls

# Code coverage (optional but recommended)
cargo install cargo-tarpaulin
```

---

## Project Initialization

### 1. Create the Project

```bash
cd ~/Projects/Web/RightHook
cargo init --name righthook
```

### 2. Set Up Git

```bash
git init
echo "target/" >> .gitignore
echo ".env" >> .gitignore
echo "*.log" >> .gitignore
echo ".DS_Store" >> .gitignore
```

### 3. Create Project Structure

```bash
# Create the directory structure
mkdir -p src/{server,worker,listener,storage,cli,auth}
mkdir -p migrations
mkdir -p tests/integration
mkdir -p .vscode
mkdir -p scripts
```

### 4. Configure Cargo.toml

Replace the contents of `Cargo.toml`:

```toml
[package]
name = "righthook"
version = "0.1.0"
edition = "2021"

[dependencies]
# Async runtime
tokio = { version = "1.40", features = ["full"] }

# Web framework
axum = { version = "0.7", features = ["macros"] }
tower = "0.5"
tower-http = { version = "0.5", features = ["cors", "trace", "fs"] }

# Database
sqlx = { version = "0.8", features = [
    "runtime-tokio-rustls",
    "postgres",
    "uuid",
    "chrono",
    "json",
    "migrate"
] }

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# HTTP client for webhook delivery
reqwest = { version = "0.12", features = ["json", "rustls-tls"] }

# CLI
clap = { version = "4.5", features = ["derive", "env"] }

# Utilities
uuid = { version = "1.10", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter", "json"] }
anyhow = "1.0"
thiserror = "1.0"
dotenvy = "0.15"

# Authentication (JWT)
jsonwebtoken = "9.3"

# Crypto for HMAC
hmac = "0.12"
sha2 = "0.10"
hex = "0.4"
base64 = "0.22"

# Rate limiting
governor = "0.6"
dashmap = "6.0"

# OpenAPI documentation
utoipa = { version = "4.2", features = ["axum_extras", "chrono", "uuid"] }
utoipa-swagger-ui = { version = "7.1", features = ["axum"] }

[dev-dependencies]
pretty_assertions = "1.4"
testcontainers = "0.21"
testcontainers-modules = { version = "0.9", features = ["postgres"] }
wiremock = "0.6"
serial_test = "3.1"
```

### 5. Environment Configuration

Create `.env.example`:

```bash
# Database
DATABASE_URL=postgres://righthook:righthook@localhost:5432/righthook
DATABASE_MAX_CONNECTIONS=10

# Server
SERVER_HOST=0.0.0.0
SERVER_PORT=8000

# Worker
WORKER_POLL_INTERVAL_MS=1000
WORKER_BATCH_SIZE=100

# Delivery
MAX_RETRIES=5
INITIAL_RETRY_DELAY_SECONDS=1
MAX_RETRY_DELAY_SECONDS=3600
REQUEST_TIMEOUT_SECONDS=30

# Authentication
JWT_SECRET=your-super-secret-key-change-in-production
JWT_EXPIRATION_HOURS=24

# Logging
RUST_LOG=info,righthook=debug,sqlx=warn

# Development
ENVIRONMENT=development
```

Copy to `.env` for local development:

```bash
cp .env.example .env
# Generate a secure JWT secret
echo "JWT_SECRET=$(openssl rand -base64 32)" >> .env
```

### 6. Docker Compose Setup

Create `docker-compose.yml`:

```yaml
version: '3.9'

services:
  postgres:
    image: postgres:16-alpine
    container_name: righthook-postgres
    environment:
      POSTGRES_USER: righthook
      POSTGRES_PASSWORD: righthook
      POSTGRES_DB: righthook
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U righthook"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Mock webhook receiver for testing
  webhook-mock:
    image: mockserver/mockserver:5.15.0
    container_name: righthook-mock
    ports:
      - "1080:1080"
    environment:
      MOCKSERVER_LOG_LEVEL: INFO

volumes:
  postgres_data:

networks:
  default:
    name: righthook-network
```

### 7. Database Initialization Script

Create `scripts/init-db.sql`:

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create a test table for database triggers
CREATE TABLE IF NOT EXISTS test_orders (
    id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
    customer_id UUID NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    total_amount DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Trigger for updated_at
CREATE TRIGGER update_test_orders_updated_at 
    BEFORE UPDATE ON test_orders
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 8. Database Migrations

Create `migrations/001_initial_schema.sql`:

```sql
-- Events table
CREATE TABLE IF NOT EXISTS events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type VARCHAR(255) NOT NULL,
    data JSONB NOT NULL,
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_created_at ON events(created_at DESC);

-- Webhook endpoints
CREATE TABLE IF NOT EXISTS webhook_endpoints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    url TEXT NOT NULL,
    secret TEXT,
    event_types TEXT[] NOT NULL DEFAULT '{}',
    active BOOLEAN DEFAULT true,
    max_retries INTEGER DEFAULT 5,
    timeout_seconds INTEGER DEFAULT 30,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_endpoints_active ON webhook_endpoints(active);
CREATE INDEX idx_endpoints_event_types ON webhook_endpoints USING GIN(event_types);

-- Webhook deliveries
CREATE TABLE IF NOT EXISTS webhook_deliveries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    endpoint_id UUID NOT NULL REFERENCES webhook_endpoints(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    attempts INTEGER DEFAULT 0,
    next_retry_at TIMESTAMPTZ,
    response_code INTEGER,
    response_body TEXT,
    delivered_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT unique_delivery UNIQUE(event_id, endpoint_id)
);

CREATE INDEX idx_deliveries_status_retry ON webhook_deliveries(status, next_retry_at)
    WHERE status IN ('pending', 'retrying');
CREATE INDEX idx_deliveries_event_endpoint ON webhook_deliveries(event_id, endpoint_id);

-- Database event notification function
CREATE OR REPLACE FUNCTION notify_webhook_event() RETURNS TRIGGER AS $$
DECLARE
    payload JSON;
BEGIN
    payload := json_build_object(
        'table', TG_TABLE_NAME,
        'action', TG_OP,
        'data', row_to_json(NEW),
        'old_data', CASE WHEN TG_OP = 'UPDATE' THEN row_to_json(OLD) ELSE NULL END
    );
    
    PERFORM pg_notify('webhook_event', payload::text);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 9. VSCode Configuration

Create `.vscode/settings.json`:

```json
{
    "rust-analyzer.cargo.features": "all",
    "rust-analyzer.checkOnSave.command": "clippy",
    "rust-analyzer.checkOnSave.extraArgs": ["--", "-W", "clippy::all"],
    "editor.formatOnSave": true,
    "editor.rulers": [100],
    "[rust]": {
        "editor.defaultFormatter": "rust-lang.rust-analyzer"
    },
    "files.watcherExclude": {
        "**/target": true
    },
    "sqlx.database": "postgres://righthook:righthook@localhost:5432/righthook"
}
```

Create `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug RightHook",
            "cargo": {
                "args": ["build", "--bin=righthook"],
                "filter": {
                    "name": "righthook",
                    "kind": "bin"
                }
            },
            "args": [],
            "cwd": "${workspaceFolder}",
            "env": {
                "RUST_LOG": "debug,righthook=trace"
            }
        },
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug Tests",
            "cargo": {
                "args": ["test", "--no-run"],
                "filter": {
                    "name": "righthook",
                    "kind": "lib"
                }
            },
            "args": [],
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

### 10. Makefile for Common Tasks

Create `Makefile`:

```makefile
.PHONY: help setup dev test clean docker-up docker-down migrate

help: ## Show this help message
	@echo 'Usage: make [target]'
	@echo ''
	@echo 'Targets:'
	@awk 'BEGIN {FS = ":.*?## "} /^[a-zA-Z_-]+:.*?## / {printf "  %-15s %s\n", $$1, $$2}' $(MAKEFILE_LIST)

setup: ## Initial project setup
	@echo "Setting up RightHook..."
	@cargo build
	@docker compose up -d postgres
	@sleep 3
	@$(MAKE) migrate
	@echo "Setup complete! Run 'make dev' to start development server"

dev: ## Run development server with hot reload
	@docker compose up -d
	@cargo watch -x 'run' -w src

test: ## Run all tests
	@docker compose up -d postgres
	@cargo nextest run
	@cargo test --doc

test-integration: ## Run integration tests
	@docker compose up -d
	@cargo test --test '*' -- --test-threads=1

build: ## Build release binary
	@cargo build --release

clean: ## Clean build artifacts
	@cargo clean
	@docker compose down -v

docker-up: ## Start Docker services
	@docker compose up -d

docker-down: ## Stop Docker services
	@docker compose down

migrate: ## Run database migrations
	@sqlx migrate run

migrate-create: ## Create a new migration (usage: make migrate-create name=migration_name)
	@sqlx migrate add $(name)

db-reset: ## Reset database
	@docker compose down postgres
	@docker compose up -d postgres
	@sleep 3
	@$(MAKE) migrate

logs: ## Show application logs
	@docker compose logs -f

psql: ## Connect to PostgreSQL
	@docker compose exec postgres psql -U righthook -d righthook

fmt: ## Format code
	@cargo fmt

lint: ## Run clippy
	@cargo clippy -- -D warnings

pre-commit: fmt lint test ## Run pre-commit checks
```

---

## Initial Code Structure

### 1. Main Entry Point

Create `src/main.rs`:

```rust
mod auth;
mod cli;
mod listener;
mod server;
mod storage;
mod worker;

use anyhow::Result;
use clap::Parser;
use sqlx::postgres::PgPoolOptions;
use std::sync::Arc;
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

#[derive(Parser)]
#[command(name = "righthook")]
#[command(about = "Professional webhook delivery service", long_about = None)]
struct Cli {
    #[command(subcommand)]
    command: Option<Commands>,
}

#[derive(clap::Subcommand)]
enum Commands {
    /// Start the webhook server
    Serve,
    /// Manage webhook endpoints
    Endpoint {
        #[command(subcommand)]
        action: EndpointAction,
    },
}

#[derive(clap::Subcommand)]
enum EndpointAction {
    /// List all endpoints
    List,
    /// Create a new endpoint
    Create {
        #[arg(long)]
        url: String,
        #[arg(long)]
        events: Vec<String>,
    },
}

#[derive(Clone)]
pub struct AppState {
    pub pool: sqlx::PgPool,
    pub config: Config,
}

#[derive(Clone)]
pub struct Config {
    pub database_url: String,
    pub server_host: String,
    pub server_port: u16,
    pub jwt_secret: String,
}

impl Config {
    fn from_env() -> Result<Self> {
        dotenvy::dotenv().ok();
        
        Ok(Config {
            database_url: std::env::var("DATABASE_URL")?,
            server_host: std::env::var("SERVER_HOST").unwrap_or_else(|_| "0.0.0.0".to_string()),
            server_port: std::env::var("SERVER_PORT")
                .unwrap_or_else(|_| "8000".to_string())
                .parse()?,
            jwt_secret: std::env::var("JWT_SECRET")?,
        })
    }
}

#[tokio::main]
async fn main() -> Result<()> {
    // Initialize tracing
    tracing_subscriber::registry()
        .with(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| "info,righthook=debug".into()),
        )
        .with(tracing_subscriber::fmt::layer())
        .init();

    let cli = Cli::parse();

    match cli.command {
        None | Some(Commands::Serve) => run_server().await,
        Some(Commands::Endpoint { action }) => handle_endpoint_command(action).await,
    }
}

async fn run_server() -> Result<()> {
    tracing::info!("Starting RightHook webhook service...");

    // Load configuration
    let config = Config::from_env()?;
    
    // Create database pool
    let pool = PgPoolOptions::new()
        .max_connections(10)
        .connect(&config.database_url)
        .await?;

    // Run migrations
    sqlx::migrate!("./migrations").run(&pool).await?;
    
    tracing::info!("Database connected and migrations complete");

    // Create shared application state
    let state = Arc::new(AppState {
        pool: pool.clone(),
        config: config.clone(),
    });

    // Spawn background tasks
    let worker_state = state.clone();
    tokio::spawn(async move {
        if let Err(e) = worker::run_delivery_worker(worker_state).await {
            tracing::error!("Delivery worker error: {}", e);
        }
    });

    let listener_state = state.clone();
    tokio::spawn(async move {
        if let Err(e) = listener::run_database_listener(listener_state).await {
            tracing::error!("Database listener error: {}", e);
        }
    });

    // Start HTTP server
    let addr = format!("{}:{}", config.server_host, config.server_port);
    tracing::info!("Starting HTTP server on {}", addr);
    
    let app = server::create_app(state);
    let listener = tokio::net::TcpListener::bind(&addr).await?;
    axum::serve(listener, app).await?;

    Ok(())
}

async fn handle_endpoint_command(action: EndpointAction) -> Result<()> {
    // CLI endpoint management implementation
    match action {
        EndpointAction::List => {
            println!("Listing endpoints...");
            // TODO: Implement
        }
        EndpointAction::Create { url, events } => {
            println!("Creating endpoint: {} with events: {:?}", url, events);
            // TODO: Implement
        }
    }
    Ok(())
}
```

---

## Running Your First Version

### Quick Start (Recommended)

```bash
# This single command will:
# - Build the project
# - Start PostgreSQL in Docker
# - Run database migrations
# - Get you ready to develop!
make setup

# Then start developing with hot reload:
make dev
```

### Manual Setup (Alternative)

If you prefer to run each step manually:

#### 1. Start the Infrastructure

```bash
# Start PostgreSQL and mock server
make docker-up

# Or manually:
docker compose up -d
```

#### 2. Run Database Migrations

```bash
make migrate

# Or manually:
sqlx migrate run
```

#### 3. Start the Development Server

```bash
# With hot reload
make dev

# Or manually:
cargo watch -x run

# Or just:
cargo run
```

### 4. Verify Everything is Working

```bash
# Check health endpoint
curl http://localhost:8000/health

# Check API documentation
open http://localhost:8000/swagger-ui/
```

### 5. Create Your First Webhook Endpoint

```bash
# Using httpie (recommended)
http POST localhost:8000/api/endpoints \
  url="http://localhost:1080/webhook" \
  event_types:='["order.created", "order.updated"]' \
  secret="test-secret"

# Or using curl
curl -X POST http://localhost:8000/api/endpoints \
  -H "Content-Type: application/json" \
  -d '{
    "url": "http://localhost:1080/webhook",
    "event_types": ["order.created", "order.updated"],
    "secret": "test-secret"
  }'
```

### 6. Send Your First Event

```bash
# Send a test event
http POST localhost:8000/api/events \
  type="order.created" \
  data:='{"order_id": "123", "amount": 99.99}'
```

### 7. Test Database Triggers

```bash
# Connect to PostgreSQL
make psql

# Create a trigger on the test_orders table
CREATE TRIGGER order_webhook_trigger
  AFTER INSERT OR UPDATE ON test_orders
  FOR EACH ROW
  EXECUTE FUNCTION notify_webhook_event();

# Insert a test order (this will trigger a webhook!)
INSERT INTO test_orders (customer_id, status, total_amount)
VALUES (gen_random_uuid(), 'pending', 199.99);

# Exit psql
\q
```

---

## Testing Setup

### Running Tests

```bash
# Run all tests
make test

# Run only unit tests
cargo test --lib

# Run only integration tests
make test-integration

# Run with coverage
cargo tarpaulin --out Html
open tarpaulin-report.html
```

### Writing Your First Test

Create `tests/integration/health_test.rs`:

```rust
use axum::http::StatusCode;
use righthook::server;

#[tokio::test]
async fn health_check_works() {
    let app = server::create_test_app().await;
    
    let response = app
        .oneshot(
            axum::http::Request::builder()
                .uri("/health")
                .body(axum::body::Body::empty())
                .unwrap(),
        )
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::OK);
}
```

---

## Development Workflow

### Daily Development Flow

1. **Start your day:**
   ```bash
   git pull origin main
   make docker-up
   make dev
   ```

2. **Make changes with hot reload:**
   - Edit code in VSCode
   - cargo-watch automatically rebuilds
   - See changes immediately

3. **Before committing:**
   ```bash
   make pre-commit  # Runs fmt, lint, and tests
   git add .
   git commit -m "feat: your feature"
   ```

4. **End of day:**
   ```bash
   make docker-down
   ```

### Debugging Tips

1. **View logs:**
   ```bash
   # Application logs
   RUST_LOG=trace cargo run
   
   # PostgreSQL logs
   docker compose logs postgres
   ```

2. **Database inspection:**
   ```bash
   # Connect to database
   make psql
   
   # Useful queries:
   SELECT * FROM events ORDER BY created_at DESC LIMIT 10;
   SELECT * FROM webhook_deliveries WHERE status = 'failed';
   ```

3. **Test webhook delivery:**
   ```bash
   # Check mock server received webhooks
   curl http://localhost:1080/mockserver/retrieve?type=REQUESTS
   ```

---

## Next Steps

Now that you have a working development environment:

1. **Implement core features** (follow the order in PROJECT_SPECIFICATION.md)
2. **Add tests as you go** (aim for 80% coverage)
3. **Use the mock server** to test webhook deliveries
4. **Check the Swagger UI** at http://localhost:8000/swagger-ui/ as you add endpoints
5. **Monitor logs** to understand the flow

### Quick Command Reference

```bash
make help          # Show all available commands
make dev           # Start development server
make test          # Run tests
make psql          # Connect to database
make logs          # View logs
make clean         # Clean everything
```

---

## Troubleshooting

### Common Issues

1. **Port already in use:**
   ```bash
   # Find and kill process using port 8000
   lsof -i :8000
   kill -9 <PID>
   ```

2. **Database connection errors:**
   ```bash
   # Restart PostgreSQL
   docker compose restart postgres
   
   # Check PostgreSQL is running
   docker compose ps
   ```

3. **Compilation errors after adding dependencies:**
   ```bash
   cargo clean
   cargo build
   ```

4. **SQLx compile-time verification errors:**
   ```bash
   # Ensure database is running and migrations are applied
   make docker-up
   make migrate
   cargo clean
   cargo build
   ```

---

## Ready to Build! 🥊

You now have:
- ✅ Rust development environment
- ✅ PostgreSQL database via Docker
- ✅ Hot-reloading development server
- ✅ Testing infrastructure
- ✅ API documentation (Swagger)
- ✅ Mock webhook receiver
- ✅ Professional project structure

Start building by implementing the modules in `src/`:
1. `storage/` - Database models and queries
2. `server/` - HTTP endpoints
3. `worker/` - Delivery worker
4. `listener/` - Database event listener

Remember: **Start small, test often, and iterate!**