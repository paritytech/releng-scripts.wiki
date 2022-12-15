# TOC

- [How it works](#how-it-works)
  - [Short version](#how-it-works-short)
  - [Long version](#how-it-works-long)
- [How it is set up](#how-it-is-setup)
- [Who maintains the automation](#who-maintains)
- [Troubleshooting](#troubleshoot)
  - [How to report problems](#troubleshoot-reporting)
  - [What to do if publishing fails halfway through](#troubleshoot-failure)
  - [How to restart it](#troubleshoot-restart)
- [How to publish only a few crates](#how-to-publish-selectively)
- [How to exclude crates from being published](#how-to-publish-exclude)

# How it works <a name="how-it-works"></a>

## Short version <a name="how-it-works-short"></a>

The automation detects which crates have changed by comparing their local content to the contents of the highest version from crates.io. If the content has changed, the crate is published again.

Once the automation is run for a given commit, **it should not be run for commits before that one**, because in that case it would republish crates with outdated source code.

## Long version <a name="how-it-works-long"></a>

- Define an order of crates from least to most dependents. For each crate in the order:
  - Determine the highest version based on the current version from Cargo.toml *[1]* in addition to the versions endpoint of crates.io (`https://crates.io/api/v1/crates/$CRATE/versions`)
  - Set the crate's `.version` to the highest version computed in the previous step
  - Strip `dev-dependencies`, then generate a `.crate` file for the crate with `cargo package`
  - Download the `.crate` file for the highest version from crates.io
  - Compare the generated `.crate` file with the one downloaded from crates.io. If they differ  *[2]*, it means that the crate has changed and needs to be published again *[3]*.
  - If the crate needs to be published:
    - If necessary *[4]*, bump its version for a breaking change *[5]*
    - Strip dev-dependencies
    - Publish the crate

*[1]* - If the crate doesn't have a version in it's `Cargo.toml`, as in https://github.com/paritytech/polkadot/pull/6095, then the automation relies solely on crates.io, as described in https://github.com/paritytech/polkadot/pull/6095#issuecomment-1332097303.

*[2]* - If the crate hasn't been published before, i.e. it has no .crate file from crates.io, then it's considered different. Note: 

*[3]* - Once the automation is run for a given commit, **it should not be run for commits before that one**, because in that case it would republish crates with outdated source code.

*[4]* - If the crate isn't published yet, there's no need to change its version except for removing some extraneous pre-release suffix such as `-dev`

*[5]* - Bumping for a breaking change is the simplest and crude way available at the moment. It might be possible to refine the version bump heuristic in future versions.

# How it is set up <a name="how-it-is-set-up"></a>

The automation is set up to run from GitLab CI jobs.

- First there's a [`publish-crates-locally` job](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/test.yml#L398) which sets up a local crates.io instance and runs the publishing automation against that instance. It is meant to be a trial step to validate that the crates are in a publishable state and the automation works as intended.

    This job runs on both pull requests and `master`.

- After `publish-crates-locally` has worked, if we're on `master`, next comes the [`publish-crates` job](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L227). `publish-crates` targets the official crates.io server instead of a local instance.

     This job comes with an automatic version ([`publish-crates`](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L227)) and a manual version ([`publish-crates-manual`](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L235)). To restart the automation you should either retry the former or run the latter.

# Who maintains the automation <a name="who-maintains"></a>

The [release-engineering team](https://github.com/orgs/paritytech/teams/release-engineering) maintains the implementation. The [CI/CD team](https://github.com/orgs/paritytech/teams/ci) maintains the infrastructure in which the automation runs on.

# Troubleshoot <a name="troubleshoot"></a>

## How to report problems <a name="troubleshoot-reporting"></a>

Create an issue in https://github.com/paritytech/releng-scripts/issues/new/choose.

## What to do if publishing fails halfway through <a name="troubleshoot-failure"></a>

- If the failure is intermittent, for example a sporadic network failure or temporary server error, simply restart the automation's CI job **OR** wait for a new commit to land on `master`, since the job will automatically run in that case.
- For any other circumstances, follow the instructions in the ["How to report problems" section](#troubleshoot-reporting).