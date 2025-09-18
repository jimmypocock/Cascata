# Implementation Guide for Claude Code

## Review of RightHook Specification

### ✅ **What's Complete and Clear:**

1. **Goal is crystal clear** - Professional webhook service with database triggers
2. **Architecture diagram** shows all components
3. **Data structures** are fully defined (Rust structs + SQL)
4. **Technology stack** lists all dependencies with reasons
5. **API examples** show exact request/response formats
6. **Deployment options** covered thoroughly
7. **Testing strategy** has concrete examples

### ⚠️ **What Needs Addition/Clarification:**

#### 1. **Missing Cargo.toml Example**

Claude Code needs to know exact dependencies and versions. Let me add this:

```toml
[package]
name = "righthook"
version = "0.1.0"
edition = "2021"

[dependencies]
# Core async runtime
tokio = { version = "1.35", features = ["full"] }

# Web framework
axum = "0.7"
tower = "0.4"
tower-http = { version = "0.5", features = ["cors", "trace"] }

# Database
sqlx = { version = "0.7", features = ["runtime-tokio-rustls", "postgres", "uuid", "chrono", "json"] }

# Serialization
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"

# HTTP client
reqwest = { version = "0.11", features = ["json"] }

# CLI
clap = { version = "4.4", features = ["derive", "env"] }

# Utilities
uuid = { version = "1.6", features = ["v4", "serde"] }
chrono = { version = "0.4", features = ["serde"] }
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
anyhow = "1.0"
thiserror = "1.0"
config = "0.13"
dotenvy = "0.15"

# Crypto for HMAC
hmac = "0.12"
sha2 = "0.10"
hex = "0.4"

# Rate limiting
governor = "0.6"

[dev-dependencies]
pretty_assertions = "1.4"
```

#### 2. **How Components Communicate**

Need to clarify the internal communication:

```
COMPONENT COMMUNICATION:

1. HTTP Server → Shared Database
   - Receives event via POST /events
   - Writes to `events` table
   - Creates `webhook_deliveries` record with status="pending"

2. Worker → Shared Database
   - Polls `webhook_deliveries` WHERE status IN ('pending', 'retrying')
   - Attempts delivery via HTTP
   - Updates status and next_retry_at

3. DB Listener → Shared Database
   - LISTEN on PostgreSQL channel
   - Receives NOTIFY from database triggers
   - Creates event in `events` table
   - Creates delivery records

All three run in the SAME PROCESS as separate Tokio tasks!
```

#### 3. **Main.rs Structure**

Claude Code needs to understand the entry point:

```rust
// src/main.rs structure
#[tokio::main]
async fn main() -> Result<()> {
    // 1. Load configuration
    let config = Config::from_env()?;
    
    // 2. Setup database pool
    let pool = PgPoolOptions::new()
        .max_connections(5)
        .connect(&config.database_url)
        .await?;
    
    // 3. Run migrations
    sqlx::migrate!().run(&pool).await?;
    
    // 4. Create shared state
    let state = Arc::new(AppState { pool, config });
    
    // 5. Spawn background tasks
    tokio::spawn(delivery_worker(state.clone()));
    tokio::spawn(database_listener(state.clone()));
    
    // 6. Start HTTP server
    let app = create_app(state);
    axum::Server::bind(&"0.0.0.0:8000".parse()?)
        .serve(app.into_make_service())
        .await?;
    
    Ok(())
}
```

#### 4. **Database Listener Implementation Detail**

This is the killer feature, needs more clarity:

```rust
// How to actually implement the DB listener
async fn database_listener(state: Arc<AppState>) -> Result<()> {
    let mut listener = PgListener::connect_with(&state.pool).await?;
    
    // Listen to the channel
    listener.listen("webhook_event").await?;
    
    // Process notifications
    loop {
        while let Some(notification) = listener.recv().await? {
            // Parse the PostgreSQL NOTIFY payload
            let payload: serde_json::Value = 
                serde_json::from_str(&notification.payload)?;
            
            // Extract table, action, and data
            let table = payload["table"].as_str().unwrap();
            let action = payload["action"].as_str().unwrap();
            let data = &payload["data"];
            
            // Create event based on table and action
            let event_type = format!("{}.{}", table, action.to_lowercase());
            
            // Store as event and queue for delivery
            create_event_from_db_trigger(&state.pool, event_type, data).await?;
        }
    }
}
```

#### 5. **First Implementation Steps**

Claude Code needs a clear starting point:

```
IMPLEMENTATION ORDER:

1. Start with basic project setup:
   cargo new righthook
   cd righthook
   # Copy Cargo.toml dependencies

2. Create the database schema:
   # Create migrations/001_initial.sql
   # Run with sqlx migrate run

3. Build components in this order:
   a. Basic Axum server with health endpoint
   b. Event storage (POST /events)
   c. Delivery worker (without retries first)
   d. Add retry logic
   e. Add database listener
   f. Add HMAC signatures
   g. Add CLI tool

4. Test each component before moving on!
```

#### 6. **Environment Variables Example**

```bash
# .env.example
DATABASE_URL=postgres://postgres:password@localhost:5432/righthook
SERVER_HOST=0.0.0.0
SERVER_PORT=8000
RUST_LOG=info,righthook=debug
WORKER_POLL_INTERVAL=1
MAX_RETRIES=5
RETRY_BACKOFF_SECONDS=1
```
