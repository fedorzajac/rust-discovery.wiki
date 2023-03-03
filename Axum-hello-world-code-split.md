Directory structure:

```bash
.
├── Cargo.lock
├── Cargo.toml
├── README.MD
└── src
    ├── lib.rs
    ├── main.rs
    └── routes
        └── mod.rs
```

```rust
#main.rs
mod routes;
use routes::create_routes;

#[tokio::main]
async fn main(){
    let app = create_routes();

    axum::Server::bind(&"0.0.0.0:3000".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```

```rust
#lib.rs
pub async fn hello() -> String {
    println!("/");
    "Hello".to_owned()
}
```

```rust
#mod.rs
use axum::{body::Body, routing::get, Router};

pub fn create_routes() -> Router {
    Router::new().route("/new", get(|| async { "hello" }))
}
```