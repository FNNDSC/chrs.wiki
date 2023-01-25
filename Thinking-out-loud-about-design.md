### Macro Magic? (No)

If I were a god at Rust, the perfect implementation would look something like:

```rust
#[derive(ConnectedModel)]
struct Feed{
    #[settable]
    name: String
    url: FeedUrl
}
```

The `settable` annotation here would automatically create some method like

```rust
pub async fn set_name(self, name: &str) -> Self
```