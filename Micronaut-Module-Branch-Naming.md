Micronaut uses [Semantic Versioning](https://semver.org) for release version numbers. 

Micronaut repository branches are named with the minor version number followed by an `x`. e.g. `2.1.x`. 

[Github's default branch](https://docs.github.com/en/github/administering-a-repository/setting-the-default-branch) can be named `master`

Releasing a new version of a module, updates [Micronaut Core](https://github.com/micronaut-projects/micronaut-core)'s BOM (Bill of Materials). **A module's default branch should be always the branch which updates the next patch version of Micronaut Core's BOM.** 

