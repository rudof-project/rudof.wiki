# Run the benchmarks

The benchmarks are located in the `benches` folder of each module. For example, the benchmarks of `shex_compact` are at [shex_compact/benches](https://github.com/weso/shapes-rs/tree/master/shex_compact/benches). 

```sh
cd shex_compact
```

Run the benchmarks: 

```
cargo bench
```

And the HTML report will be available at: 

```
../target/criterion/[NAME OF BENCHMARK]/report/index.html
```

# Profiling to generate framegraphs

```
cargo bench --bench shex_parse -- --profile-time 20
```

And the flamegraph is located at:

```
../target/criterion/shex\ parse/profile/flamegraph.svg
```
