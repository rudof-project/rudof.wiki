# Simplest way from binaries

Download a [binary release](https://github.com/weso/shapes-rs/releases/tag/v0.0.9).

# Fast compiling and running 

This option runs very fast but the compiled code is not optimized so for long processes it could be slow.

```
cargo run
```


# Compiling to optimized binary and running

Compile the code with the `-r` (release) option to generate optimized code:

```
cargo build -r
```

And the executable can be run with:

```
target/release/sx
```
