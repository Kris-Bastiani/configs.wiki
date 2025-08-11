# Branch convention

## Standard practices

This branching strategy mostly resembles [Github Flow](https://docs.github.com/en/get-started/using-github/github-flow), with separate `develop` and `main` branches as well as the release process taken from [Git Flow](https://danielkummer.github.io/git-flow-cheatsheet/).

### Permanent branches

- `main` is the current production state of the project; it should always be reflective of what is live and should only ever be updated via release branches
- `develop` is the latest stable version of the project; it should always, to the best effort of everyone involved, be in a fit state to deploy at any given time

### Temporary branches

All other branches should be temporary and ideally short-lived.
They should always be branched off their eventual destination (usually `develop`).

Once the intended work on a branch is complete, a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) should be submitted.
Once approval requirements are met, the branch can be merged into its destination.

### Keeping branches up to date

Branches should be kept up to date with their destination branch (usually `develop`).

This should be done via rebasing whenever this is achievable with no or trivial conflicts to resolve.<br/>
If a PR exists and a rebase would not encounter any conflicts, [this can be done via GitHub's web interface](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/keeping-your-pull-request-in-sync-with-the-base-branch#updating-your-pull-request-branch).

If rebasing would encounter conflicts that are risky or overly challenging however, falling back to merges is acceptable.

By preferring rebases, the Git history can be kept cleaner and easier to read, and makes rollbacks easier.

> [!IMPORTANT]
> When rebasing, force pushes are required as they rewrite the remote history.<br/>
> This is one of the reasons why rebases should be handled carefully, and why the option to fall back to merges for complex situations is allowed.

### Epics

Occasionally situations may arise where a number of branches need to be released together.<br/>
Generally, other solutions that avoid the need for this are preferable whenever possible,
however sometimes this is unavoidable.

In order to be consistent with the goal of keeping `develop` in a releasable state at all times,
in these circumstances `epic` branches should be used.

These are longer-lived branches than most others. The usual branching strategy is employed,
however the relevant `epic` branch stands in for `develop` for the associated branches.

Once all associated branches are completed and merged into the `epic` branch, it is merged into `develop` as normal.

## Branch name formats

### Default

<sup>?</sup> = optional segment

<pre>
<b><a href="#types">&lt;type&gt;</a></b>/<b><a href="#description">&lt;description&gt;</a></b>
</pre>

### Types

- `feat` Branches that add or remove a new feature, or refactor code
- `fix` Branches that fix a bug
- `docs` Branches that affect documentation only
- `poc` Branches for proofs of concept, spikes, demos or test cases
  - These should only live long enough to serve their purpose then be deleted; if they need to be kept long term see `archive`
- `chore` Branches for miscellaneous changes such as trivial dependency updates
- `epic` Branches for cases where a much larger set of features need to be released together once complete
- `archive` Branches that need to be kept long-term for some reason but should not be merged into `develop`
  - These should be rare and should have good justification for existing
  - Any branches of another type that end up meeting this description should be renamed to `archive`
- `release` Branches for creating and publishing a release
  - These should never be manually created, but are created via `npm run release <release version>`

### Description

The `description` contains a concise description of the core goal of the branch.

- It is a **mandatory** part of the format
- Use lower kebab-case
- Use the imperative, present tense: "change" not "changed" nor "changes"
- Should be kept as short as possible while still remaining intelligible

### Examples

- ```
  feat/card-component
  ```
- ```
  fix/do-not-spread-key-prop
  ```
- ```
  docs/branch-naming-conventions
  ```
- ```
  chore/upgrade-radix
  ```
- ```
  epic/next-15-upgrade
  ```
