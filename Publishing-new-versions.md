At this moment (until I know how to automate it) the process to publish a new version is manual. It requires two steps:

- Update the versions in `cargo.toml` of the different crates.
- Publish each crate individually taking care of the dependency order. The command to publish a crate is:

```
cargo publish -p module
```

The dependency order at this moment is:

1. iri_s
1. prefixmap



