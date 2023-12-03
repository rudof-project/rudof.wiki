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
1. `srdf_graph`
1. `srdf_sparql`
1. `shape_map`
1. `shex_ast`
1. `shex_compact`
1. `shex_validation`
1. `shex_testsuite`
1. `shex-cli`

NOTE: I think it should be possible to update all versions at once with:

```
cargo workspaces publish
```


