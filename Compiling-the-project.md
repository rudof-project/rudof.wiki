# Prerequisites

The code is compiled with [cargo](https://doc.rust-lang.org/cargo/). 

The easiest way to install `cargo` is to install [rustup](https://www.rust-lang.org/tools/install).

The SHACL validator depends on oxigraph crate and it seems that it also depends on having the CLANG library installed. In linux, it can be installed by using:

```sh
apt install llvm-dev libclang-dev clang
```

# Quick run (for testing)

- `cargo run -- [options]`

# Run from compiled binaries (optimized binaries)

- Obtain binaries by: `cargo build -r`
- Run from: `target/release/rudox`



