# Running the code

## From binaries

Download a [binary release](https://github.com/rudof-project/rudof/releases/tag/v0.0.9).

## Fast compiling with a bit slow run mainly during development

This option runs very fast but the compiled code is not optimized so for long processes it could be slow.

```sh
cargo run
```

## Compiling to optimized binary and running

Compile the code with the `-r` (release) option to generate optimized code:

```sh
cargo build -r
```

And the executable can be run with:

```sh
target/release/sx
```
