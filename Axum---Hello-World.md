```bash
cargo new hello_world
cd hello_world
cargo add axum
cargo add tokio -F macros -F rt-multi-thread# F flag adds tokio features
```


`Cargo.toml`
```toml
[dependencies]
axum = "0.6.9"
tokio = { version = "1.26.0", features = ["macros", "rt-multi-thread"] }
```

`src/main.rs`
```rust
use axum::{
    routing::get, 
    Router,
};

#[tokio::main]
async fn main(){
    let app = Router::new().route("/", get(|| async { "Hello!" }));

    axum::Server::bind(&"0.0.0.0:3000".parse().unwrap())
        .serve(app.into_make_service())
        .await
        .unwrap();
}
```
