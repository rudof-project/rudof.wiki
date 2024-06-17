At this moment (until I know how to automate it) the process to publish a new version is manual. It requires two steps:

- Update the versions in `cargo.toml` of the different crates.
- Publish each crate individually taking care of the dependency order. The command to publish a crate is:

```
cargo publish -p module
```

The dependency order at this moment is:

1. `iri_s`
1. `prefixmap`
1. `srdf`
1. `rbe`
1. `rbe_testsuite`
1. `shex_ast`
1. `shapemap`
1. `shex_compact`
1. `shex_validation`
1. `shex_testsuite`
1. `shacl_ast`
1. `dctap`
1. `rdfsx-cli`

After publishing each crate, add a tag for the release using:

```
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0 
```

And finally create the release from github interface.

### Note 
To increment all the versions of the crates at once, it should be possible to use:

```
cargo ws version
```

But it requires to have [cargo-workspaces](https://crates.io/crates/cargo-workspaces) installed which is currently failing in my WSL.

All this depends on [issue 1169](https://github.com/rust-lang/cargo/issues/1169) from Cargo project
