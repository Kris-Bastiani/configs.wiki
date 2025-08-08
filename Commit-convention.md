# Commit convention

## Standard practices

### Use atomic commits

Each commit should represent a single logical change.

This means that while you may include multiple lines of changes,
or even changes across multiple files, these should all be directly relevant to a single change to the codebase.
This makes it easier to understand changes, debug issues, and roll back.

#### Recommendations

- Before committing, review changes with `git diff` or with a Git GUI such as [SourceTree](https://www.sourcetreeapp.com/)
- If you have a range of unstaged changes, consider staging chunks or individual files with `git add -p` or `git add <filename>`,
  or with a Git GUI such as [SourceTree](https://www.sourcetreeapp.com/)

## Commit Message Formats

> [!NOTE]
> This commit message convention is based on the [Conventional Commits](https://www.conventionalcommits.org/) specification, along with some additional rules.
> <br>
> Heavy inspiration has also been taken from [qoomon/conventional-commits-cheatsheet.md](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13).

### Default

<sup>?</sup> = optional segment

<pre>
<b><a href="#types">&lt;type&gt;</a></b>(<b><a href="#scope">&lt;scope<sup>?</sup>&gt;</a></b>)<a href="#breaking-changes-indicator" title="Optional breaking change indicator">!<sup>?</sup></a>: <b><a href="#description">&lt;description&gt;</a></b>
<sub>empty separator line</sub>
<b><a href="#body">&lt;body<sup>?</sup>&gt;</a></b>
<sub>empty separator line</sub>
<b><a href="#footer">&lt;footer<sup>?</sup>&gt;</a></b>
</pre>

### Initial Commit

```
chore: init
```

### Merge Commit

Follows default git merge message:

<pre>
Merge branch '<b>&lt;branch name&gt;</b>' into <b>&lt;destination branch name&gt;</b>
</pre>

### Revert Commit

Follows default git revert message:

<pre>
Revert "<b>&lt;reverted commit subject line&gt;</b>"
</pre>

### Types

- `feat` Commits that add, remove or modify a feature
- `fix` Commits that fix a bug
- `refactor` Commits that rewrite/restructure your code without changing behaviour
  - `perf` Special `refactor` commits that improve performance
- `style` Commits that do not affect the meaning (white-space, formatting, missing semi-colons, etc.)
- `test` Commits that add missing tests or correct existing tests
- `docs` Commits that affect documentation only
- `build` Commits that affect build components like build tools, CI pipelines, dependencies, project version, ...
- `ops` Commits that affect operational components like infrastructure, deployment, backup, recovery, ...
- `chore` Miscellaneous commits e.g. modifying `.gitignore`

### Scope

The `scope` provides additional contextual information.

- Is an **optional** part of the format
- Allowed Scopes depend on the specific project
- Don't use issue identifiers as scopes

### Breaking Changes Indicator

Breaking changes should be indicated by an `!` before the `:` in the subject line e.g. `feat(api)!: remove status endpoint`

- Is an **optional** part of the format
- Breaking changes **must** be described in the [commit footer section](#footer)

### Description

The `description` contains a concise description of the change.

- It is a **mandatory** part of the format
- Use the imperative, present tense: "change" not "changed" nor "changes"
  - Imagine an implied `This commit will...` or `This commit should...`
- Don't capitalize the first letter
- No dot (`.`) at the end

### Body

The `body` should include the motivation for the change and contrast this with previous behavior.

- Is an **optional** part of the format
- Use the imperative, present tense: "change" not "changed" nor "changes"
  - Imagine an implied `This commit will...` or `This commit should...`
- This is the place to mention issue identifiers and their relations

### Footer

The `footer` should contain any information about **Breaking Changes** and is also the place to **reference Issues** that this commit refers to.

- Is an **optional** part of the format
- **optionally** reference an issue by its id.
- **Breaking Changes** should start with `BREAKING CHANGE:` followed by space. The rest of the commit message is then used for this.

### Versioning

- **If** your next release contains at least one commit with...
  - **breaking changes** increment the **major version**
  - **API relevant changes** (`feat`) increment the **minor version**
- **Else** increment the **patch version**

### Examples

- ```
  feat: add email notifications on new direct messages
  ```
- ```
  feat(shopping cart): add the amazing button
  ```
- ```
  feat!: remove ticket list endpoint

  refers to JIRA-1337

  BREAKING CHANGE: ticket endpoints no longer supports list all entities.
  ```

- ```
  fix(shopping-cart): prevent order an empty shopping cart
  ```
- ```
  fix(api): fix wrong calculation of request body checksum
  ```
- ```
  fix: add missing parameter to service call

  The error occurred due to <reasons>.
  ```

- ```
  perf: decrease memory footprint for determine uniqe visitors by using HyperLogLog
  ```
- ```
  build: update dependencies
  ```
- ```
  build(release): bump version to 1.0.0
  ```
- ```
  refactor: implement fibonacci number calculation as recursion
  ```
- ```
  style: remove empty line
  ```

## Other suggestions

### Include co-authors

If other developers pair with you or contribute to the changes, you can optionally include "Co-authors:" followed by a comma-separated list of their full names in the [body](#body) of the commit message.

> [!IMPORTANT]
> This should not include your own name, as you are already acknowledged as the primary author.

#### Example

```
feat(Hero): add brand shapes

Co-authors: Kris Bastiani, Jane Doe
```

### Link to external resources

If your commit was influenced by any external resources, such as a blog post or GitHub issue answer, you can optionally provide links to these resources in the [body](#body) of the commit message.
