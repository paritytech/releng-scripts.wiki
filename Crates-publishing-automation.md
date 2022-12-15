# TOC

- [How it works](#how-it-works)
  - [Short version](#how-it-works-short)
  - [Long version](#how-it-works-long)
- [Who maintains the automation](#who-maintains)
- [Troubleshooting](#troubleshoot)
  - [How to report problems](#troubleshoot-reporting)
  - [What to do if publishing fails halfway through](#troubleshoot-failure)
  - [How to restart it](#troubleshoot-restart)
- [How it is set up](#how-it-is-setup)
  - [Substrate](#how-it-is-setup-substrate)
- [How to publish only a few crates](#how-to-publish-selectively)
- [How to exclude crates from being published](#how-to-publish-exclude)

# How it works <a name="how-it-works"></a>

## Short version <a name="how-it-works-short"></a>

The automation detects which crates have changed by comparing their local content to the contents of the highest version on crates.io. Only crates which have changed are published again. The automation **should only be run for the latest commit** so that there's no risk of republishing a crate with outdated source code.

## Long version <a name="how-it-works-long"></a>

- Define an order of crates from least to most dependents. For each crate in the order:
  - Determine the highest version based on the current version from Cargo.toml *[1]* in addition to the versions endpoint of crates.io (`https://crates.io/api/v1/crates/$CRATE/versions`)
  - Set the crate's `.version` to the highest version computed in the previous step
  - Strip `dev-dependencies`, then generate a `.crate` file for the crate with `cargo package`
  - Download the `.crate` file for the highest version from crates.io
  - Compare the generated `.crate` file with the one downloaded from crates.io. If they differ  *[2]*, it means that the crate has changed and needs to be published again.
  - If the crate needs to be published:
    - If necessary *[3]*, bump its version for a breaking change *[4]*
    - Strip dev-dependencies
    - Publish the crate

*[1]* - If the crate doesn't have a version in it's `Cargo.toml`, as in https://github.com/paritytech/polkadot/pull/6095, then the automation relies solely on crates.io, as described in https://github.com/paritytech/polkadot/pull/6095#issuecomment-1332097303.

*[2]* - If the crate hasn't been published before, i.e. it has no .crate file from crates.io, then it's considered different.

*[3]* - If the crate isn't published yet, there's no need to change its version except for removing some extraneous pre-release suffix such as `-dev`

*[4]* - Bumping for a breaking change is the simplest and crude way available at the moment. It might be possible to refine the version bump heuristic in future versions.

# Who maintains the automation <a name="who-maintains"></a>

The [release-engineering team](https://github.com/orgs/paritytech/teams/release-engineering) maintains the implementation. The [CI/CD team](https://github.com/orgs/paritytech/teams/ci) maintains the infrastructure in which the automation runs on.

# Troubleshoot <a name="troubleshoot"></a>

## How to report problems <a name="troubleshoot-reporting"></a>

Create an issue in https://github.com/paritytech/releng-scripts/issues/new/choose.

## What to do if publishing fails halfway through <a name="troubleshoot-failure"></a>

- If the failure is intermittent, for example a sporadic network failure or temporary server error, the solution is to simply restart the automation's CI job **OR** wait for a new commit to land on `master`, since the job will automatically run in that case.
- If the failure originates from a bug in the automation which can't be solved by restarting, follow the instructions in the ["How to report problems" section](#troubleshoot-reporting).

# How it is set up <a name="how-it-is-set-up"></a>

# Substrate <a name="how-it-is-set-up-substrate"></a>