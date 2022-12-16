# TOC

- [How it works](#how-it-works)
  - [Short version](#how-it-works-short)
  - [In-depth version](#how-it-works-in-depth)
- [How it is set up](#how-it-is-set-up)
- [Who maintains it](#who-maintains)
- [How to report problems](#reporting-problems)
- [What to do if publishing fails](#troubleshoot-failure)
- [How to run it](#run)
- [How to restart it](#restart)
- [How to exclude crates from being published](#how-to-publish-exclude)
- [How to publish only a few crates](#how-to-publish-selectively)

# How it works <a name="how-it-works"></a>

## Short version <a name="how-it-works-short"></a>

The automation detects which crates have changed by comparing their local content to the contents of the highest version from crates.io. If the content has changed, the crate is published again.

Once the automation is run for a given commit, **it should not be run for commits before that one**, because in that case it would republish crates with outdated source code.

## In-depth version <a name="how-it-works-in-depth"></a>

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

The automation is runs from GitLab CI jobs.

- First there's a [`publish-crates-locally` job](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/test.yml#L398) which sets up a local crates.io instance and runs the publishing automation against that instance. It is meant to be a trial step to validate that the crates are in a publishable state and the automation works as intended.

    This job runs on both pull requests and `master`.

- After `publish-crates-locally` has worked, if we're on `master`, next comes the [`publish-crates` job](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L227). `publish-crates` publishes crates the official crates.io server instead of a local instance.

     This job comes with an automatic version ([`publish-crates`](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L227)) and a manual version ([`publish-crates-manual`](https://github.com/paritytech/substrate/blob/47ebf8742144e1b18414ecf97f43c16de624a180/scripts/ci/gitlab/pipeline/publish.yml#L235)). See the ["How to run"](#run) and ["How to restart"](#restart) sections for how to use them.

# Who maintains it <a name="who-maintains"></a>

- [release-engineering](https://github.com/orgs/paritytech/teams/release-engineering) maintains the automation's implementation.
- [CI/CD](https://github.com/orgs/paritytech/teams/ci) maintains the infrastructure in which the automation runs on.

# How to report problems <a name="reporting-problems"></a>

- If it's a CI-related problem, create an issue in https://github.com/paritytech/ci_cd/issues/new/choose
- Otherwise, create an issue in https://github.com/paritytech/releng-scripts/issues/new/choose

# What to do if publishing fails <a name="troubleshoot-failure"></a>

- If the failure is intermittent, for example a sporadic network failure or temporary server error, simply restart the automation's CI job **OR** wait for a new commit to land on `master` since the automation will automatically run in that case.
- In any other circumstances, follow the instructions in the ["How to report problems" section](#reporting-problems).

# How to run it <a name="run"></a>

The automation runs automatically for new commits on `master`. If you wish to run it manually:

1 - [Go to the pipeline for the latest `master` commit of Substrate](https://gitlab.parity.io/parity/mirrors/substrate/-/pipelines?page=1&scope=all&ref=master).

   :exclamation: It's important that you do that only for the latest commit, otherwise there's a risk of republishing crates with outdated source code.

2 - Go to the `publish-crates-manual` job within that pipeline and trigger it.

![image](https://user-images.githubusercontent.com/77391175/207864529-677dbc3a-ee47-4929-958f-6c92c4dcc884.png)

If you do not see the trigger button, please request to be granted "Maintainer" access to that project by the CI/CD team.

# How to restart it <a name="restart"></a>

1 - [Go to the pipeline for the latest `master` commit of Substrate](https://gitlab.parity.io/parity/mirrors/substrate/-/pipelines?page=1&scope=all&ref=master).

   :exclamation: It's important that you do that only for the latest commit, otherwise there's a risk of republishing crates with outdated source code.

2 - Go to the `publish-crates` or `publish-crates-manual` job within that pipeline and click the Retry button.

![image](https://user-images.githubusercontent.com/77391175/207863400-01900868-bef0-4d28-bc96-6898320f22c4.png)

If you do not see that button, please request to be granted "Maintainer" access to that project by the CI/CD team.

# How to exclude crates from being published <a name="how-to-publish-exclude"></a>

Through the source code: set `publish = false` in the crate's `Cargo.toml`.

Ad-hoc: Provide a `$SPUB_EXCLUDE` variable to the automation's CI job. The contents of that variable should be a newline-delimited string where each line defines a crate to be excluded. Note that dependents of those crates also won't be published.

# How to publish only a few crates <a name="how-to-publish-selectively"></a>

Provide a `$SPUB_PUBLISH_ONLY` variable to the automation's CI job. The contents of that variable should be a newline-delimited string where each line defines a crate to be published. Note that dependencies of those crates will also be selected.