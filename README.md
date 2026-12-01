# configuration

* Refer to http://www.rubydoc.info/gems/rubocop/0.48.1/RuboCop/Cop for a list of all rubocop cops
* Refer to https://raw.githubusercontent.com/brigade/scss-lint/master/config/default.yml for the current scss-lint upstream master
## Gem pre-releases

`.github/workflows/publish-gem-prerelease.yml` builds a gem from a branch with a pre-release version of its next patch, e.g. `1.2.1.pre.mybranch.1a2b3c4`, and pushes it to GitHub Packages. Apps pin that version to try unreleased changes, so they never install a gem from its GitHub repository. Each gem repository calls it from its own "Publish pre-release" workflow:

```yaml
name: Publish pre-release

on:
  workflow_dispatch:

jobs:
  publish:
    permissions:
      contents: read
      packages: write
    uses: denkungsart/configuration/.github/workflows/publish-gem-prerelease.yml@master
```
