To give you an example on how to build your application with HermitOS, lets create a new cargo project:
A more comprehensive version of the example project is published at [hermit-rs-template](https://github.com/hermit-os/hermit-rs-template).

```sh
cargo new hello_world
cd hello_world
```

To bind the library operating system to the application, add the crate [hermit](https://crates.io/crates/hermit) to the dependencies in the file *Cargo.toml*.
It is important to use at least the _optimization level 1_.
Consequently, it is required to **extend** *Cargo.toml* with following lines:

```toml
# Cargo.toml

[target.'cfg(target_os = "hermit")'.dependencies]
hermit = "0.9.*"
```

To link the application with RustyHermit, declare `hermit_sys` an `external crate` in the main file of your application.

```rust
// src/main.rs

#[cfg(target_os = "hermit")]
use hermit as _;

fn main() {
        println!("Hello World!");
}
```

The final step is building the application as follows:

```sh
cargo build -Z build-std=std,core,alloc,panic_abort --target x86_64-unknown-hermit
```

The resulting "hypervisor-ready" binary then can be found in `target/x86_64-unknown-hermit/debug`.