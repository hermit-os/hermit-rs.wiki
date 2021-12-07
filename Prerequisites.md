The Rust toolchain can be installed from the [official webpage](https://www.rust-lang.org/).
RustyHermit currently requires the **nightly versions** of the toolchain.
```sh
$ rustup default nightly
```

Further requirements are the source code of the Rust runtime,  [cargo-download](https://crates.io/crates/cargo-download), and llvm-tools:

```sh
$ cargo install cargo-download
$ cargo install cargo-binutils
$ rustup component add rust-src
$ rustup component add llvm-tools-preview