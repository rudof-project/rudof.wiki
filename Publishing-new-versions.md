>[!CAUTION]
> Run only on `master` branch. If the workflow is run on **another branch**, it may break the CI, and the published artifcats may introduce regressions if the branch is not synced with `master`.

Releasing a new version currently involves the following:
- Publishing a new version of `pyrudof` on PyPI
- Publishing a new version of `rudof` and its related crates on crates.io
- Creating a GitHub release, including CLI binaries for multiple platforms
- A `rudof` Docker image on both Docker Hub and ghcr.io

## How to Trigger a Release
To start a new relase, follow these steps:

1. Update the changelog. Manually update the `CHANGELOG.md` file with all relevant changes for the new version.
2. Run the release workflow. Go to the _Actions_ tab in GitHub and open the _Release_ workflow
3. Select the version bump. Use the _Run workflow_ (manual dispatch) option to choose the type of release you want to create, as shown below

<img width="348" height="326" alt="image" src="https://github.com/user-attachments/assets/19e546e6-c9d4-41d3-914e-11a92fa792eb" />

The available options are:
- Patch release, which bumps x.x.X
- Minor release, which bumps x.X.x
- Major release, which bumps X.x.x

> [!NOTE]
> To ensure that the release workflow can trigger the artifacts and publishing workflows, a `RELEASE_TOKEN` secret must be configured at the repository level.
>
> Due to organization policies, tokens can have a maximum lifetime of 365 days. It is therefore recommended to rotate this token by March 2027.

<!--
## Requisites

- According to [this answer](https://stackoverflow.com/questions/65553557/why-rust-is-failing-to-build-command-for-openssl-sys-v0-9-60-even-after-local-in), it seems to require to have [libssl-dev library](https://packages.debian.org/es/sid/libssl-dev) installed. You can install it in Linux using:

```sh
sudo apt install libssl-dev
```

NOTE (2026-02-20): Review/check if this is still necessary...

## Automatic way

- First time: install [cargo workspaces](https://crates.io/crates/cargo-workspaces) so you can use `cargo ws` command.
- Each time:
  - Run `cargo ws version` to change to a new version. It will update the `Cargo.toml` file in each workspace and push the tag to github. [See this help](https://crates.io/crates/cargo-workspaces#version) for more information.
  - Run `cargo ws publish --publish-as-is` to publish the changed workspaces in crates.io. [See this help](https://crates.io/crates/cargo-workspaces#publish). I think I could skip the previous command and try to do all of this in one step...but when it fails, it is difficult to keep track of what failed and I had to publish manually.


## Manual way

At this moment (until I know how to automate it) the process to publish a new version is a bit manual. It requires two steps:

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
1. `rudof-cli`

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


Once the crates have been published, we publish manually the release from the tag in the github web interface.
-->
